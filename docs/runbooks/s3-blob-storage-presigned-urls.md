# Runbook: S3 Blob Storage with Presigned URLs (Terraform)

Last updated: 2026-11-24 · Owner: Esther

## Purpose and scope

This runbook builds a private S3 bucket for application blobs, plus an IAM policy that lets your app sign short-lived upload and download URLs. It is packaged as an `s3-blob-store` module for `platform-templates`, deployed to account `288743750008` in `us-east-1`.

Use it when an app needs users to upload or download files without the bytes passing through the app server. The bucket stays fully private: the only way in from outside is a presigned URL your backend hands out.

Out of scope: CloudFront signed URLs, presigned multipart uploads for files over 5 GB, and SSE-KMS (one-line notes in Troubleshooting where they matter).

## How it works

```mermaid
sequenceDiagram
    participant C as Client (browser or app)
    participant B as Backend (signer role)
    participant S as S3 bucket (private)

    Note over C,S: Upload
    C->>B: 1. Request upload URL (content type)
    Note right of B: 2. Pick key, save it, sign PUT URL
    B->>C: 3. Presigned PUT URL + key
    C->>S: 4. PUT file bytes
    Note left of S: 5. Checks signature, expiry<br/>and the signer role permissions
    S->>C: 6. 200 OK
    C->>B: 7. Upload complete (key)

    Note over C,S: Download
    C->>B: 8. Request file (key)
    B->>C: 9. Presigned GET URL
    C->>S: 10. GET
    S->>C: 11. File bytes
```

The backend never handles file bytes. It authorizes each transfer by signing a URL, and S3 enforces the signer's permissions and the expiry when the URL is used.

## Prerequisites

You need Terraform 1.10 or later (for native S3 state locking), AWS CLI v2, and the `infra` CLI profile with rights to create S3 buckets and IAM policies.

| Item | Value |
| --- | --- |
| AWS account / region | `288743750008` / `us-east-1` |
| CLI profile | `infra` |
| State bucket | `emzeka-terraform-state-2026` |
| State key | `s3-blob-store/<env>/terraform.tfstate` (one key per environment) |
| Working folder | `C:\dev\platform-templates` (not a OneDrive path) |
| App role that will sign URLs | An existing IAM role, e.g. the ECS task role of the service |

Windows / PowerShell 5.1 notes:

- Run `$env:AWS_PROFILE = "infra"` at the start of every session; it does not persist.
- In PS 5.1, `curl` is an alias for `Invoke-WebRequest`. Type `curl.exe` to get real curl in the test steps.
- The module `source` must be a literal string; no variables or interpolation.

## Build the module

The module creates the bucket, a public-access block, ownership controls, encryption, versioning, a TLS-only bucket policy, lifecycle rules, optional CORS, and a signer IAM policy attached to your app role.

Layout:

```text
C:\dev\platform-templates\
  modules\s3-blob-store\
    versions.tf
    variables.tf
    main.tf
    outputs.tf
  examples\s3-blob-store\
    main.tf
```

### Step 1: versions.tf

```hcl
terraform {
  required_version = ">= 1.6"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
  }
}
```

### Step 2: variables.tf

```hcl
variable "name_prefix" {
  description = "Short prefix, e.g. the app name"
  type        = string
}

variable "environment" {
  description = "dev, staging or prod"
  type        = string
}

variable "object_prefix" {
  description = "Key prefix the signer may write and read, e.g. uploads/"
  type        = string
  default     = "uploads/"
}

variable "signer_role_names" {
  description = "IAM role names allowed to sign URLs (e.g. ECS task role)"
  type        = list(string)
  default     = []
}

variable "allowed_origins" {
  description = "Browser origins allowed to PUT/GET directly. Empty = no CORS rule"
  type        = list(string)
  default     = []
}

variable "noncurrent_version_days" {
  description = "Days to keep overwritten or deleted object versions"
  type        = number
  default     = 30
}

variable "force_destroy" {
  description = "Allow terraform destroy to empty the bucket. true only in dev"
  type        = bool
  default     = false
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

### Step 3: main.tf, the bucket and its guardrails

The account ID suffix keeps the bucket name globally unique. Every guardrail below is on by default; none should be turned off for blob storage.

```hcl
data "aws_caller_identity" "current" {}

