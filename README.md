# Exercise 17: IRSA for Application Access

## Prerequisites
- AWS CLI installed and configured
- `eksctl` installed
- `kubectl` installed
- Replace `<ACCOUNT_ID>` with your AWS account ID in all YAML/JSON files

## Step 1: Create EKS Cluster

```bash
eksctl create cluster -f cluster.yaml
```

## Step 2: Verify OIDC Provider

```bash
aws eks describe-cluster \
  --name irsa-cluster \
  --query "cluster.identity.oidc.issuer"
```

## Step 3: Create DynamoDB Table

```bash
aws dynamodb create-table \
  --table-name PaymentTable \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

## Step 4: Create IAM Policy

```bash
aws iam create-policy \
  --policy-name DynamoDBIRSAPolicy \
  --policy-document file://dynamodb-policy.json
```

## Step 5: Create IAM Service Account (IRSA)

```bash
eksctl create iamserviceaccount \
  --cluster irsa-cluster \
  --namespace default \
  --name payment-sa \
  --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/DynamoDBIRSAPolicy \
  --approve
```

## Step 6: Deploy Application

```bash
kubectl apply -f payment-app.yaml
```

## Step 7: Verify Pod

```bash
kubectl get pods
```

## Step 8: View Logs

```bash
kubectl logs deployment/payment-app -f
```

Expected output shows PutItem, GetItem, and UpdateItem succeeding.

## Step 9: Verify from AWS

```bash
aws dynamodb scan \
  --table-name PaymentTable \
  --region us-east-1
```

## Step 10: Verify IRSA in Pod

```bash
kubectl exec -it <pod-name> -- sh
aws sts get-caller-identity
```

Expected output shows an assumed role ARN — no access keys used.
