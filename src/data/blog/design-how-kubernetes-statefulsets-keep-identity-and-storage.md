---
author: JZ
pubDatetime: 2026-12-03T19:33:50Z
modDatetime: 2026-12-03T19:33:50Z
title: System Design - How Kubernetes StatefulSets Keep Pod Identity and Storage
tags:
  - design-system
  - design-kubernetes
description: "Learn how a Kubernetes StatefulSet connects stable pod names and persistent storage to ordered creation, scaling, and rolling updates."
---

## Table of contents

## A database pod needs to come back as itself

Suppose you run a three-member database on Kubernetes. Each member has its own data and may be known to its peers by name. If Kubernetes replaces a failed Pod, the replacement must be able to find the same storage and network identity. A generic Deployment is designed for interchangeable replicas; a StatefulSet adds stable identity and storage to workloads that need them.

A StatefulSet is a Kubernetes controller. You describe a desired number of Pods, a Pod template, a governing Service, and optionally a template for persistent volume claims. The controller creates Pods with predictable ordinals such as <code>db-0</code>, <code>db-1</code>, and <code>db-2</code>. It also creates one persistent volume claim for each ordinal.

    Headless Service: db
    DNS domain for the Pods
              |
              v
    StatefulSet: db, replicas=3       StatefulSet controller
      template + claim template       keeps desired Pods present
              |                       and follows ordering rules
       +------+------+------+
       |             |      |
       v             v      v
     db-0          db-1   db-2
       |             |      |
    data-db-0     data-db-1 data-db-2
      PVC           PVC       PVC
       |             |        |
    persistent volume per member's data

The key is the pairing: ordinal zero keeps the identity <code>db-0</code> and uses its own claim, <code>data-db-0</code>. If that Pod is rescheduled onto a different node, the claim can be mounted again when the storage system allows it. StatefulSet does not promise that a Pod always runs on one particular node.

## Three parts make the identity stable

Each StatefulSet Pod gets an ordinal, a stable network identity, and stable storage. These are related, but they come from different Kubernetes objects.

### Ordinals name the members

For three replicas, Kubernetes assigns ordinals 0, 1, and 2 by default. The Pod names are <code>db-0</code>, <code>db-1</code>, and <code>db-2</code>. Kubernetes also adds the <code>apps.kubernetes.io/pod-index</code> label, which an application or monitoring system can use to identify the ordinal without parsing the Pod name.

### A headless Service provides the DNS domain

The StatefulSet's <code>serviceName</code> refers to a governing Service. It is commonly a headless Service, with <code>clusterIP: None</code>, so DNS can return addresses for the individual Pods instead of only one virtual IP. If the Service is named <code>db</code> in the <code>default</code> namespace, a member can have a stable DNS name such as:

    db-0.db.default.svc.cluster.local

The Pod's ordinal remains in the name when the Pod is replaced. DNS discovery still follows normal Kubernetes readiness and DNS behavior, so an application should retry lookups and connections as members start or move.

### Volume claim templates give each member its own claim

The StatefulSet's <code>volumeClaimTemplates</code> describes a claim to create for each Pod. For a template named <code>data</code> and a StatefulSet named <code>db</code>, the resulting PVCs are named <code>data-db-0</code>, <code>data-db-1</code>, and <code>data-db-2</code>. Each ordinal is mounted with its own claim.

That gives Kubernetes enough information to reconnect a replacement <code>db-1</code> to <code>data-db-1</code>. A StatefulSet does not copy or replicate the database's contents. Replication, membership changes, and data recovery remain responsibilities of the database and its storage system.

## How the controller creates and scales members

With the default <code>OrderedReady</code> Pod management policy, creation proceeds from the lowest ordinal upward. The controller creates <code>db-0</code> and waits for it to become Ready before creating <code>db-1</code>; it then waits for <code>db-1</code> before creating <code>db-2</code>.

    User applies replicas: 3
              |
              v
    StatefulSet controller
       create db-0
       wait until Ready
       create db-1
       wait until Ready
       create db-2
       wait until Ready

