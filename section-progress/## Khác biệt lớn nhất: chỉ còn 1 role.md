## Tổng quan: 2 role độc lập, gặp nhau qua ECR và SSM

Trên ECS có hai role runtime (execution và task). Trên EC2 **chỉ có một role gắn vào instance**, dùng chung cho cả máy lẫn app. Ngoài ra còn một role phía CI cho GitHub Actions:

```
ECS:  execution role (khởi động task)  +  task role (app)
EC2:  instance role  ← làm cả hai việc
```

Hệ quả: mọi thứ chạy trên máy (Docker daemon, CloudWatch agent, SSM agent, app NestJS) đều dùng chung quyền của role này. Muốn tách quyền như ECS thì phải tách ở tầng khác (ví dụ mỗi app một instance).

|                     | `gha-deploy-be`                                                        | `be-instance-role`                                  |
| ------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| Ai dùng             | GitHub Actions runner                                                  | EC2 (app, docker, SSM agent, CloudWatch agent)      |
| Cách lấy credential | OIDC → `AssumeRoleWithWebIdentity`                                     | EC2 `AssumeRole` → IMDS                             |
| Trust policy        | Federated OIDC, khóa theo repo và environment                          | `ec2.amazonaws.com`                                 |
| Quyền chính         | Push ECR, `ssm:SendCommand` (giới hạn tag), `ssm:GetCommandInvocation` | S3, Secrets Manager, ECR pull, SSM core, CloudWatch |
| Vai trò             | Build và ra lệnh                                                       | Pull image và chạy app                              |

Hai role **không tham chiếu nhau** trong IAM. Chúng chỉ gặp nhau gián tiếp qua:

- **ECR**: một bên push (ghi), một bên pull (đọc).
- **SSM**: một bên gửi lệnh, một bên nhận lệnh.
- **Tag `App=be-api`**: gắn trên instance, và là điều kiện trong `ssm:SendCommand`.

## Thứ tự tạo

```
0. Resource nền     : ECR repo "be", S3 bucket, secret prod/db-*
1. OIDC provider    : token.actions.githubusercontent.com (1 lần/account)
2. gha-deploy-be    : trust (OIDC) + permission (ECR push, SSM)
3. be-instance-role : trust (EC2) + permission + 2 managed policy
4. Instance profile : chứa be-instance-role
5. Launch EC2       : instance profile + tag App=be-api + IMDS hop limit = 2
6. Đặt /opt/deploy.sh trên máy
7. Chạy pipeline    : hai role "gặp nhau" qua ECR và SSM
```

Bước 2 và 3 đổi thứ tự được. Điều kiện bắt buộc: bước 0 xong trước (để có ARN cho policy) và bước 4 xong trước bước 5 (instance profile phải có trước khi launch). Nếu gắn profile sau khi instance đã chạy, dùng `aws ec2 associate-iam-instance-profile`, rồi chờ vài phút hoặc restart SSM agent để nhận credential.

## Bước 0: Chuẩn bị (làm 1 lần)

### Role `gha-deploy-be` (phía CI)

Tạo OIDC provider (1 lần cho cả account):

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

**Trust policy**: chỉ job thuộc đúng repo và environment `prod` mới assume được:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:my-org/be:environment:prod"
    }
  }
}
```

**Permission policy** của `gha-deploy-be`:

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:BatchCheckLayerAvailability"
      ],
      "Resource": "arn:aws:ecr:ap-southeast-1:123456789012:repository/be"
    },
    {
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ec2:ap-southeast-1:123456789012:instance/*",
      "Condition": {
        "StringEquals": { "ssm:resourceTag/App": "be-api" }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ssm:ap-southeast-1::document/AWS-RunShellScript"
    },
    {
      "Effect": "Allow",
      "Action": ["ssm:GetCommandInvocation", "ssm:ListCommandInvocations"],
      "Resource": "*"
    }
  ]
}
```

Hai statement `SendCommand` tách riêng vì quyền này kiểm tra trên **hai loại resource**: instance đích (giới hạn bằng tag) và SSM document. **Không có `iam:PassRole`**.

### Role `be-instance-role` (phía EC2)

**Trust policy**: cho dịch vụ EC2 đóng vai role này:

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "ec2.amazonaws.com" },
  "Action": "sts:AssumeRole"
}
```

**Instance profile**: EC2 không gắn trực tiếp role mà gắn qua _instance profile_ (một vỏ bọc chứa role). Tạo role bằng console thì AWS tự tạo profile cùng tên. Tạo bằng CLI thì phải làm thủ công:

```bash
aws iam create-role --role-name be-instance-role \
  --assume-role-policy-document file://ec2-trust.json

