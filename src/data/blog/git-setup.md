---
author: JZ
pubDatetime: 2026-12-12T06:03:00Z
title: "Git setup: SSH keys, GitHub accounts, and commit identity"
tags:
  - git
description: Use separate SSH keys and Git identities for personal and work repositories, with HTTPS as a fallback.
---

Git uses two separate identities. The author name and email go into the commit. The SSH key or HTTPS credential decides which GitHub account can fetch or push. Changing `user.name` does not change the account GitHub authenticates.

## Set up separate SSH aliases

Check `~/.ssh` for an existing key before creating a new one. To make a separate personal key:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_personal -C "you@example.com"
```

Add the contents of `~/.ssh/id_ed25519_personal.pub` under [GitHub → Settings → SSH and GPG keys](https://github.com/settings/keys). Keep the private key on your machine.

In `~/.ssh/config`, give the personal and work keys distinct aliases:

```sshconfig
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes

Host github.com-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

`IdentitiesOnly yes` tells SSH to use the configured identity instead of trying every key in the agent. If the key is passphrase-protected, add it with `ssh-add ~/.ssh/id_ed25519_personal` after starting an agent. On macOS, you can add `UseKeychain yes` to the alias and load the key with `ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal`.

```sh
ssh -T github.com-personal
git remote set-url origin git@github.com-personal:owner/repo.git
git ls-remote origin HEAD
```

GitHub's `Hi <username>!` greeting confirms the authenticated account even though GitHub doesn't provide shell access. `git ls-remote` checks access to the actual repository. If the greeting shows the wrong account, check the alias's `IdentityFile`. If SSH reports a connection error before authenticating, changing keys won't fix it.

## Set the commit identity by checkout location

Use conditional includes in `~/.gitconfig` when your personal and work checkouts live under different directories:

```gitconfig
[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

In each included file, set `[user]` with the appropriate `name` and `email`. For one exception, run `git config --local user.name "Your Name"` and `git config --local user.email "you@example.com"` in that repo. Check the effective identity with `git var GIT_AUTHOR_IDENT`. For GitHub attribution without publishing your real email, use the GitHub-provided noreply address for that account.

## Use HTTPS if SSH isn't available

An agent or sandbox may block outbound SSH even when it works in your terminal. For HTTPS, use a credential helper or `GIT_ASKPASS` with a clean remote URL so the personal access token (PAT) stays out of Git config and logs.

For reference, the token-in-URL form is `https://<pat>@github.com/<username>/<reponame>.git`. This is placeholder syntax only; don't save a real PAT in a remote URL or paste it into a command that will be logged.