locals {
  bucket_name = "${var.name_prefix}-${var.environment}-blobs-${data.aws_caller_identity.current.account_id}"
}

resource "aws_s3_bucket" "this" {
  bucket        = local.bucket_name
  force_destroy = var.force_destroy
  tags          = var.tags
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.this.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_ownership_controls" "this" {
  bucket = aws_s3_bucket.this.id
  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.this.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

### Step 4: main.tf, TLS-only policy, lifecycle and CORS

The policy rejects any request over plain HTTP. The lifecycle rule cleans up old versions and abandoned multipart uploads so storage cost does not creep.

```hcl
data "aws_iam_policy_document" "bucket" {
  statement {
    sid     = "DenyInsecureTransport"
    effect  = "Deny"
    actions = ["s3:*"]
    resources = [
      aws_s3_bucket.this.arn,
      "${aws_s3_bucket.this.arn}/*",
    ]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "this" {
  bucket     = aws_s3_bucket.this.id
  policy     = data.aws_iam_policy_document.bucket.json
  depends_on = [aws_s3_bucket_public_access_block.this]
}

resource "aws_s3_bucket_lifecycle_configuration" "this" {
  bucket = aws_s3_bucket.this.id

  rule {
    id     = "housekeeping"
    status = "Enabled"
    filter {}

    noncurrent_version_expiration {
      noncurrent_days = var.noncurrent_version_days
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }

  depends_on = [aws_s3_bucket_versioning.this]
}

# Only needed when a browser talks to S3 directly
resource "aws_s3_bucket_cors_configuration" "this" {
  count  = length(var.allowed_origins) > 0 ? 1 : 0
  bucket = aws_s3_bucket.this.id

  cors_rule {
    allowed_methods = ["GET", "PUT", "HEAD"]
    allowed_origins = var.allowed_origins
    allowed_headers = ["*"]
    expose_headers  = ["ETag"]
    max_age_seconds = 3000
  }
}
```

### Step 5: main.tf, the signer policy

A presigned URL carries the permissions of whoever signed it, and nothing more. So the app role needs `s3:PutObject` and `s3:GetObject` on the upload prefix; S3 checks those rights when the URL is used, not when it is created.

```hcl
data "aws_iam_policy_document" "signer" {
  statement {
    sid       = "PresignObjects"
    actions   = ["s3:PutObject", "s3:GetObject"]
    resources = ["${aws_s3_bucket.this.arn}/${var.object_prefix}*"]
  }
}

resource "aws_iam_policy" "signer" {
  name   = "${local.bucket_name}-signer"
  policy = data.aws_iam_policy_document.signer.json
  tags   = var.tags
}

resource "aws_iam_role_policy_attachment" "signer" {
  for_each   = toset(var.signer_role_names)
  role       = each.value
  policy_arn = aws_iam_policy.signer.arn
}
```

### Step 6: outputs.tf

```hcl
output "bucket_name" {
  value = aws_s3_bucket.this.id
}

output "bucket_arn" {
  value = aws_s3_bucket.this.arn
}

output "signer_policy_arn" {
  value = aws_iam_policy.signer.arn
}
```

### Step 7: call the module from an environment

`examples\s3-blob-store\main.tf`. Replace `ecs-task-role-myapp` with your real task role and `v1.2.0` with the tag you cut for this module.

```hcl
terraform {
  required_version = ">= 1.10"

  backend "s3" {
    bucket       = "emzeka-terraform-state-2026"
    key          = "s3-blob-store/dev/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}

provider "aws" {
  region = "us-east-1"
}

module "blob_store" {
  source = "git::https://github.com/emzeka-star/platform-templates.git//modules/s3-blob-store?ref=v1.2.0"

  name_prefix       = "myapp"
  environment       = "dev"
  signer_role_names = ["ecs-task-role-myapp"]
  allowed_origins   = ["http://localhost:3000"]
  force_destroy     = true

  tags = {
    Project     = "platform-templates"
    Environment = "dev"
  }
}

output "bucket_name" {
  value = module.blob_store.bucket_name
}
```

### Step 8: deploy

```powershell
$env:AWS_PROFILE = "infra"
Set-Location C:\dev\platform-templates\examples\s3-blob-store

terraform init
terraform fmt -recursive
terraform validate
terraform plan -out tfplan
terraform apply tfplan
```

Expect 10 resources on first apply with one signer role (9 if `allowed_origins` is empty). Note the `bucket_name` output; the app needs it as an environment variable.

## Generate presigned URLs

Your backend generates the URL with the AWS SDK; Terraform only provisions the bucket and permissions. Keep expiry short (5 to 15 minutes), and let the server choose the object key, never the client.

Rules that apply in every language:

- The backend picks the key, e.g. `uploads/<uuid>.png`, and saves it in the database before returning the URL.
- If you sign a PUT with a `ContentType`, the client must send exactly that `Content-Type` header, or S3 returns `SignatureDoesNotMatch`.
- A URL signed with role credentials dies when that session expires, even if its own expiry is later. IAM user keys allow up to 7 days.

### Quick GET test from the CLI

The CLI can presign downloads only, not uploads. Useful for a smoke test with your own credentials:

```powershell
aws s3 presign s3://<bucket_name>/uploads/test.txt --expires-in 300
```

### Python (boto3)

```python
import os
import uuid

import boto3
from botocore.config import Config

BUCKET = os.environ["BLOB_BUCKET"]
s3 = boto3.client("s3", region_name="us-east-1",
                  config=Config(signature_version="s3v4"))

def create_upload(content_type: str) -> dict:
    key = f"uploads/{uuid.uuid4()}"
    url = s3.generate_presigned_url(
        "put_object",
        Params={"Bucket": BUCKET, "Key": key, "ContentType": content_type},
        ExpiresIn=300,
    )
    return {"key": key, "upload_url": url}  # save key in the DB

def create_download(key: str) -> str:
    return s3.generate_presigned_url(
        "get_object",
        Params={"Bucket": BUCKET, "Key": key},
        ExpiresIn=300,
    )
```

### TypeScript (AWS SDK v3)

Needs `@aws-sdk/client-s3` and `@aws-sdk/s3-request-presigner`.

```typescript
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { randomUUID } from "node:crypto";

const s3 = new S3Client({ region: "us-east-1" });
const Bucket = process.env.BLOB_BUCKET!;

export async function createUpload(contentType: string) {
  const Key = `uploads/${randomUUID()}`;
  const uploadUrl = await getSignedUrl(
    s3,
    new PutObjectCommand({ Bucket, Key, ContentType: contentType }),
    { expiresIn: 300 },
  );
  return { key: Key, uploadUrl }; // save key in the DB
}

export function createDownload(Key: string) {
  return getSignedUrl(s3, new GetObjectCommand({ Bucket, Key }), { expiresIn: 300 });
}
```

### Using the URL from a client

The client does a plain HTTP `PUT` of the raw file bytes (not a multipart form) to the upload URL, then tells your backend it finished. Downloads are a plain `GET`, so a download URL can go straight into an `<img src>` or a link.

## Verify

The deployment is good when a signed PUT and GET succeed and every unsigned or plain-HTTP request fails with 403. Run these from PowerShell with `$env:AWS_PROFILE = "infra"` set.

- [ ] Bucket is fully private: all four flags show `true`.

```powershell
$bucket = terraform output -raw bucket_name
aws s3api get-public-access-block --bucket $bucket
```

- [ ] Encryption and versioning are on.

```powershell
aws s3api get-bucket-encryption --bucket $bucket
aws s3api get-bucket-versioning --bucket $bucket
```

- [ ] Signed upload works. Generate a PUT URL with `create_upload("text/plain")` from the Python section, then upload with the same content type. Expect HTTP 200.

```powershell
Set-Content -Path .\test.txt -Value "hello blob"
curl.exe -i -X PUT -H "Content-Type: text/plain" --data-binary "@test.txt" "<upload_url>"
```

- [ ] Signed download works. Generate a GET URL for the same key and expect HTTP 200 with `hello blob` in the body.

```powershell
curl.exe -i "<download_url>"
```

- [ ] Unsigned access is blocked. Expect 403 `AccessDenied`.

```powershell
curl.exe -i "https://$bucket.s3.us-east-1.amazonaws.com/<key>"
```

- [ ] Plain HTTP is blocked. Swap `https` for `http` in a valid signed URL; expect 403.
- [ ] Expiry works. Generate a URL with `ExpiresIn=60`, wait 2 minutes, request it; expect 403 `Request has expired`.
- [ ] Clean up the test object: `aws s3 rm s3://$bucket/<key>`.

## Troubleshooting

Most failures are a header mismatch, a missing permission on the signing role, or a region mismatch.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| 403 `SignatureDoesNotMatch` on PUT | Client sent a different `Content-Type` than was signed, or none | Send the exact header; or sign without `ContentType` |
| 403 `AccessDenied` on a signed URL | Signing role lacks `s3:PutObject`/`s3:GetObject`, or key is outside `object_prefix` | Check the policy attachment to the role; keep keys under `uploads/` |
| 403 `Request has expired` | URL past `ExpiresIn`, or the role session that signed it expired first | Shorter-lived URLs generated on demand; don't cache URLs |
| 301 `PermanentRedirect` or signature errors right after deploy | SDK client region differs from bucket region | Set `region: us-east-1` on the client |
| Browser shows a CORS error | Origin missing from `allowed_origins`, or rule not applied | Add the exact origin (scheme + host + port) and re-apply |
| `BucketAlreadyExists` on apply | Name taken globally | The account-ID suffix normally prevents this; change `name_prefix` |
| `OperationAborted: conflicting conditional operation` | Bucket of same name deleted moments ago | Wait a few minutes and re-apply |
| `BucketNotEmpty` on destroy | Versioned objects remain and `force_destroy = false` | See Teardown |
| `AccessDenied` with `kms` in the message | Bucket switched to SSE-KMS | Signer role also needs `kms:GenerateDataKey` and `kms:Decrypt` on the key |
| `curl` behaves oddly in PowerShell | `curl` is `Invoke-WebRequest` in PS 5.1 | Use `curl.exe` |

## Teardown and operations

In dev, `force_destroy = true` lets one `terraform destroy` empty and delete the bucket, including all object versions. In staging and prod keep it `false`, so a stray destroy cannot wipe user files.

```powershell
$env:AWS_PROFILE = "infra"
Set-Location C:\dev\platform-templates\examples\s3-blob-store
terraform destroy
```

If destroy stops on `BucketNotEmpty` with `force_destroy = false`, decide first whether the data matters. To proceed, set it to `true`, run `terraform apply` so the flag lands in state, then destroy.

Operational notes:

- One state key per environment: `s3-blob-store/dev/...`, `s3-blob-store/prod/...`.
- Never add a public bucket policy or ACL to serve files; hand out GET URLs, or put CloudFront with origin access control in front.
- Pin the module `source` to a tag and cut a new tag for any change to the module.
- Add server access logging or CloudTrail data events if you need an audit trail of who fetched what.
