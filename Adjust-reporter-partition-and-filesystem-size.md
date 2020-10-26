Occasionally, the cyhy reporter volume fills up. Until we resolve
[#4 manage reporting disk space and warn on nearly-full](https://github.com/cisagov/cyhy-system/issues/4),
this document describes how to address increasing the volume size:

# Steps to adjust partition and filesystem size after increasing volume size (cyhy reporter)

Reference: [AWS: Extending a Linux file system after resizing a volume](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html)

```
$ df -hT
$ lsblk
$ sudo growpart /dev/nvme0n1 1   # grow partition 1 on root volume
$ sudo resize2fs /dev/nvme0n1p1  # resize file system on root volume partition 1
$ sudo xfs_growfs -d /var/cyhy/reports/output  # grow file system on reports volume
```