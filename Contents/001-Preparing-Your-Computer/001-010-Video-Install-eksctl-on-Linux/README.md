# [Install eksctl on Linux](https://www.linkedin.com/learning/running-kubernetes-on-aws-eks-22163437/install-eksctl-on-linux)
#### Command
```bash
mkdir /run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/
```
#### Command output
```bash
/usr/bin/mkdir: created directory '/run/media/ramumsrk/ata_1_0_TiB/github.com/eksctl-io'
/usr/bin/mkdir: created directory '/run/media/ramumsrk/ata_1_0_TiB/github.com/eksctl-io/eksctl'
/usr/bin/mkdir: created directory '/run/media/ramumsrk/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases'
/usr/bin/mkdir: created directory '/run/media/ramumsrk/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag'
/usr/bin/mkdir: created directory '/run/media/ramumsrk/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/'
```
#### Command
```bash 
curl --silent --show-error --location --remote-name --output-dir /run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/ --url 'https://github.com/eksctl-io/eksctl/releases/download/v0.232.0/eksctl_Linux_amd64.tar.gz'
```
#### Command
```bash
ls /run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/
```
#### Command output
```bash
total 36M
1768565 drwxr-xr-x. 1 ramumsrk ramumsrk unconfined_u:object_r:unlabeled_t:s0  50 Dec  3 13:31 ./
1768564 drwxr-xr-x. 1 ramumsrk ramumsrk unconfined_u:object_r:unlabeled_t:s0  16 Dec  3 13:29 ../
1768566 -rw-r--r--. 1 ramumsrk ramumsrk unconfined_u:object_r:unlabeled_t:s0 36M Dec  3 13:31 eksctl_Linux_amd64.tar.gz
```
#### Command
```bash
tar --verbose --list --gunzip --file=/run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/eksctl_Linux_amd64.tar.gz
```
#### Command output
```bash
-rwxr-xr-x runner/runner 146780320 2026-11-19 23:31 eksctl
```
#### Command
```bash 
tar --verbose --extract --gunzip --file=/run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/eksctl_Linux_amd64.tar.gz --directory=/run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/
```
#### Command output
```bash
eksctl
```
#### Command
```bash 
declare -x EKSCTL_HOME=/run/media/${USER}/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/ 
PATH=${PATH:+${PATH}:${EKSCTL_HOME}}
``` 
#### Command
```bash
which eksctl
```
#### Command output
```bash
/run/media/ramumsrk/ata_1_0_TiB/github.com/eksctl-io/eksctl/releases/tag/v0.232.0/eksctl
```