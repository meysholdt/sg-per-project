# Per-Project Security Group Assignment for Ona EC2 Environments

Automatically assigns additional AWS security groups to Ona dev environments based on the Ona project they belong to. No changes to the Ona product are required.

## How It Works

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────────┐
│  Ona Runner   │────▶│  EC2 Instance     │────▶│  EventBridge Rule    │
│  starts env   │     │  enters "running" │     │  (state = running)   │
└──────────────┘     └──────────────────┘     └─────────┬────────────┘
                                                        │
                                                        ▼
                                              ┌──────────────────────┐
                                              │  Lambda Function     │
                                              │                      │
                                              │  1. Read project tag │
                                              │  2. Look up mapping  │
                                              │  3. Attach SGs       │
                                              └──────────────────────┘
```

1. When Ona starts a dev environment, it launches an EC2 instance tagged with `gitpod.dev/project-id` (the Ona project UUID) and `gitpod.dev/runner-id` (the runner UUID).
2. An EventBridge rule detects the instance entering the `running` state.
3. A Lambda function fires, reads the project ID tag, looks up the configured mapping, and attaches the additional security groups via `ModifyInstanceAttribute`.
4. The Ona-managed base security group is always preserved — the Lambda merges, never replaces.

The Lambda executes in under a second. Since the Ona supervisor takes 10–30 seconds to boot, the security groups are in place before the environment is network-reachable.

## Prerequisites

- An Ona EC2 runner deployed in your AWS account
- One or more security groups pre-created in the **same VPC** as the runner
- The Ona project UUIDs you want to map (visible in the Ona dashboard URL or via the API)
- IAM permissions to deploy CloudFormation stacks (IAM, Lambda, Events, Logs)

## Step-by-Step Setup

### 1. Create Security Groups

Create the security groups you want to assign in the same VPC as your Ona runner. For example:

| Security Group | Purpose |
|---|---|
| `sg-0abc123` | Access to backend databases |
| `sg-0def456` | Access to data warehouse |
| `sg-0zzz999` | Default access for all environments |

Note the security group IDs — you'll need them in step 3.

### 2. Find Your Runner ID and Project IDs

**Runner ID:** In the Ona dashboard, go to **Runners** and copy the runner UUID from the URL or details panel.

**Project IDs:** In the Ona dashboard, go to **Projects**. The project UUID is visible in the URL when you open a project (e.g., `https://app.gitpod.io/projects/<project-uuid>`).

### 3. Build the Mapping JSON

Create a JSON object that maps project UUIDs to lists of security group IDs:

```json
{
  "a1b2c3d4-5678-90ab-cdef-111111111111": ["sg-0abc123"],
  "a1b2c3d4-5678-90ab-cdef-222222222222": ["sg-0def456", "sg-0abc123"],
  "_default": ["sg-0zzz999"]
}
```

- **Keys** are Ona project UUIDs.
- **Values** are lists of additional security group IDs to attach.
- **`_default`** (optional) applies to any project not explicitly listed.
- The Ona base security group is always kept — you don't need to include it.

### 4. Deploy the CloudFormation Stack

#### Option A: AWS Console

1. Open the [AWS CloudFormation console](https://console.aws.amazon.com/cloudformation).
2. Click **Create stack** → **With new resources**.
3. Select **Upload a template file** and upload `ec2-project-sg-assignment.yaml`.
4. Fill in the parameters:
   - **Ona Runner ID**: Your runner UUID
   - **Project to Security Group Mapping**: The JSON from step 3
5. Click **Next** → **Next** → check **I acknowledge that AWS CloudFormation might create IAM resources with custom names** → **Submit**.

#### Option B: AWS CLI

```bash
aws cloudformation create-stack \
  --stack-name ona-sg-assignment \
  --template-body file://ec2-project-sg-assignment.yaml \
  --parameters \
    ParameterKey=RunnerID,ParameterValue="YOUR-RUNNER-UUID" \
    ParameterKey=ProjectSGMapping,ParameterValue='{"proj-uuid-1":["sg-xxx"],"_default":["sg-yyy"]}' \
  --capabilities CAPABILITY_NAMED_IAM

# Wait for completion
aws cloudformation wait stack-create-complete --stack-name ona-sg-assignment
```

### 5. Verify

1. Start a new Ona environment on the configured runner.
2. In the AWS Console, go to **EC2** → **Instances** → find the new instance (tagged `gitpod-environment-<id>`).
3. Check the **Security** tab — you should see the Ona base SG plus the additional SGs from your mapping.
4. Check **CloudWatch Logs** → `/aws/lambda/ona-sg-assignment-<runner-id>` for the Lambda execution log.

## Updating the Mapping

To change which projects get which security groups, update the stack:

```bash
aws cloudformation update-stack \
  --stack-name ona-sg-assignment \
  --use-previous-template \
  --parameters \
    ParameterKey=RunnerID,UsePreviousValue=true \
    ParameterKey=ProjectSGMapping,ParameterValue='{"proj-uuid-1":["sg-new"],"_default":["sg-yyy"]}' \
  --capabilities CAPABILITY_NAMED_IAM
```

Changes apply to newly started environments only. Running environments keep their current security groups.

## Removing the Integration

Delete the CloudFormation stack:

```bash
aws cloudformation delete-stack --stack-name ona-sg-assignment
```

This removes the Lambda, EventBridge rule, IAM role, and log group. Existing environments keep their security groups — the deletion only stops future assignments.

## Limitations

- **AWS SG limit:** Each instance can have at most 5 security groups. The Lambda will error (and log) if the merged list would exceed this.
- **Warm pools:** If the runner uses ASG warm pools, the `gitpod.dev/project-id` tag is applied after the instance enters `running` state (via `CreateTags`). The EventBridge rule fires on state change, which may be before the tag exists. Warm pool support would require an additional CloudTrail-based trigger.
- **Scope:** One stack per runner. If you have multiple runners, deploy one stack per runner with different parameters.

## Resources Created

| Resource | Name | Purpose |
|---|---|---|
| Lambda Function | `ona-sg-assignment-<runner-id>` | Reads tags, applies SGs |
| IAM Role | `ona-sg-assignment-<runner-id>` | Minimal EC2 + Logs permissions |
| EventBridge Rule | `ona-sg-assignment-<runner-id>` | Triggers on EC2 running state |
| Log Group | `/aws/lambda/ona-sg-assignment-<runner-id>` | Lambda execution logs (30-day retention) |

## IAM Permissions

The Lambda role has minimal permissions:

| Action | Scope |
|---|---|
| `ec2:DescribeInstances` | All instances (required for tag lookup) |
| `ec2:DescribeInstanceAttribute` | All instances |
| `ec2:ModifyInstanceAttribute` | Only instances tagged with the configured runner ID |
| `logs:CreateLogStream`, `logs:PutLogEvents` | Only the stack's log group |
