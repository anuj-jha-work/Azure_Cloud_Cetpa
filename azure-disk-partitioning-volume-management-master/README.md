# In-VM Disk Partitioning & File System Management

## Overview
Hands-on storage management focusing on raw disk initialization, logical volume partitioning, and file system mounting inside Azure Virtual Machines.

## Key Implementation Steps
* Discovered unallocated raw storage attached to the VM instance.
* Executed partition tables creation (MBR/GPT) and allocated logical partitions using native CLI tools (disk/parted/Disk Management).
* Formatted volumes with appropriate file systems (NTFS/ext4) and mounted persistent directories.