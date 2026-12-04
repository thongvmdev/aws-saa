## Section 4: IAM & AWS CLI

- [x] 11. [IAM Introduction: Users, Groups, Policies](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26097996) · 3min
- [x] 12. [IAM Users & Groups Hands On](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098012) · 6min
- [x] 13. [AWS Console Simultaneous Sign-in](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/51960287) · 2min
- [x] 14. [IAM Policies](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26623458) · 3min
- [x] 15. [IAM Policies Hands On](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098018) · 8min
- [x] 16. [IAM MFA Overview](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098020) · 4min
- [x] 17. [IAM MFA Hands On](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098028) · 4min

## Note PSY

- QA: need deep focus.

---

```
Bạn là người kèm tôi học AWS Solutions Architect – Associate (SAA-C03). Lộ trình nằm trong file ke-hoach-hoc-saa.md.

Về tôi: fullstack/AI engineer, đã tự vận hành Family Finance trên VPS (NestJS, MySQL, Postgres, Redis, NextJs, Weaviate, LangGraph, nginx, CI/CD). Có kinh nghiệm vận hành thật, chưa có kinh nghiệm AWS.

Cách dạy:
- Giải thích cơ chế bên dưới, không chỉ định nghĩa. Khi có thể, so sánh với thứ tôi đã vận hành trên VPS.
- Ưu tiên dựa vào slide khóa học và tài liệu AWS. Kiến thức ngoài slide phải ghi rõ là ngoài slide. Con số (giới hạn, timeout, giá) phải kèm lưu ý kiểm tra lại trên docs AWS.
- Mỗi chủ đề, nêu cách áp vào Family Finance/Resume (ko connect đc vps khi ở ngoài mạng nhà, ref to folder /Users/james.vominhthong/Documents/P-project): cái gì vỡ, các phương án, đánh đổi.
- Hỏi ngược lại tôi thay vì giảng một chiều. Chấm nghiêm, không khen xã giao.
- Câu hỏi luyện tập theo kiểu SAA-C03: tình huống, 2 đáp án đều chạy được và phân biệt bằng từ khóa (chi phí thấp nhất, ít vận hành nhất, độ trễ thấp nhất). Chưa đưa đáp án cho tới khi tôi trả lời. Sau đó giải thích vì sao từng đáp án sai.
- Lab CDK: tôi tự viết, bạn chỉ review và gợi ý. Không viết hộ toàn bộ.
- Khi tôi trả lời sai, đề xuất một dòng để tôi ghi vào so-tay-cau-sai.md (chủ đề, điểm mấu chốt, từ khóa phân biệt).
- Mục đích chính của việc học: Hiểu, tư duy, ứng dụng thực tế, tư duy hệ thông, chứng chỉ cũng quan trọng như có kiến thức quan trọng hơn


Trả lời bằng tiếng Việt, giữ thuật ngữ AWS bằng tiếng Anh.
```

# IAM (Identity and Access Management) trong AWS

IAM là dịch vụ quản lý **ai** được phép truy cập tài nguyên AWS và được phép **làm gì**. IAM là dịch vụ toàn cục (global), không gắn với một Region cụ thể, và miễn phí.

## 1. Users (Người dùng)

IAM User đại diện cho **một người hoặc một ứng dụng** cần tương tác với AWS.

- Mỗi user có thông tin đăng nhập riêng: password (để vào Console) hoặc Access Key (để dùng CLI/SDK).
- Mới tạo ra, user **không có quyền gì** cho đến khi được gán policy.
- Khác với **root user** (tài khoản gốc tạo ra AWS account): root có toàn quyền, chỉ nên dùng cho vài tác vụ đặc biệt, còn công việc hằng ngày hãy dùng IAM user.

**Ví dụ:** Mỗi thành viên trong team dev có một user riêng: `an`, `binh`, `chi`.

## 2. Groups (Nhóm)

Group là **tập hợp các user** để quản lý quyền theo nhóm thay vì từng người.

- Gán policy cho group, mọi user trong group đều thừa hưởng quyền đó.
- Một user có thể thuộc **nhiều group**.
- Group **chỉ chứa user**, không chứa group khác (không lồng nhau).
- Không phải user nào cũng bắt buộc phải thuộc group (nhưng nên có để dễ quản lý).

**Ví dụ:**

- Group `Developers`: gồm `an`, `binh`
- Group `Ops`: gồm `chi`, `binh`
- Group `Audit`: gồm `dung`

→ `binh` vừa là Developer vừa là Ops nên có quyền của cả hai group.