If you scale from three replicas down to two, the highest ordinal, <code>db-2</code>, is removed first. Scaling back to three creates <code>db-2</code> again and uses the claim associated with that ordinal, subject to the PVC retention policy and the storage system's availability.

The <code>Parallel</code> Pod management policy lets the controller create or terminate Pods without waiting for each neighboring ordinal to become Ready. It is useful when the application manages its own membership and can safely start members concurrently. It does not change the StatefulSet's rolling update order.

These ordering rules are helpful when an application expects members to join one at a time. They can also make progress wait: if <code>db-0</code> never becomes Ready, the default policy will not move on to create <code>db-1</code>. Readiness probes should express when a member is ready for the next step, not merely when its process has started.

## Rolling updates use ordinals as a safety control

The default <code>RollingUpdate</code> strategy updates StatefulSet Pods from the highest ordinal down. It waits for an updated Pod to become Ready before proceeding to the next one. For example, a template update begins with <code>db-2</code>, then <code>db-1</code>, then <code>db-0</code>.

The <code>rollingUpdate.partition</code> field can stage a rollout. With three replicas and a partition of 2, only Pods whose ordinal is 2 or higher receive the new template. You can check the canary member before lowering the partition to update the rest. With the <code>OnDelete</code> strategy, changing the template does not automatically replace existing Pods; each Pod is updated after you delete it and the controller recreates it.

StatefulSet ordering is not an application-level upgrade protocol. Kubernetes can wait for readiness, but it cannot know whether a database's schema change is backward-compatible or whether a replica has safely joined consensus. The application may need its own operator or upgrade procedure.

## What happens to claims when Pods are removed

By default, deleting or scaling down a StatefulSet does not delete the persistent volume claims created from its templates. That retention behavior helps protect data when a Pod is removed and later recreated.

The optional <code>persistentVolumeClaimRetentionPolicy</code> lets you choose separate behavior for scaling down and deleting the StatefulSet:

- <code>whenScaled: Retain</code> keeps claims for ordinals removed during scale-down.
- <code>whenDeleted: Retain</code> keeps claims when the StatefulSet itself is deleted.
- Either policy can be set to <code>Delete</code> if automatic claim removal is appropriate.

Deleting a PVC does not by itself specify how the underlying storage provider treats its PersistentVolume or data. The PersistentVolume reclaim policy and storage provider also matter. Retaining a claim is useful protection against accidental removal, but it is not a backup; it does not protect against corruption or deletion inside the database.

## Settings to decide deliberately

| StatefulSet field                                 | Typical choice                        | Effect                                                                                                         |
| ------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| <code>serviceName</code>                          | Name of a headless Service            | Gives each Pod a stable DNS identity.                                                                          |
| <code>volumeClaimTemplates</code>                 | One claim template per data volume    | Creates a separate PVC for each ordinal.                                                                       |
| <code>podManagementPolicy</code>                  | <code>OrderedReady</code> by default  | Orders creation and deletion around Pod readiness; <code>Parallel</code> skips that waiting for create/delete. |
| <code>updateStrategy</code>                       | <code>RollingUpdate</code> by default | Replaces Pods in a controlled order; <code>OnDelete</code> leaves replacement to the operator.                 |
| <code>rollingUpdate.partition</code>              | Omit for a full rollout               | Limits an update to ordinals at or above the partition.                                                        |
| <code>persistentVolumeClaimRetentionPolicy</code> | Retain claims by default              | Controls claims on scale-down and StatefulSet deletion.                                                        |

Use a StatefulSet when ordinal identity and per-member storage matter. Use a Deployment when replicas can be replaced interchangeably. For a StatefulSet, identity and ordering are Kubernetes guarantees; service health, replication, backups, and safe data upgrades still need an application-level design.

## References

1. [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) — stable identity, governing Services, ordered management, update strategy, and claim retention.
2. [Kubernetes Services: Headless Services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) — how <code>clusterIP: None</code> exposes DNS records for individual Pods.
3. [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) — PersistentVolumeClaims, storage classes, and reclaim policies.
4. [StatefulSet API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/stateful-set-v1/) — fields including <code>serviceName</code>, <code>volumeClaimTemplates</code>, management policy, and update strategy.
