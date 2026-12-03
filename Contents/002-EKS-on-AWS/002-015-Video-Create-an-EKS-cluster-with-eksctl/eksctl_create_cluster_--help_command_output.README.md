#### Command
```bash
eksctl create cluster --help
```
#### Command output
```bash
Create a cluster

Usage: eksctl create cluster [flags]

General flags:
  -n, --name string              EKS cluster name (generated if unspecified, e.g. "unique-wardrobe-1796305462")
      --tags stringToString      Used to tag the AWS resources. List of comma separated KV pairs "k1=v1,k2=v2" (default [])
  -r, --region string            AWS region. Defaults to the value set in your AWS config (~/.aws/config)
      --with-oidc[=true|false]   Enable the IAM OIDC provider
      --zones strings            (auto-select if unspecified)
      --support-type string      Set cluster's upgradePolicy supportType
      --version string           Kubernetes version [defaults to the EKS default version; use "latest" for the newest supported version]
  -f, --config-file string       load configuration from a file (or stdin if set to '-')
      --timeout duration         maximum waiting time for any long-running operation (default 25m0s)
      --fargate[=true|false]     Create a Fargate profile scheduling pods in the default and kube-system namespaces onto Fargate
      --dry-run[=true|false]     Dry-run mode that skips cluster creation and outputs a ClusterConfig

Initial nodegroup flags:
      --nodegroup-name string                      name of the nodegroup (generated if unspecified, e.g. "ng-478586bb")
      --without-nodegroup[=true|false]             if set, initial nodegroup will not be created
  -t, --node-type string                           node instance type
  -N, --nodes int                                  total number of nodes (for a static ASG) (default 2)
  -m, --nodes-min int                              minimum nodes in ASG (default 2)
  -M, --nodes-max int                              maximum nodes in ASG (default 2)
      --node-volume-size int                       node volume size in GB (default 80)
      --node-volume-type string                    node volume type (valid options: gp2, gp3, io1, io2, sc1, st1) (default "gp3")
      --max-pods-per-node int                      maximum number of pods per node (set automatically if unspecified)
      --ssh-access[=true|false]                    control SSH access for nodes. Uses ~/.ssh/id_rsa.pub as default key path if enabled
      --ssh-public-key string                      SSH public key to use for nodes (import from local path, or use existing EC2 key pair)
      --enable-ssm[=true|false]                    Enable AWS Systems Manager (SSM)
      --node-ami string                            'auto-ssm', 'auto' or an AMI ID (advanced use)
      --node-ami-family string                     supported AMI families: AmazonLinux2023, AmazonLinux2, UbuntuPro2604, Ubuntu2604, UbuntuPro2404, Ubuntu2404, UbuntuPro2204, Ubuntu2204, UbuntuPro2004, Ubuntu2004, Bottlerocket, BottlerocketFips, WindowsServer2019CoreContainer, WindowsServer2019FullContainer, WindowsServer2022CoreContainer, WindowsServer2022FullContainer, WindowsServer2025CoreContainer, WindowsServer2025FullContainer
  -P, --node-private-networking[=true|false]       whether to make nodegroup networking private
      --node-security-groups strings               attach additional security groups to nodes
      --node-labels stringToString                 extra labels to add when registering the nodes in the nodegroup. List of comma separated KV pairs "k1=v1,k2=v2" (default [])
      --node-zones strings                         (inherited from the cluster if unspecified)
      --instance-prefix string                     add a prefix value in front of the instance's name
      --instance-name string                       overrides the default instance's name
      --disable-pod-imds[=true|false]              Blocks IMDS requests from non-host networking pods
      --managed[=true|false]                       Create EKS-managed nodegroup (default true)
      --spot[=true|false]                          Create a spot nodegroup (managed nodegroups only)
      --enable-node-repair[=true|false]            Enable automatic node repair (managed nodegroups only)
      --node-repair-max-unhealthy-percentage int   Percentage threshold of unhealthy nodes, above which node auto repair actions will stop (managed nodegroups only)
      --node-repair-max-unhealthy-count int        Count threshold of unhealthy nodes, above which node auto repair actions will stop (managed nodegroups only)
      --node-repair-max-parallel-percentage int    Maximum percentage of unhealthy nodes that can be repaired concurrently or in parallel (managed nodegroups only)
      --node-repair-max-parallel-count int         Maximum count of unhealthy nodes that can be repaired concurrently or in parallel (managed nodegroups only)
      --instance-types strings                     Comma-separated list of instance types (e.g., --instance-types=c3.large,c4.large,c5.large

Cluster and nodegroup add-ons flags:
      --asg-access[=true|false]               enable IAM policy for cluster-autoscaler
      --external-dns-access[=true|false]      enable IAM policy for external-dns
      --full-ecr-access[=true|false]          enable full access to ECR
      --appmesh-access[=true|false]           enable full access to AppMesh
      --appmesh-preview-access[=true|false]   enable full access to AppMesh Preview
      --alb-ingress-access[=true|false]       enable full access for alb-ingress-controller
      --install-neuron-plugin[=true|false]    install Neuron plugin for Inferentia and Trainium nodes (default true)
      --install-nvidia-plugin[=true|false]    install Nvidia plugin for GPU nodes (default true)
      --nodegroup-parallelism int             Number of self-managed or managed nodegroups to create in parallel (default 8)

VPC networking flags:
      --vpc-cidr ipNet                 global CIDR to use for VPC (default 192.168.0.0/16)
      --vpc-private-subnets strings    re-use private subnets of an existing VPC; the subnets must exist in availability zones and not other types of zones
      --vpc-public-subnets strings     re-use public subnets of an existing VPC; the subnets must exist in availability zones and not other types of zones
      --vpc-from-kops-cluster string   re-use VPC from a given kops cluster
      --vpc-nat-mode string            VPC NAT mode, valid options: HighlyAvailable, Single, Disable (default "Single")

Auto Mode flags:
      --enable-auto-mode[=true|false]   enables Auto Mode

Instance Selector options flags:
      --instance-selector-vcpus int                 an integer value (2, 4 etc)
      --instance-selector-memory string             4 or 4GiB
      --instance-selector-cpu-architecture string   x86_64, or arm64
      --instance-selector-gpus int                  an integer value
      --instance-selector-neuron-devices int        an integer value

AWS client flags:
  -p, --profile string                                    AWS credentials profile to use (defaults to the value of the AWS_PROFILE environment variable)
      --cfn-role-arn string                               IAM role used by CloudFormation to call AWS API on your behalf
      --cfn-disable-rollback[=true|false]                 for debugging: If a stack fails, do not roll it back. Be careful, this may lead to unintentional resource consumption!
      --cfn-disable-termination-protection[=true|false]   create CloudFormation stacks without termination protection, so deleting them does not require cloudformation:UpdateTerminationProtection

Output kubeconfig flags:
      --kubeconfig string                     path to write kubeconfig (incompatible with --auto-kubeconfig) (default "/run/media/ramumsrk/ata_1_0_TiB/kubernetes.io/KUBECONFIG/.kube//config")
      --authenticator-role-arn string         AWS IAM role to assume for authenticator
      --set-kubeconfig-context[=true|false]   if true then current-context will be set in kubeconfig; if a context is already set then it will be overwritten (default true)
      --auto-kubeconfig[=true|false]          save kubeconfig file by cluster name, e.g. "/home/ramumsrk/.kube/eksctl/clusters/unique-wardrobe-1796305462"
      --write-kubeconfig[=true|false]         toggle writing of kubeconfig (default true)

Common flags:
  -C, --color string            toggle colorized logs (valid options: true, false, fabulous) (default "true")
  -d, --dumpLogs[=true|false]   dump logs to disk on failure if set to true
  -h, --help[=true|false]       help for this command
  -v, --verbose int             set log level, use 0 to silence, 4 for debugging and 5 for debugging with AWS debug logging (default 3)

Use 'eksctl create cluster [command] --help' for more information about a command.


For detailed docs go to https://eksctl.io/
```
