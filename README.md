
### Pre-requisites
- AWS Account(s)
- aws-cli with keys configured to access your AWS account(s)
- kubectl (optional)
- docker desktop / podman desktop (optional)


Same AWS account can be used to have EKS cluster as well as the required aws resources or a separate aws account for eks `<eks-aws-account-id>` and application resources `<app-aws-account-id>`

This POC uses https://github.com/venkatpapana/poc-ssm-reader.git as client application. Clone and build it ready.



# App AWS Account

## Step 0
###  Create the SSM parameter in your aws account:
```
aws ssm put-parameter \
  --name "/poc/team-alpha/db-url" \
  --value "postgres://poc-db:5432/myapp" \
  --type SecureString \
  --region us-west-2 \
  --profile app-aws-profile
```

## Step 1 — Create the IAM role with Pod Identity trust policy:
```
# Same or different AWS Account where your resources reside
aws iam create-role \
  --role-name poc-pod-identity-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {
        "Service": "pods.eks.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ],
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "<eks-aws-account-id>"
        },
        "ArnLike": {
          "aws:SourceArn": "arn:aws:eks:<region>:<eks-aws-account-id>:cluster/<cluster-name>"
        }
      }
    }]
  }' \
  --profile app-aws-profile
```

## Step 2 — Attach policy with required permissions to the role:
```
## using SSM permissions for demo purpose, could by anything
aws iam put-role-policy \
  --role-name poc-pod-identity-role \
  --policy-name poc-ssm-read \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      # optional namespacing \
      "Resource": "arn:aws:ssm:us-west-2:<app-aws-account-id>:parameter/poc/team-alpha/*" 
    }]
  }' \
  --profile app-aws-profile
```

# EKS AWS Account

## Step 0 
### a. Create the EKS cluster:
```
eksctl create cluster \
  --name pod-identity-poc \
  --region us-west-2 \
  --nodegroup-name poc-nodes \
  --node-type t3.medium \
  --nodes 1 \
  --managed \
  --profile eks-aws-profile
  ```


Once Cluster is up and node is ready. Let's verify kubectl is talking to it:
```
kubectl get nodes
```

### b. Install the Pod Identity Agent add-on:
```
eksctl create addon \
  --name eks-pod-identity-agent \
  --cluster pod-identity-poc \
  --region us-west-2 \
  --profile eks-aws-profile
```

Verify it's running:
```
kubectl get daemonset eks-pod-identity-agent -n kube-system
```

## Step 1 — Create the ServiceAccount in the cluster:
```
kubectl create namespace poc
kubectl create serviceaccount ssm-reader-sa -n poc
```

## Step 2 — Create the Pod Identity Association:
```
aws eks create-pod-identity-association \
  --cluster-name pod-identity-poc \
  --namespace poc \
  --service-account ssm-reader-sa \
  --role-arn arn:aws:iam::<app-aws-account-id>:role/poc-pod-identity-role \
  --region us-west-2 \
  --profile eks-aws-profile
```

Verify it:
```
aws eks list-pod-identity-associations \
  --cluster-name pod-identity-poc \
  --region us-west-2 \
  --profile eks-aws-profile
```

# Make sure kubectl is pointing at your EKS cluster not minikube
```
kubectl config current-context
```
It should show something like:
`
{user}@pod-identity-poc.us-west-2.eksctl.io
`

If it's still pointing at minikube, switch it:
```
kubectl config use-context venkatp@pod-identity-poc.us-west-2.eksctl.io
```


# Now push the image to ECR — EKS can't pull from your local podman like minikube could, so we need a registry:

```
# Create an ECR repository in your app-aws-profile account
aws ecr create-repository \
  --repository-name poc-ssm-reader \
  --region us-west-2 \
  --profile eks-aws-profile

# Authenticate docker to ECR
aws ecr get-login-password \
  --region us-west-2 \
  --profile eks-aws-profile | docker login \
  --username AWS \
  --password-stdin <eks-aws-account-id>.dkr.ecr.us-west-2.amazonaws.com

# Tag and push
podman tag poc-ssm-reader:local \
  <eks-aws-account-id>.dkr.ecr.us-west-2.amazonaws.com/poc-ssm-reader:latest

podman push \
  <eks-aws-account-id>.dkr.ecr.us-west-2.amazonaws.com/poc-ssm-reader:latest
```

# Deploy it:
```
kubectl apply -f deployment-stage2.yaml

# Watch the pod come up
kubectl get pods -n poc -w
```

# Pod is running with no k8s secret, no keys anywhere. Check the logs:
```
kubectl logs -n poc -l app=poc-ssm-reader
```

# Cleanup
```
eksctl delete cluster \
  --name pod-identity-poc \
  --region us-west-2 \
  --profile eks-aws-profile
```
