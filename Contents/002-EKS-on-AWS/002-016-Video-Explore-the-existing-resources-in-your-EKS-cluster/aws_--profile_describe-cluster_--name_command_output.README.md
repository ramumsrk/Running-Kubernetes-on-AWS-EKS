#### Command
```bash
aws --profile eks describe-cluster --name
```
#### Command output
```json
{
    "cluster": {
        "name": "first-cluster",
        "arn": "arn:aws:eks:ap-south-2:060077937633:cluster/first-cluster",
        "createdAt": "2026-12-03T19:32:22.770000+05:30",
        "version": "1.37",
        "endpoint": "https://C4BE1CD1CDC772F40F93B1FAC98296FD.yl4.ap-south-2.eks.amazonaws.com",
        "roleArn": "arn:aws:iam::060077937633:role/eksctl-first-cluster-cluster-ServiceRole-G2IY3eYSAgYq",
        "resourcesVpcConfig": {
            "subnetIds": [
                "subnet-0271fd4eddaa21b9d",
                "subnet-00bdea5986f6a1d0a",
                "subnet-01fb78a301b7eb717",
                "subnet-050e27b6014219f0d",
                "subnet-08535a84c03b36bcd",
                "subnet-0bd38429f3fdc8af4"
            ],
            "securityGroupIds": [
                "sg-08faf4f6b0ec71da1"
            ],
            "clusterSecurityGroupId": "sg-0a2bae0feae9b129d",
            "vpcId": "vpc-09af0c5527b9eae77",
            "endpointPublicAccess": true,
            "endpointPrivateAccess": false,
            "publicAccessCidrs": [
                "0.0.0.0/0"
            ],
            "controlPlaneEgressMode": "AWS_MANAGED"
        },
        "kubernetesNetworkConfig": {
            "serviceIpv4Cidr": "10.100.0.0/16",
            "ipFamily": "ipv4",
            "elasticLoadBalancing": {
                "enabled": false
            }
        },
        "logging": {
            "clusterLogging": [
                {
                    "types": [
                        "api",
                        "audit",
                        "authenticator",
                        "controllerManager",
                        "scheduler"
                    ],
                    "enabled": false
                }
            ]
        },
        "identity": {
            "oidc": {
                "issuer": "https://oidc.eks.ap-south-2.amazonaws.com/id/C4BE1CD1CDC772F40F93B1FAC98296FD"
            }
        },
        "status": "ACTIVE",
        "certificateAuthority": {
            "data": "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURNakNDQWhxZ0F3SUJBZ0lSQUsxbUNOV3p2MTkrek53aTdqRGhDbEV3RFFZSktvWklodmNOQVFFTEJRQXcKSnpFUU1BNEdBMVVFQ2hNSFFWZFRJRVZMVXpFVE1CRUdBMVVFQXhNS2EzVmlaWEp1WlhSbGN6QWVGdzB5TmpFeQpNRE14TkRBeU16UmFGdzB6TVRFeU1ESXhOREF5TXpSYU1DY3hFREFPQmdOVkJBb1RCMEZYVXlCRlMxTXhFekFSCkJnTlZCQU1UQ210MVltVnlibVYwWlhNd2dnRWlNQTBHQ1NxR1NJYjNEUUVCQVFVQUE0SUJEd0F3Z2dFS0FvSUIKQVFDU2Uzb2haSW5ScG5TMy9QQktyT2xZSnU4M3F0a2w3YmNlMXJ6UEVBNzZuS2JlVGJWQlFZM1N0UC9oTGdWZQo4QTlXVGZmVTJFeE5uaG8wdTdpUDRkUmxERklVV2g1VDlTaHljS1V4S3cwWWZ5NXc0ODgyWVJhMTF2bFhoL05iCjNOWG45Zit4UVQwaXRuK2dZeHdITHBGazQ1ajdRR0FCYVdCSGg2blFEdzVNK3doSVY5N0RUcHNONWF1STlQY0sKUDRrVVdmRW9Id1Q5U2ZqUVlnMzJYVHhFYUxEbHQ0cXgwYVE3RWVXZFBsMEhPcmdCTGpsWit6SU1aYjBJUXNqNwpCTUh4N1o3NGpPZTBXdVM1QnYxQTFFZGhTdStSbDFmM0FrSG5RZ1pEQi93clVMZ0tuL3lvMnNUUjNxN0RyUmI2CnpPYTBuaUk1QjU5ZGhrODlmUk0xNUxpNUFnTUJBQUdqV1RCWE1BNEdBMVVkRHdFQi93UUVBd0lDcERBUEJnTlYKSFJNQkFmOEVCVEFEQVFIL01CMEdBMVVkRGdRV0JCVCsyOUp2dkltMzllUkNvQithRFNIeExXSFFrVEFWQmdOVgpIUkVFRGpBTWdncHJkV0psY201bGRHVnpNQTBHQ1NxR1NJYjNEUUVCQ3dVQUE0SUJBUUJTeGNyRTBZeURPTlAwCkIrb2RxT013MGlKZVRjWi9aenJVZ09MSWVCQjVKVERUUi9WVlZsU3liWnlMeVdhOWs5M1NnNEhsVkJyMFZaVGoKbktBaXgyWkh2TGo4d092b0FhbGdZSGszRWNDeStTSGUwckRlWnA5S2d6MFVJb05FODN4QTduNSt5LzN4US9vMAphZ0R1V09Sa1FobmtpUUZ1bENDcFlzRXF6VWR4Q2JQanM4K1lZejhOdWlOcUpuWEtFUFlLMFdLM3RqVmFyL3kzClNoajdEYXZaLzB4TmRtWXZiM3g1UCtPM2p1R3BKb1B6NVdzVHE1VTNzY1YxQzJpMWpseGxDc0dIR3labVhyMkkKeXp6TXhUZkRKTnBpdHRrWHE3RE0vRklXTWUvMzNyRUNQczNLemhteUNrT2dWcUgwdS9xNHptSEVWdjBKZTQ3ZQp1VUR1RUtOQgotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==",
            "active": {
                "id": "74476d02-7604-335e-ad0c-73ac033070d6",
                "activatedBy": "EKS"
            }
        },
        "platformVersion": "eks.9",
        "tags": {
            "aws:cloudformation:stack-name": "eksctl-first-cluster-cluster",
            "alpha.eksctl.io/cluster-name": "first-cluster",
            "aws:cloudformation:stack-id": "arn:aws:cloudformation:ap-south-2:060077937633:stack/eksctl-first-cluster-cluster/1850a1a0-ef22-11f1-96bf-06ffc14bac07",
            "eksctl.cluster.k8s.io/v1alpha1/cluster-name": "first-cluster",
            "alpha.eksctl.io/cluster-oidc-enabled": "false",
            "aws:cloudformation:logical-id": "ControlPlane",
            "alpha.eksctl.io/eksctl-version": "0.232.0",
            "Name": "eksctl-first-cluster-cluster/ControlPlane"
        },
        "accessConfig": {
            "authenticationMode": "API_AND_CONFIG_MAP"
        },
        "upgradePolicy": {
            "supportType": "EXTENDED"
        },
        "deletionProtection": false,
        "controlPlaneScalingConfig": {
            "tier": "standard"
        },
        "kubeApiServerConfig": {
            "eventTtl": "60m",
            "serviceNodePortRange": {
                "minPort": 30000,
                "maxPort": 32767
            }
        },
        "kubeSchedulerConfig": {
            "nodeResourcesFit": {
                "scoringStrategy": {
                    "type": "LeastAllocated",
                    "resources": [
                        {
                            "name": "cpu",
                            "weight": 1
                        },
                        {
                            "name": "memory",
                            "weight": 1
                        }
                    ]
                }
            }
        },
        "kubeControllerManagerConfig": {
            "podGcControllerConfig": {
                "terminatedPodGcThreshold": 12500
            },
            "horizontalPodAutoscalerControllerConfig": {
                "horizontalPodAutoscalerSyncPeriod": "15s"
            }
        }
    }
}
```
