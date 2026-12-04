# AWS IAM Roles: Let AWS Services Act on Your Behalf

When EC2 or Lambda needs to call AWS APIs, it needs permissions just like a person does. An IAM Role is how AWS grants those permissions without you pasting access keys into your code. This post summarizes IAM Roles from the Ultimate AWS Certified Solutions Architect Associate (SAA-C03) course, with two backend examples that show how roles work in practice.

## What is an IAM Role

An IAM Role is an identity like a user, but **intended for AWS services**, not people. A service is attached to a role, and when the service calls an AWS API, it uses the role's permissions. If the role's permissions are correct, the call succeeds.

Example from the course: an EC2 instance wants to read something from AWS. You create a role with the right permissions and attach it to the instance, and the two work together as one entity.

Common roles:

- EC2 Instance Role
- Lambda Function Role
- CloudFormation Role

## Hands-on: creating a role for EC2

In the console, go to IAM, then Roles, then Create role:

1. Choose trusted entity type **AWS service**. This is the type you need to know for the exam.
2. Choose the service **EC2** and the use case EC2.
3. Attach the `IAMReadOnlyAccess` policy so the instance can read IAM.
4. Name it `DemoRoleForEC2`.
5. At the trusted entities step, the role is declared as one that the EC2 service can **assume**. This declaration is what makes it a role for EC2.
6. Review the permissions and create the role.

The role appears in the list but can't be used yet. You attach it to an instance in the EC2 section.

## Trust policy vs permissions policy

A role has two parts that answer different questions. The course only touches the first one, at the "trusted entities" step. The JSON below is extra material, so verify it against the course slides and AWS docs.

**The trust policy** answers "who can assume this role". For an EC2 role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

**The permissions policy** answers "what can the role do". For example, allow writes to one folder in a bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::my-backup-bucket/postgres/*"
  }]
}
```

When a service uses a role, AWS checks the trust policy first. If it fails there, the call never reaches the permissions check.

## Example 1: NestJS on EC2 backing up Postgres to S3

A NestJS app runs on EC2, dumps Postgres every night and uploads the dump to S3. Attach the role above (trust policy `ec2.amazonaws.com`, permission `s3:PutObject`) to the instance, then write code that declares no AWS keys at all:

```ts
import { Injectable, Logger } from "@nestjs/common";
import { Cron } from "@nestjs/schedule";
import { S3Client } from "@aws-sdk/client-s3";
import { Upload } from "@aws-sdk/lib-storage";
import { spawn } from "node:child_process";

@Injectable()
export class BackupService {
  private readonly logger = new Logger(BackupService.name);

  // No accessKeyId / secretAccessKey.
  // The SDK gets credentials from the Instance Role.
  private readonly s3 = new S3Client({ region: "ap-southeast-1" });

  @Cron("0 2 * * *") // 02:00 every night
  async backupPostgres() {
    const key = `postgres/db-${new Date().toISOString().slice(0, 10)}.sql.gz`;

    // pg_dump | gzip, streamed straight out, no temp file
    const dump = spawn("sh", ["-c", "pg_dump $DATABASE_URL | gzip"], {
      env: process.env,
    });

    const upload = new Upload({
      client: this.s3,
      params: { Bucket: "my-backup-bucket", Key: key, Body: dump.stdout },
    });

    await upload.done(); // uses the role's s3:PutObject permission
    this.logger.log(`Backup done: ${key}`);
  }
}
```

`DATABASE_URL` still lives in `.env` because it is a Postgres credential, not an AWS one. The role only replaces the credentials used to call AWS APIs.

Compared with the usual VPS approach (an access key in `.env`):

| | Access key in `.env` | EC2 + Role |
|---|---|---|
| Credential for calling S3 | Sits in a config file | No key in the repo or `.env` |
| If the machine is compromised | The key works from anywhere until you rotate it | Temporary credentials, rotated automatically (verify in AWS docs) |
| Revoking access | Delete the key, then fix every place that uses it | Edit or detach the role, no code changes |
| Scope of access | Easy to over-grant for convenience | Explicit policy: only `PutObject` on `postgres/*` |

A role does not stop an attacker who takes over the app, because anyone who can run code on the instance can use the role's permissions. It only limits the damage, which is why least privilege matters.

## Example 2: Lambda creating thumbnails from S3

Users upload images to `uploads-bucket`. An S3 event triggers a Lambda function, which creates a thumbnail and saves it to `thumbnails-bucket`. The Lambda needs an Execution Role with trust policy `lambda.amazonaws.com`, `s3:GetObject` on the source bucket and `s3:PutObject` on the destination bucket.

```ts
import { S3Client, GetObjectCommand, PutObjectCommand } from "@aws-sdk/client-s3";
import type { S3Event } from "aws-lambda";
import sharp from "sharp";

const s3 = new S3Client({}); // credentials come from the Execution Role

export const handler = async (event: S3Event) => {
  for (const record of event.Records) {
    const bucket = record.s3.bucket.name;
    const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));

    // Needs s3:GetObject
    const original = await s3.send(new GetObjectCommand({ Bucket: bucket, Key: key }));
    const buffer = Buffer.from(await original.Body!.transformToByteArray());

    const thumbnail = await sharp(buffer).resize(200, 200).jpeg().toBuffer();

    // Needs s3:PutObject
    await s3.send(
      new PutObjectCommand({
        Bucket: "thumbnails-bucket",
        Key: `thumb-${key}`,
        Body: thumbnail,
        ContentType: "image/jpeg",
      })
    );
  }
};
```

What happens when the code runs (this part goes beyond the course, so verify it):

1. The Lambda service assumes the Execution Role, because the trust policy allows `lambda.amazonaws.com`.
2. Temporary credentials are placed in the function's runtime environment.
3. `S3Client({})` finds those credentials automatically and signs each request.
4. AWS checks every call against the permissions policy. Any call that doesn't match gets `AccessDenied`.

If the code accidentally writes to `uploads-bucket`, `PutObject` is rejected because the role only has `PutObject` on `thumbnails-bucket`.

## One role, many instances, but not other services

With `"Principal": { "Service": "ec2.amazonaws.com" }` in the trust policy, the role can be attached to any EC2 instance, including three instances running at once. Lambda, ECS or Glue have different principals, so they are rejected at the `sts:AssumeRole` step, before permissions are even evaluated.

A few points to remember (beyond the course, verify against AWS docs):

- Instances sharing one role share the **same** permissions. If instances need different permissions, create separate roles.
- Editing or detaching the role affects every instance using it.
- The trust policy limits **which service** can assume the role, not **which resource** of that service. Whoever is allowed to attach a role to an instance (`iam:PassRole`) controls who can use it.

To use the permissions from another service, you have two options: create a separate role with that service's trust policy (the usual approach), or add the extra principal to the existing trust policy. The second works, but the services then share permissions, which makes over-granting easy.

## Summary

- An IAM Role grants permissions to an **AWS service** (EC2, Lambda, CloudFormation...), not to a person.
- The trust policy decides which service can assume the role. The permissions policy decides what the role can do.
- Code on EC2 or Lambda needs no access keys. The SDK gets credentials from the role.
- A role for EC2 can be attached to many instances, but another service can't use it unless the trust policy lists that service.
- Grant only the permissions needed (least privilege).

On the SAA-C03 exam, when an application on EC2 needs to access another AWS service and the question mentions "most secure" or "least operational overhead", the answer is usually to attach an IAM Role to the instance instead of storing access keys in a config file.
