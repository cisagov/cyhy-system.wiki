Occasionally, the cyhy reporter volume fills up. Until we resolve [#4 manage reporting disk space and warn on nearly-full](https://github.com/cisagov/cyhy-system/issues/4), this document describes how to address increasing the volume size:

## Increase volume size in Terraform

In the [`cyhy_amis`](https://github.com/cisagov/cyhy_amis/) repository, increase the sizes specified in [`terraform/cyhy_reporter_ec2.tf`](https://github.com/cisagov/cyhy_amis/blob/develop/terraform/cyhy_reporter_ec2.tf), which provisions the EC2 instance for the cyhy reporter.

```console
root_block_device {
    volume_type           = "gp2"
    volume_size           = 50  # Increase this volume size
    delete_on_termination = true
  }

...

resource "aws_ebs_volume" "cyhy_reporter_data" {
  availability_zone = "${var.aws_region}${var.aws_availability_zone}"
  type              = "io1"
  size              = local.production_workspace ? 500 : 5  # Increase this volume size
  iops              = 100
  encrypted         = true
...
```

After saving these changes, apply them in production via Terraform:

```console
terraform apply -var-file=prod-a.tfvars -target=aws_ebs_volume.cyhy_reporter_data -target=aws_instance.cyhy_reporter
```

For an example PR of these changes, visit [cyhy_amis#288 Increase volume sizes on reporter instance](https://github.com/cisagov/cyhy_amis/pull/288/files).

## Adjusting partition and filesystem size on the reporter instance

After the Terraform `apply` completes successfully, `ssh` into the reporter instance to grow the partition to the larger volume sizes.

Reference documentation: [AWS: Extending a Linux file system after resizing a volume](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html)

On the reporter instance:
```console
$ df -hT
$ lsblk
$ sudo growpart /dev/nvme0n1 1   # grow partition 1 on root volume
$ sudo resize2fs /dev/nvme0n1p1  # resize file system on root volume partition 1
$ sudo xfs_growfs -d /var/cyhy/reports/output  # grow file system on reports volume
```