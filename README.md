## Step 1 — Create the EKS cluster:
```
eksctl create cluster \
  --name pod-identity-poc \
  --region us-west-2 \
  --nodegroup-name poc-nodes \
  --node-type t3.medium \
  --nodes 1 \
  --managed \
  --profile personal
  ```


Once Cluster is up and node is ready. Let's verify kubectl is talking to it:
```
kubectl get nodes
```

## Step 2 — Install the Pod Identity Agent add-on:
```
eksctl create addon \
  --name eks-pod-identity-agent \
  --cluster pod-identity-poc \
  --region us-west-2 \
  --profile personal
```

Verify it's running:
```
kubectl get daemonset eks-pod-identity-agent -n kube-system
```

## Step 3 — Create the IAM role with Pod Identity trust policy:
```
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
      ]
    }]
  }' \
  --profile personal
```

## Step 4 — Attach SSM read policy to the role:
```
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
      "Resource": "arn:aws:ssm:us-west-2:274578689245:parameter/poc/team-alpha/*"
    }]
  }' \
  --profile personal
```

## Step 5 — Create the SSM parameter in your personal account:
```
aws ssm put-parameter \
  --name "/poc/team-alpha/db-url" \
  --value "postgres://poc-db:5432/myapp" \
  --type SecureString \
  --region us-west-2 \
  --profile personal
```
## Step 6 — Create the ServiceAccount in the cluster:
```
kubectl create namespace poc
kubectl create serviceaccount ssm-reader-sa -n poc
```

## Step 7 — Create the Pod Identity Association:
```
aws eks create-pod-identity-association \
  --cluster-name pod-identity-poc \
  --namespace poc \
  --service-account ssm-reader-sa \
  --role-arn arn:aws:iam::274578689245:role/poc-pod-identity-role \
  --region us-west-2 \
  --profile personal
```

Verify it:
```
aws eks list-pod-identity-associations \
  --cluster-name pod-identity-poc \
  --region us-west-2 \
  --profile personal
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
# Create an ECR repository in your personal account
aws ecr create-repository \
  --repository-name poc-ssm-reader \
  --region us-west-2 \
  --profile personal

# Authenticate docker to ECR
aws ecr get-login-password \
  --region us-west-2 \
  --profile personal | docker login \
  --username AWS \
  --password-stdin 274578689245.dkr.ecr.us-west-2.amazonaws.com

# Tag and push
podman tag poc-ssm-reader:local \
  274578689245.dkr.ecr.us-west-2.amazonaws.com/poc-ssm-reader:latest

podman push \
  274578689245.dkr.ecr.us-west-2.amazonaws.com/poc-ssm-reader:latest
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