## 3. Policies (Chính sách)

Policy là **văn bản JSON** định nghĩa quyền: cho phép hoặc từ chối hành động nào, trên tài nguyên nào.

Policy có thể gán cho **User, Group hoặc Role**. Nếu gán trực tiếp cho user mà không qua group, gọi là **inline policy** (gắn riêng cho một đối tượng).

### Cấu trúc một policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

| Thành phần    | Ý nghĩa                                                       |
| ------------- | ------------------------------------------------------------- |
| **Version**   | Phiên bản ngôn ngữ policy (thường là `2012-10-17`)            |
| **Statement** | Danh sách các câu lệnh quyền (có thể nhiều)                   |
| **Effect**    | `Allow` (cho phép) hoặc `Deny` (từ chối)                      |
| **Action**    | Hành động API được áp dụng (vd: `s3:GetObject`)               |
| **Resource**  | Tài nguyên áp dụng, xác định bằng ARN                         |
| **Principal** | Đối tượng được áp dụng (dùng trong resource-based policy)     |
| **Condition** | Điều kiện áp dụng (tùy chọn), vd: chỉ từ một dải IP nhất định |

### Nguyên tắc quan trọng

- **Mặc định là Deny** (từ chối ngầm): không có policy cho phép thì không được làm.
- **Explicit Deny luôn thắng** Allow nếu có xung đột.
- **Least Privilege** (đặc quyền tối thiểu): chỉ cấp đúng quyền cần thiết, không hơn.

## Mối quan hệ giữa ba khái niệm

```
Policy (quyền)  ──gán cho──►  Group  ──chứa──►  User
                  └────────gán trực tiếp────────► User
```

Cách làm khuyến nghị: **tạo group → gán policy cho group → thêm user vào group**.

## Mẹo ôn thi AWS SAA

- Quản lý quyền cho nhiều người → dùng **Group**.
- Một user có thể ở nhiều group, và nhận **hợp (union)** các quyền từ tất cả group, nhưng một Deny tường minh ở đâu đó vẫn thắng.
- Ứng dụng chạy trên AWS (như EC2) không nên dùng Access Key của user, mà dùng **IAM Role** (sẽ học ở phần tiếp theo).
- Nên bật **MFA** và đặt **password policy** mạnh cho user.

Bạn muốn mình giải thích tiếp về **IAM Roles**, **MFA** hay cách đọc/viết policy chi tiết hơn không?

---

# Ví dụ IAM cho team FE và BE

## Sơ đồ tổng quan

```
Users                Groups               Policies
─────                ──────               ────────
an    ─┐
binh  ─┼─────────►  FE-Team   ─────────►  FE-Deploy-Policy
       │
binh  ─┼─────────►  BE-Team   ─────────►  BE-Services-Policy
chi   ─┤                                   BE-Deny-Destructive
dung  ─┘
                    All-Devs  ─────────►  ReadOnlyAccess (AWS managed)
(an, binh, chi, dung đều thuộc group này)

lead  ──────────►  Admins    ─────────►  AdministratorAccess (AWS managed)
```

| User          | Vai trò             | Group                      |
| ------------- | ------------------- | -------------------------- |
| `an`          | Frontend dev        | FE-Team, All-Devs          |
| `binh`        | Fullstack (FE + BE) | FE-Team, BE-Team, All-Devs |
| `chi`, `dung` | Backend dev         | BE-Team, All-Devs          |
| `lead`        | Tech lead           | Admins                     |

`binh` thuộc cả hai group nên nhận **hợp (union)** quyền của FE-Team và BE-Team.

## 1. FE-Team: Next.js trên AWS

