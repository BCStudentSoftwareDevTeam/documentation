---
title: Infrastructure
description: Details of our network and servers
published: true
date: 2026-10-21T15:03:46.806Z
tags: 
editor: markdown
dateCreated: 2019-10-15T16:42:57.959Z
---

# Physical Servers

## IT - VM hypervisor

* Hosts production VMs for most student [applications](/applications)
* New VMs created by request to IT: https://forms.office.com/r/Gh0FuQYJJ7

## CS - dev VM hypervisor
* Hostname: fee
* 10.40.16.13
* Hosted in IT DC
* Used for testing upgrades and deployment scripts

## CS - production VM hypervisor
* Hostname: ada
* 10.40.16.11
* Hosted in IT DC
* Hosts student, class, and faculty VMs
* Hosts support applications

## External site - cs.berea.edu
* Hosted by IT
* Content controlled by CS
* Barely used

# Virtual Machines

## Ansible

Our physical and virtual servers are provisioned with Ansible. We are transitioning from the [old repository](https://github.com/BCStudentSoftwareDevTeam/ansible_proj) to a new [private Ansible repository](https://github.com/BCStudentSoftwareDevTeam/infra) that uses a more standard file structure. 

Instructions for use can be found in the [README](https://github.com/BCStudentSoftwareDevTeam/infra/blob/main/ansible/README.md).

## libvirt

We use `virt-builder`, `virt-install`, and `virt-customize` to modify virtual machine images in place, though that is going away in favor of Ansible setup. Ansible scripts are slower than cloning already-created images, but we can use them on VMs created in different ways (e.g, production VMs, testing VMs).

There is currently a problem with these `libguestfs` tools, where they can't resize logical partitions. This means we have to manually resize our base image after creation, rather than being able to have it happen automatically in a script. Here are the steps to resize the disk:

* Resize the disk (located in `/var/lib/libvirt/images/`): `qemu-img resize base.img 32G`
* Start the VM and log in
* Expand the partitions: https://unix.stackexchange.com/a/320454
* Resize the filesystem: `resize2fs /dev/vda5`

