---
author: JZ
pubDatetime: 2026-12-14T19:00:00Z
modDatetime: 2026-12-14T19:00:00Z
title: System Design - How rsync Reuses Shifted File Blocks
tags:
  - design-system
description: "Follow rsync's delta transfer from a receiver's block signatures to rolling checksums, block references, literal bytes, and reconstruction."
---

## Table of contents

## A one-byte insertion can shift an entire file

A server has yesterday's copy of a large report. Today's copy starts with one extra byte. If you compare the two files in blocks at the same offsets, every subsequent block can look different. The old bytes are still available on the server, just shifted by one position in the new file.

In a remote delta transfer, rsync uses the existing destination file as a **basis file**. The receiving side describes its blocks with checksums. The sending side searches the new file for those blocks at any byte offset and tells the receiver which ones to reuse. [The rsync algorithm technical report](https://rsync.samba.org/tech_report/node2.html)

## What crosses the network

On the destination side, rsync's **generator** divides the basis into fixed-size blocks. It sends a weak checksum and a stronger checksum for each block, in block order. The last block can be shorter. The sender indexes the signatures so a checksum lookup can quickly produce candidate block numbers. The receiver uses those block numbers to read bytes directly from its basis file. [The rsync algorithm](https://rsync.samba.org/tech_report/node2.html)

```text
Source host                            Destination host
-----------                            ----------------
Sender                                 Generator reads old file
  | <---------------------------------  block signatures
  |
  | scans the new file
  |
  | --------------------------------->  Receiver reads old file
       literals and block references     and writes reconstructed file
```

Use four-byte blocks and number them from zero. The receiver has `ABCD|EFGH|IJKL`. The sender has `XABCDEFGHIJKL`. At offset zero, `XABC` has no matching block. Moving the search window one byte finds `ABCD`. From there, `EFGH` begins at offset five and `IJKL` at offset nine.

```text
Basis blocks  #0 ABCD   #1 EFGH   #2 IJKL
New bytes     X | ABCD | EFGH | IJKL
Delta         literal X, copy #0, copy #1, copy #2
Output        XABCDEFGHIJKL
```

The sender emits references in output order. A reference names a block in the basis, so the sender can reuse a block even when its position in the output changes. The receiver can stream the reconstructed bytes into a new file while keeping the basis available for lookups. [How rsync works](https://rsync.samba.org/how-rsync-works.html)

## The rolling checksum makes one-byte steps cheap

For a window of length `n`, the technical report defines two sums. The first sum, `a`, adds the bytes. The second, `b`, weights the first byte by `n`, the next by `n - 1`, and the last by one. Both sums are taken modulo 65,536 and packed into a 32-bit weak checksum.

When the window slides one byte, all the middle bytes stay in it. The update rule uses `out` for the departing byte and `in` for the arriving byte.

```text
a_next = (a - out + in) mod 65536
b_next = (b - n * out + a_next) mod 65536
```

After subtracting the departing byte's weight from `b`, each surviving byte gains one unit of weight and the incoming byte gets weight one. Adding `a_next` does both. The sender can therefore update the checksum with a fixed amount of arithmetic per step, regardless of window length. [Rolling checksum derivation](https://rsync.samba.org/tech_report/node3.html)

A weak checksum hit only identifies a candidate. In rsync 3.4.1, `hash_search` checks the weak sum and the block length, computes the stronger checksum for that window on demand, then compares it with the receiver's signature. On a match, `matched` sends any preceding literal bytes and the block reference. The scan can then advance by the matched length. The implementation also accumulates a whole-file transfer checksum, which rsync uses to verify reconstruction. [Candidate verification](https://github.com/RsyncProject/rsync/blob/v3.4.1/match.c#L210-L242) · [Token emission](https://github.com/RsyncProject/rsync/blob/v3.4.1/match.c#L94-L129) · [Rolling search](https://github.com/RsyncProject/rsync/blob/v3.4.1/match.c#L298-L334) · [rsync manual](https://download.samba.org/pub/rsync/rsync.1.html)

## When delta transfer pays off

The algorithm trades bandwidth for work at both ends. The destination reads the basis to create signatures and later reads the blocks it reuses. The source scans the new file. The wire carries signatures in one direction and literals, references, and protocol overhead in the other. This trade pays off when the files share a lot of bytes and sending them again is expensive. A file with little reusable content sends mostly literals. A freshly compressed archive can have little overlap with its previous version even after a small edit to the original data. [How rsync works](https://rsync.samba.org/how-rsync-works.html)

By default, rsync's quick check uses file size and modification time to decide whether a regular file needs an update. `--checksum` changes that decision to use file checksums. For a file selected for transfer, `--whole-file` disables delta matching and sends the file contents in full. Whole-file transfer is normally the default when both endpoints are local paths. [rsync manual](https://download.samba.org/pub/rsync/rsync.1.html)

## References

- Andrew Tridgell and Paul Mackerras, [The rsync algorithm](https://rsync.samba.org/tech_report/).
- rsync project, [How rsync works](https://rsync.samba.org/how-rsync-works.html) and [rsync manual](https://download.samba.org/pub/rsync/rsync.1.html).
- rsync 3.4.1 source, [`match.c`](https://github.com/RsyncProject/rsync/blob/v3.4.1/match.c).
- Related reading on reusing existing data blocks within a storage system. [How copy-on-write works](/posts/design-how-copy-on-write-works/).