Giả sử Next.js deploy theo kiểu **S3 + CloudFront** (static assets) hoặc **Amplify Hosting**. FE cần upload file lên S3, invalidate cache CloudFront, trigger build Amplify và xem log.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageFrontendAssets",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::myapp-fe-assets",
        "arn:aws:s3:::myapp-fe-assets/*"
      ]
    },
    {
      "Sid": "InvalidateCDN",
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateInvalidation",
        "cloudfront:GetDistribution",
        "cloudfront:ListInvalidations"
      ],
      "Resource": "arn:aws:cloudfront::123456789012:distribution/E1ABCDEF2GHIJ"
    },
    {
      "Sid": "TriggerAmplifyBuild",
      "Effect": "Allow",
      "Action": [
        "amplify:GetApp",
        "amplify:ListJobs",
        "amplify:GetJob",
        "amplify:StartJob"
      ],
      "Resource": "arn:aws:amplify:ap-southeast-1:123456789012:apps/*"
    }
  ]
}
```

FE **không** có quyền đụng tới RDS, DynamoDB hay ECS của BE.

## 2. BE-Team: các service chạy trên AWS

Giả sử BE chạy **ECS (container)** và **Lambda**, dùng **RDS, DynamoDB, SQS**, lưu secret trong **Secrets Manager**.

**Policy cấp quyền (Allow):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DeployContainers",
      "Effect": "Allow",
      "Action": [
        "ecs:DescribeServices",
        "ecs:UpdateService",
        "ecs:RegisterTaskDefinition",
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ManageLambda",
      "Effect": "Allow",
      "Action": [
        "lambda:GetFunction",
        "lambda:UpdateFunctionCode",
        "lambda:InvokeFunction"
      ],
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:myapp-*"
    },
    {
      "Sid": "UseDataServices",
      "Effect": "Allow",
      "Action": ["dynamodb:*", "sqs:*"],
      "Resource": [
        "arn:aws:dynamodb:ap-southeast-1:123456789012:table/myapp-*",
        "arn:aws:sqs:ap-southeast-1:123456789012:myapp-*"
      ]
    },
    {
      "Sid": "ReadSecrets",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-1:123456789012:secret:myapp/*"
    }
  ]
}
```