aws iam put-role-policy --role-name be-instance-role \
  --policy-name be-app --policy-document file://be-permissions.json

aws iam create-instance-profile --instance-profile-name be-instance-role
aws iam add-role-to-instance-profile \
  --instance-profile-name be-instance-role --role-name be-instance-role
```

**Permission policy của instance role** (`be-instance-role`), gộp quyền của cả hai giai đoạn cũ:

```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::my-app-uploads-prod/uploads/*"
    },

    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:123456789012:secret:prod/db-*"
    },

    {
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer"],
      "Resource": "arn:aws:ecr:ap-southeast-1:123456789012:repository/be"
    }
  ]
}
```

Thêm managed policy `AmazonSSMManagedInstanceCore` (để deploy qua SSM) và `CloudWatchAgentServerPolicy` (để đẩy log):

```bash
aws iam attach-role-policy --role-name be-instance-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam attach-role-policy --role-name be-instance-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
```

Secret ARN có hậu tố ngẫu nhiên nên phải dùng wildcard `prod/db-*`. `ecr:GetAuthorizationToken` bắt buộc `Resource: "*"` vì action này không hỗ trợ giới hạn theo resource.

### Launch EC2

```bash
aws ec2 run-instances ... \
  --iam-instance-profile Name=be-instance-role \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=App,Value=be-api}]' \
  --metadata-options HttpTokens=required,HttpPutResponseHopLimit=2
```

Ba tham số này là điểm nối quan trọng:

- `--iam-instance-profile`: cho máy có `be-instance-role`.
- Tag `App=be-api`: để `gha-deploy-be` tìm thấy máy (khớp condition của `SendCommand`).
- `HttpPutResponseHopLimit=2`: để container lấy được credential (xem Giai đoạn 3).

## Giai đoạn 1: Deploy (GitHub Actions → EC2)

Role `gha-deploy-be` dùng OIDC với trust policy khóa theo repo và environment (đã tạo ở Bước 0). Điểm khác so với ECS là **cách đưa code lên máy**. Cách khuyến nghị là **SSM Run Command**, không mở SSH, không cần key pair:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    environment: prod
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy-be
          aws-region: ap-southeast-1

      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - run: |
          docker build -t $REGISTRY/be:${{ github.sha }} .
          docker push $REGISTRY/be:${{ github.sha }}
        env:
          REGISTRY: ${{ steps.ecr.outputs.registry }}

      - name: Gửi lệnh deploy và chờ kết quả
        run: |
          CMD_ID=$(aws ssm send-command \
            --document-name "AWS-RunShellScript" \
            --targets "Key=tag:App,Values=be-api" \
            --parameters 'commands=["/opt/deploy.sh ${{ github.sha }}"]' \
            --query "Command.CommandId" --output text)

          # Lấy danh sách instance nhận lệnh rồi chờ từng máy xong
          for IID in $(aws ssm list-command-invocations --command-id "$CMD_ID" \
                         --query "CommandInvocations[].InstanceId" --output text); do
            aws ssm wait command-executed --command-id "$CMD_ID" --instance-id "$IID"
          done
```

Lưu ý: `send-command` là **bất đồng bộ**. Nếu chỉ gửi lệnh mà không chờ thì job xanh ngay cả khi `deploy.sh` lỗi. `aws ssm wait command-executed` thoát với mã lỗi khi lệnh fail, nên bước này làm pipeline đỏ đúng lúc. Đó cũng là lý do role cần `ssm:GetCommandInvocation` và `ssm:ListCommandInvocations`.

**Permission của `gha-deploy-be`** (đổi so với bản ECS):

- Push ECR: `ecr:GetAuthorizationToken`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:BatchCheckLayerAvailability`
- `ssm:SendCommand` giới hạn theo tag `App=be-api`, và `ssm:GetCommandInvocation`
- **Không còn `iam:PassRole`** vì role đã gắn sẵn vào EC2 qua instance profile, CI không phải "giao" role nào. `PassRole` là một đường leo thang đặc quyền kinh điển, nên bỏ được là lợi thế bảo mật nhỏ của EC2 so với ECS.

## Giai đoạn 2: Máy EC2 kéo image và chạy app

SSM agent trên máy chạy `/opt/deploy.sh` (với credential của **instance role**, không phải của GitHub):

```bash
#!/bin/bash
set -euo pipefail
TAG=$1
REGISTRY=123456789012.dkr.ecr.ap-southeast-1.amazonaws.com

aws ecr get-login-password --region ap-southeast-1 \
  | docker login --username AWS --password-stdin $REGISTRY

docker pull $REGISTRY/be:$TAG
docker rm -f be || true
docker run -d --name be --restart unless-stopped -p 3000:3000 \
  -e AWS_REGION=ap-southeast-1 \
  $REGISTRY/be:$TAG
```

`set -euo pipefail` để script dừng và trả mã lỗi khi một bước fail (nếu thiếu, SSM báo thành công dù `docker pull` lỗi). Lệnh `aws ecr get-login-password` ở đây không có access key nào. CLI tự lấy credential từ **instance role**, qua cơ chế ở giai đoạn sau.

## Giai đoạn 3: Cách credential đến được app

Tương tự `169.254.170.2` của ECS, EC2 có **Instance Metadata Service (IMDS)** ở `169.254.169.254`:

```
App / AWS SDK / CLI
      │ 1. PUT /latest/api/token            (IMDSv2: xin session token)
      │ 2. GET /latest/meta-data/iam/security-credentials/be-instance-role
      │        (kèm session token ở header)
      ▼
IMDS trả: AccessKeyId (ASIA...), SecretAccessKey, Token, Expiration
```

Credential là **tạm thời** (tự xoay, hết hạn sau vài giờ). Có thể kiểm tra thủ công trên máy:

```bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")

curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/be-instance-role
```

AWS SDK trong NestJS **tự làm hai bước này** (nằm trong default credential provider chain: env → shared file → container/IMDS), và tự refresh trước khi hết hạn. Code vẫn y hệt:

```ts
const s3 = new S3Client({ region: 'ap-southeast-1' }) // không truyền credentials
```

### Lưu ý riêng của EC2: chạy app trong Docker

Container gọi IMDS phải đi qua một hop mạng thêm (từ container ra host). IMDSv2 mặc định giới hạn **hop limit = 1**, nên container sẽ **không lấy được credential**. Hai cách xử lý:

- Đặt `HttpPutResponseHopLimit = 2` khi tạo instance (khuyến nghị)
- Hoặc chạy container với `--network host`

Triệu chứng nếu quên: app trong container báo `CredentialsProviderError` nhưng `aws sts get-caller-identity` chạy trực tiếp trên host thì bình thường.

Mọi container trên instance dùng chung một role. Nếu cần tách quyền theo service thì dùng ECS task role hoặc EKS IRSA.

## Luồng tổng thể khi deploy

```
GitHub Actions (gha-deploy-be)                          EC2 (be-instance-role)
1. OIDC token → assume role (kiểm repo + env)
2. docker build
3. ecr:GetAuthorizationToken → docker login
4. docker push (PutImage, Upload*)  ──► ECR có image :sha
5. ssm:SendCommand (tag App=be-api) ──► SSM agent nhận lệnh
                                          chạy /opt/deploy.sh <sha>
                                          ├─ ecr login + docker pull (đọc ECR)
                                          └─ docker run → app gọi S3 / Secrets
6. ssm wait / GetCommandInvocation ◄── kết quả lệnh (success / fail)
```

Nguyên tắc: **GitHub chỉ ghi ECR, EC2 chỉ đọc ECR**. Mỗi bên giữ đúng quyền cần thiết (least privilege). GitHub không đọc được S3 hay secret của app, và EC2 không push được image.

## Secrets Manager: chỉ còn một cách

Trên ECS có thể để ECS inject secret lúc khởi động. Trên EC2 **không có cơ chế inject đó**, nên app phải tự gọi SDK, hoặc script deploy lấy secret rồi truyền vào `docker run -e`:

```ts
const sm = new SecretsManagerClient({ region: 'ap-southeast-1' })
const { SecretString } = await sm.send(
  new GetSecretValueCommand({ SecretId: 'prod/db' }),
)
```

Cách này dùng quyền `secretsmanager:GetSecretValue` của instance role. Nếu truyền qua `docker run -e` thì mật khẩu sẽ lộ trong `docker inspect` và tiến trình, nên gọi từ code an toàn hơn.

## Mạng và database

Gần như giữ nguyên, chỉ thay "task" bằng "instance":

```
Internet
   │
CloudFront ──(OAC)──▶ S3 bucket FE (private)
   │
  ALB (public subnet)
   │ SG-ALB
   ▼
EC2 NestJS (private subnet)   SG-BE   ← cho inbound 3000 từ SG-ALB
   │
   ▼  inbound 3306 chỉ từ SG-BE
RDS MySQL (private subnet)    SG-DB
```

Điểm cần chú ý: EC2 ở private subnet cần đường ra để kéo ECR, gọi SSM, Secrets Manager. Dùng **NAT Gateway** hoặc **VPC endpoint** (`ecr.api`, `ecr.dkr`, S3 gateway endpoint, `ssm`, `ssmmessages`, `ec2messages`, `secretsmanager`). Thiếu chỗ này thì SSM agent không đăng ký được và lệnh deploy không tới máy.

## Bảng tổng hợp ai dùng role nào

| Hành động                   | Role dùng                                      | Khi nào    |
| --------------------------- | ---------------------------------------------- | ---------- |
| GHA push ECR, gửi lệnh SSM  | `gha-deploy-be` (OIDC)                         | Lúc deploy |
| SSM agent nhận lệnh         | Instance role (`AmazonSSMManagedInstanceCore`) | Lúc deploy |
| Máy kéo image ECR           | Instance role                                  | Lúc deploy |
| CloudWatch agent đẩy log    | Instance role                                  | Luôn chạy  |
| App gọi S3, Secrets Manager | Instance role                                  | App chạy   |
| Kết nối MySQL               | Không dùng IAM (SG + password)                 | App chạy   |

## So sánh nhanh ECS và EC2

|                             | ECS                               | EC2                                     |
| --------------------------- | --------------------------------- | --------------------------------------- |
| Số role runtime             | 2 (execution + task)              | 1 (instance role)                       |
| Phân quyền theo app         | Từng task một role riêng          | Cả máy chung 1 role                     |
| Nguồn credential            | `169.254.170.2`                   | IMDS `169.254.169.254`                  |
| Trust principal             | `ecs-tasks.amazonaws.com`         | `ec2.amazonaws.com`                     |
| Triển khai                  | Update ECS service                | SSM / CodeDeploy / SSH                  |
| `iam:PassRole` cho deploy   | Cần                               | Không cần                               |
| Inject secret lúc khởi động | Có                                | Không, app tự lấy                       |
| Vận hành                    | AWS lo scheduling, rolling update | Tự lo (hoặc dùng ASG + launch template) |

## Điều kiện để luồng deploy chạy được

1. Instance có **instance profile** đúng (`be-instance-role`).
2. Instance có tag **`App=be-api`**.
3. **SSM agent** chạy và role có `AmazonSSMManagedInstanceCore`.
4. Instance có đường mạng tới `ssm`, `ssmmessages`, `ec2messages` (NAT hoặc VPC endpoint), và tới ECR nếu pull trong mạng riêng.
5. IMDSv2 `HttpPutResponseHopLimit = 2` để container lấy được credential.
6. `/opt/deploy.sh` đã có trên máy và có quyền thực thi.

## Lỗi hay gặp

| Triệu chứng                                                     | Nguyên nhân thường gặp                                                                       |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Lệnh SSM không tới máy, instance không hiện trong Fleet Manager | Thiếu `AmazonSSMManagedInstanceCore`, hoặc không có đường mạng tới SSM                       |
| `send-command` không có target nào                              | Instance thiếu tag `App=be-api`, hoặc tag sai giá trị                                        |
| Job GHA xanh nhưng app không chạy bản mới                       | Không chờ kết quả lệnh SSM, hoặc `deploy.sh` thiếu `set -e`                                  |
| App trong Docker báo không có credentials                       | IMDSv2 hop limit = 1                                                                         |
| `docker pull` báo `no basic auth credentials`                   | Chưa chạy `aws ecr get-login-password`, hoặc instance role thiếu `ecr:GetAuthorizationToken` |
| `AccessDenied` khi gọi S3                                       | Instance role thiếu quyền hoặc sai prefix `uploads/*`                                        |
| GHA lỗi `AccessDenied` ở `ssm:SendCommand`                      | `gha-deploy-be` thiếu quyền (cả instance lẫn document), hoặc điều kiện tag không khớp        |
| GHA không assume được `gha-deploy-be`                           | Sai `sub` trong trust policy (repo, environment), hoặc thiếu `id-token: write`               |
| Gắn role vào instance mà vẫn không có quyền                     | Chưa gắn instance profile, hoặc vừa gắn nên credential chưa kịp cập nhật                     |
| Tạo role bằng CLI nhưng không chọn được khi launch EC2          | Quên tạo instance profile và `add-role-to-instance-profile`                                  |

Mẹo debug: SSM vào máy rồi chạy `aws sts get-caller-identity`. Kết quả hiển thị ARN dạng `assumed-role/be-instance-role/i-0abc...` là xác nhận instance role đã hoạt động.
