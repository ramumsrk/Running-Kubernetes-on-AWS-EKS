#### Command
```bash
sudo --user root --group root dnf5 --noplugins --forcearch x86_64 install --assumeyes kubectl
```
#### Command output
```bash
Updating and loading repositories:
Last metadata expiration check: 0:03:50 ago on 2026-12-03 06:49:41.
Repositories loaded.
Package  Arch   Version             Repository      Size
Installing:
 kubectl x86_64 0:1.37.3-150500.1.1 kubernetes  59.0 MiB

Transaction Summary:
 Installing:         1 package

Total size of inbound packages is 12 MiB. Need to download 12 MiB.
After this operation, 59 MiB extra will be used (install 59 MiB, remove 0 B).
Warning: A pending offline transaction initiated by the following command will be invalidated: dnf5daemon-server
[1/1] kubectl-0:1.37.3-150500.1.1.x86_6 100% |   4.1 MiB/s |  11.6 MiB |  00m03s
--------------------------------------------------------------------------------
[1/1] Total                             100% |   4.0 MiB/s |  11.6 MiB |  00m03s
Running transaction
[2/2] https://pkgs.k8s.io/core:/stable: 100% |   4.9 KiB/s |   1.7 KiB |  00m00s
--------------------------------------------------------------------------------
[2/2] Total                             100% |   4.0 MiB/s |  11.6 MiB |  00m03s
Importing OpenPGP key 0x9A296436:
 UserID     : "isv:kubernetes OBS Project <isv:kubernetes@build.opensuse.org>"
 Fingerprint: DE15B14486CD377B9E876E1A234654DA9A296436
 From       : https://pkgs.k8s.io/core:/stable:/v1.37/rpm/repodata/repomd.xml.key
The key was successfully imported.
[1/3] Verify package files              100% |  24.0   B/s |   1.0   B |  00m00s
[2/3] Prepare transaction               100% |   8.0   B/s |   1.0   B |  00m00s
[3/3] Installing kubectl-0:1.37.3-15050 100% |  45.1 MiB/s |  59.0 MiB |  00m01s
Warning: Pending offline transaction has been invalidated.
To reschedule, run: dnf5daemon-server
Complete!
```