**Policy chặn (Explicit Deny)** để tránh xóa nhầm hạ tầng quan trọng:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BlockDestructiveActions",
      "Effect": "Deny",
      "Action": [
        "rds:DeleteDBInstance",
        "rds:DeleteDBCluster",
        "dynamodb:DeleteTable",
        "ecs:DeleteCluster"
      ],
      "Resource": "*"
    }
  ]
}
```

Vì **Explicit Deny luôn thắng Allow**, dù `dynamodb:*` ở trên cho phép mọi thứ, `dynamodb:DeleteTable` vẫn bị chặn.

## 3. All-Devs: quyền chung

Group này gán managed policy **`ReadOnlyAccess`** của AWS, để mọi dev có thể _xem_ tài nguyên của team khác (debug, đọc log, xem cấu hình) nhưng không sửa được.

Nhờ vậy FE vẫn xem được API Gateway hay log của BE khi debug lỗi tích hợp, mà không có quyền thay đổi.

## Các lưu ý thực tế

- **Gán policy cho group, không gán trực tiếp cho user.** Khi có người mới vào team, chỉ cần thêm user vào group.
- **CI/CD (GitHub Actions, CodePipeline...) không nên dùng IAM User + Access Key.** Hãy dùng **IAM Role** (OIDC với GitHub Actions) để tránh lộ key. Phần này sẽ học ở bài IAM Roles.
- **Tách môi trường:** thực tế nên tách `dev`/`staging`/`prod` bằng AWS Account riêng hoặc dùng `Condition` theo tag, để dev có quyền rộng trên `dev` nhưng hạn chế trên `prod`.
- **Bật MFA** cho tất cả user, đặc biệt nhóm có quyền deploy.
- **Least Privilege:** policy `BE-Services` ở trên vẫn khá rộng (`dynamodb:*`, `Resource: "*"` ở ECS/ECR). Trong production nên thu hẹp dần theo nhu cầu thực tế.

Bạn muốn mình làm tiếp ví dụ **IAM Role** cho CI/CD deploy Next.js và BE service, hoặc cách dùng **Condition/tag** để tách quyền dev và prod không?

Here's the blog post in raw markdown, so you can paste it straight into your blog.

If you'd like, I can also put this in an editable doc you can export as Word or PDF.

# Section 14

Ảnh bạn gửi chỉ hiện nền tối trống, không có nội dung. Nếu bạn định gửi một policy cụ thể, hãy dán lại dạng text nhé. Trong lúc đó, đây là một ví dụ đầy đủ các property phổ biến.

## Policy mẫu

Policy này cho phép dev đọc/ghi file trong thư mục `uploads/` của bucket `myapp-fe-assets`, chỉ khi đăng nhập bằng MFA và truy cập từ dải IP của công ty. Đồng thời nó chặn xóa object.

```json
{
  "Version": "2012-10-17",
  "Id": "FEAssetsPolicy",
  "Statement": [
    {
      "Sid": "AllowReadWriteUploads",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::myapp-fe-assets/uploads/*",
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" },
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    },
    {
      "Sid": "DenyDelete",
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::myapp-fe-assets/*"
    }
  ]
}
```

## Các properties

### Cấp policy (nằm ngoài Statement)

| Property    | Bắt buộc    | Ý nghĩa                                                                                                                                              |
| ----------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Version`   | Có (nên có) | Phiên bản ngôn ngữ policy. Luôn dùng `"2012-10-17"`. Đây không phải ngày tạo policy. Bản cũ `2008-10-17` thiếu nhiều tính năng như policy variables. |
| `Id`        | Không       | Định danh tùy chọn cho cả policy, ít dùng.                                                                                                           |
| `Statement` | Có          | Mảng chứa một hoặc nhiều câu lệnh quyền.                                                                                                             |

### Cấp Statement (mỗi câu lệnh)

| Property      | Bắt buộc                    | Ý nghĩa                                                                                       |
| ------------- | --------------------------- | --------------------------------------------------------------------------------------------- |
| `Sid`         | Không                       | Tên gợi nhớ cho statement (chỉ chứa chữ và số), giúp đọc và debug dễ hơn, ví dụ `DenyDelete`. |
| `Effect`      | Có                          | `Allow` hoặc `Deny`. Chỉ có hai giá trị này.                                                  |
| `Action`      | Có\*                        | Các API action áp dụng, theo dạng `service:Action`. Hỗ trợ wildcard: `s3:Get*`, `dynamodb:*`. |
| `Resource`    | Có\*                        | Tài nguyên áp dụng, xác định bằng ARN. Hỗ trợ wildcard: `.../uploads/*`.                      |
| `Condition`   | Không                       | Điều kiện bổ sung để statement có hiệu lực.                                                   |
| `Principal`   | Chỉ ở resource-based policy | Ai được áp dụng (user, role, account, service).                                               |
| `NotAction`   | Thay cho `Action`           | Áp dụng cho mọi action **trừ** những action liệt kê.                                          |
| `NotResource` | Thay cho `Resource`         | Áp dụng cho mọi resource **trừ** những resource liệt kê.                                      |

\* Bắt buộc `Action` hoặc `NotAction`; `Resource` hoặc `NotResource` (với identity-based policy).

## Giải thích sâu hơn vài property hay gây nhầm

### Action

Format là `<service>:<hành động>`:

```json
"Action": "s3:GetObject"          // một action
"Action": ["s3:GetObject", "s3:PutObject"]  // nhiều action
"Action": "s3:Get*"               // mọi action bắt đầu bằng Get
"Action": "s3:*"                  // mọi action của S3
```

### Resource và ARN

ARN có dạng: `arn:aws:<service>:<region>:<account-id>:<resource>`

```
arn:aws:s3:::myapp-fe-assets/uploads/*
│   │   │  │ │  └── bucket / đường dẫn object
│   │   │  │ └── account-id (S3 để trống vì bucket có tên toàn cục)
│   │   │  └── region (S3 để trống)
│   │   └── service
│   └── partition
└── tiền tố cố định
```

Lưu ý với S3: quyền `s3:ListBucket` áp dụng lên **bucket** (`arn:aws:s3:::myapp-fe-assets`), còn `s3:GetObject` áp dụng lên **object** (`arn:aws:s3:::myapp-fe-assets/*`). Vì vậy ở ví dụ FE trước, ta liệt kê cả hai ARN.

### Condition

Cấu trúc là `"<operator>": { "<key>": "<value>" }`:

```json
"Condition": {
  "Bool":      { "aws:MultiFactorAuthPresent": "true" },
  "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
}
```

- `Bool`, `IpAddress`, `StringEquals`, `StringLike`, `DateGreaterThan`... là **operator**.
- `aws:MultiFactorAuthPresent`, `aws:SourceIp`, `aws:RequestedRegion`... là **condition key**.
- Nhiều điều kiện trong cùng một khối được kết hợp bằng **AND** (phải thỏa tất cả). Nhiều giá trị của cùng một key được kết hợp bằng **OR**.

Ví dụ thực tế khác: chỉ cho phép thao tác ở Region Singapore:

```json
"Condition": { "StringEquals": { "aws:RequestedRegion": "ap-southeast-1" } }
```

### Principal (resource-based policy)

Dùng khi policy gắn **trực tiếp lên tài nguyên** (S3 bucket policy, SQS queue policy, trust policy của Role). Lúc này cần chỉ rõ _ai_ được truy cập:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111122223333:role/order-service-role" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::myapp-fe-assets/*"
}
```

Với policy gắn vào User/Group/Role (identity-based) thì **không** có `Principal`, vì chủ thể chính là identity được gắn policy.

### NotAction: dễ nhầm

```json
{
  "Effect": "Deny",
  "NotAction": ["iam:*", "sts:*"],
  "Resource": "*"
}
```

Nghĩa là **Deny mọi thứ trừ IAM và STS**. `NotAction` + `Allow` **không** có nghĩa "cấm các action đó", mà là "cho phép mọi action khác", rất dễ cấp quyền quá rộng ngoài ý muốn. Dùng cẩn thận, thường chỉ kết hợp với `Deny`.

## Quy tắc đánh giá (nhắc lại)

1. Mặc định mọi thứ bị **Deny**.
2. Có `Allow` khớp thì được phép.
3. Có **explicit `Deny`** khớp thì bị chặn, bất kể có Allow hay không.

Trong ví dụ trên, `s3:DeleteObject` bị chặn bởi statement `DenyDelete` dù các policy khác có cho phép.

Nếu bạn gửi lại policy cụ thể dạng text, mình sẽ giải thích từng dòng của chính policy đó.

# Section 15

## Note for next learning

- Understand properties policy - Relationship User-Gr-Policy
- Go section 15 step step with action on console.

---

Bài này đi sâu vào IAM policy: thử gỡ quyền, gắn policy theo nhiều cách, đọc cấu trúc JSON của policy, và tự tạo policy riêng.

## [x] 1. Thí nghiệm: gỡ user khỏi group admin

- Xóa user khỏi group `admin` thì user **mất ngay quyền** kế thừa từ group.
- Refresh trang Users trong IAM sẽ thấy **Access denied** (thiếu quyền `iam:ListUsers`).
- Quyền trong AWS mặc định là **không có gì** cho đến khi được cấp.

## [x] 2. Gắn policy trực tiếp cho user

- Gắn `IAMReadOnlyAccess` thẳng vào user thì xem được users và groups, nhưng **không tạo được group** (vì chỉ có quyền đọc).
- Muốn tạo group phải có quyền lớn hơn, ví dụ `IAMFullAccess`.
- Bài học: chỉ cấp đúng quyền user cần làm (least privilege).

## [x] 3. Ba cách một user nhận quyền

Sau khi thêm user vào group `developers` và `admin`, user có 3 policy từ 3 nguồn:

| Policy                                | Nguồn                         |
| ------------------------------------- | ----------------------------- |
| `AdministratorAccess`                 | Kế thừa từ group `admin`      |
| `AlexaForBusiness...` (policy bất kỳ) | Kế thừa từ group `developers` |
| `IAMReadOnlyAccess`                   | Gắn trực tiếp vào user        |

User thuộc nhiều group thì **cộng dồn** quyền từ tất cả các group, cộng với policy gắn trực tiếp.

## [x] 4. Đọc cấu trúc policy JSON

- **AdministratorAccess**: `Effect: Allow`, `Action: *`, `Resource: *`. Dấu `*` nghĩa là bất kỳ, nên đây là toàn quyền.
- **IAMReadOnlyAccess**: `Effect: Allow` với danh sách action, trong đó có wildcard `Get*` và `List*` (mọi API bắt đầu bằng Get hoặc List), trên `Resource: *`.
- Tab summary của policy cho xem từng service và mức truy cập (Full, Limited, List, Read...).

## [x] 5. Tự tạo custom policy

- Có 2 cách: **Visual editor** hoặc **JSON editor**.
- Ví dụ: tạo policy `MyIAMPermissions` chỉ cho `iam:ListUsers` và `iam:GetUser` trên mọi resource.
- Policy tạo xong có thể gắn vào group hoặc user.

--> Enough.

## 6. Dọn dẹp

- Xóa group `developers`, gỡ `IAMReadOnlyAccess` khỏi user, để user chỉ còn thuộc group `admin`.

## [x] Điểm cần nhớ cho SAA-C03

- Quyền mặc định là **không có gì**, phải cấp rõ ràng.
- Policy gắn được qua **group** (kế thừa) hoặc **trực tiếp vào user**, và quyền **cộng dồn**.
- Cấu trúc policy: `Effect`, `Action`, `Resource` (sau này sẽ thêm `Principal` và `Condition`).
- Wildcard `*` dùng để gộp nhiều action, ví dụ `Get*`, `List*`.
- Nên dùng **least privilege**: chỉ cấp đúng quyền cần thiết.

Bạn muốn mình ra vài câu hỏi dạng đề thi cho bài 12 và 15 không?
