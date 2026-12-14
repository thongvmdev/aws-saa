## Section 5: EC2 Fundamentals

**Mục tiêu:** thuê một máy ảo trên AWS, cấu hình, khóa mạng, cấp quyền cho nó đúng cách, và chọn cách trả tiền rẻ nhất cho từng loại workload.

| Câu hỏi                          | Bài    | Kiến thức chính                                                                                    |
| -------------------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| Đặt ngân sách thế nào?           | 31     | AWS Budget, làm **trước khi** tạo tài nguyên                                                       |
| Máy tự cài đặt lúc boot thế nào? | 32, 33 | EC2 basics, **User Data** (script chạy bằng root, chỉ một lần ở lần boot đầu)                      |
| Chọn máy cỡ nào?                 | 34     | Instance types (General, Compute, Memory, Storage Optimized), cách đọc tên như `m5.2xlarge`        |
| Ai được vào, qua port nào?       | 35, 36 | **Security Groups**, các port quen thuộc (22, 80, 443, 3389)                                       |
| Vào máy thế nào?                 | 37–42  | SSH (Linux/Mac/Windows), troubleshooting, EC2 Instance Connect                                     |
| Cho máy gọi AWS API thế nào?     | 43     | **IAM Role cho EC2**, thay cho access key                                                          |
| Trả tiền kiểu nào?               | 44–46  | On-Demand, Reserved, Savings Plans, Spot/Spot Fleet, Dedicated Host/Instance, Capacity Reservation |

**Nên tập trung**

- **Purchasing options** (bài 44–46) là phần đề thi hay hỏi nhất. Đề thường cho một tình huống rồi hỏi cách rẻ nhất. Ví dụ batch job chịu được gián đoạn thì dùng Spot, còn database chạy 24/7 thì dùng Reserved hoặc Savings Plans.
- **Security Groups** là nền cho VPC, ALB và RDS ở các section sau. Mẹo debug: **timeout** thường do Security Group, còn **connection refused** thường do ứng dụng.
- **SSH** bạn đã quen nên có thể lướt nhanh. Nếu dùng Mac thì bỏ bài 39 và 40, vì hai bài đó dành cho Windows.

**Liên hệ với Family Finance:** kiến trúc mục tiêu chạy ECS Fargate, nên EC2 chủ yếu liên quan đến phương án tự host Weaviate (EC2 + EBS) và máy chạy k6.

**Lộ trình gợi ý**

1. AWS Budget (bài 31).
2. EC2 basics, User Data, instance types.
3. Security Groups, SSH, IAM Role.
4. Purchasing options và Spot.
5. Quiz, rồi một lab CDK nhỏ: EC2 chạy nginx bằng User Data, xong thì `cdk destroy` để khỏi tốn tiền.

## List video: EC2 Fundamentals

_0 / 17 | 1hr 37min_

- [x] 31. [AWS Budget Setup](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098410) · 5min
- [x] 32. [EC2 Basics](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098112) · 4min
- [x] 33. [Create an EC2 Instance with EC2 User Data to have a Website Hands On](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098122) · 14min
- [x] 34. [EC2 Instance Types Basics](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098128) · 5min
- [ ] 35. [Security Groups & Classic Ports Overview](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098134) · 7min
- [ ] 36. [Security Groups Hands On](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098138) · 5min
- [ ] 37. [SSH Overview](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098142) · 3min
- [ ] 38. [How to SSH using Linux or Mac](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/13528044) · 7min
- [ ] 39. [How to SSH using Windows](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/13528046) · 6min
- [ ] 40. [How to SSH using Windows 10](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/16560336) · 5min
- [ ] 41. [SSH Troubleshooting](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/16666654) 📄 · 1min
- [ ] 42. [EC2 Instance Connect](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098164) · 3min
- [ ] 43. [EC2 Instance Roles Demo](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098166) · 4min
- [ ] 44. [EC2 Instance Purchasing Options](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098170) · 10min
- [ ] 45. [Spot Instances & Spot Fleet](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/18756818) · 9min
- [ ] 46. [EC2 Instances Launch Types Hands On](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/27694918) · 9min
- [ ] 2. [EC2 Fundamentals Quiz](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/quiz/5334510) ❓ Quiz

## Note

# [x] 31. [AWS Budget Setup](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098410) · 5min

## Tóm tắt bài giảng: AWS Budget Setup

## Mục tiêu

Thiết lập budget và cảnh báo để không tốn tiền, hoặc tốn rất ít, trong lúc học khóa này.

## [x] 1. Cấp quyền xem billing cho IAM user

- Vào **Billing and Cost Management** bằng IAM user, dù có quyền admin vẫn bị **Access Denied**. Mặc định chỉ root account mới xem được dữ liệu billing.
- Cách sửa:
  1. Đăng nhập bằng **root account**.
  2. Bấm vào tên account ở góc trên phải, chọn **Account**.
  3. Cuộn xuống mục **IAM user and role access to billing information** và bấm **Activate IAM Access**.
- Refresh lại trang billing, có thể mất một lúc mới thấy dữ liệu. Phần _Forecast_ có thể báo thiếu dữ liệu lịch sử (insufficient historical data).

## [x] 2. Đọc trang Billing

- **Dashboard** hiển thị chi phí month-to-date, chi phí dự báo của tháng và tổng chi phí tháng trước.
- **Bills**: chọn tháng cần xem, cuộn xuống **Charges by service** để xem số service đang hoạt động và chi tiết chi phí từng service theo Region.
  - Ví dụ trong bài: EC2 ở EU Ireland tốn $43. Trong đó NAT Gateway chiếm khoảng $35, phần còn lại là EBS và Elastic IP.
  - Nếu thấy phát sinh chi phí, vào Bills và xem Charges by service để biết nguồn gốc.
- **Free Tier**: xem mức dùng hiện tại, mức dự báo và so với giới hạn free tier. Nếu dự báo chuyển sang **màu đỏ** thì sẽ bị tính phí, cần tắt các tài nguyên đang chạy.

## [x] 3. Tạo Budget (menu **Budgets** bên trái → Create budget → dùng template _Simplified_)

| Loại budget             | Cấu hình                                             | Cảnh báo                                                                                                     |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Zero spend budget**   | Đặt tên (ví dụ "My Zero Spend Budget") và nhập email | Gửi email ngay khi chi tiêu chạm **$0.01**                                                                   |
| **Monthly cost budget** | Ví dụ **$10/tháng** và nhập email                    | 3 email cảnh báo: actual spend đạt **85%**, actual spend đạt **100%**, forecasted spend dự kiến đạt **100%** |

Trong demo, zero spend budget đã bị vượt vì tài khoản đó có chi tiêu thật, nên email gửi đến ngay.

## Điểm chính cần nhớ

- Nếu làm đúng theo khóa học thì gần như không mất tiền, nhưng vẫn nên đặt budget để phòng khi thao tác nhầm.
- Kết hợp **Budgets + Free Tier + Bills** để debug mọi vấn đề về chi phí và billing. Đây là kỹ năng cần thiết khi dùng AWS thực tế.

# [x] 32. 33, 34 [EC2 Basics](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/learn/lecture/26098112)

## [x] Bài 32: Giới thiệu EC2

**EC2 (Elastic Compute Cloud)** là dịch vụ IaaS của AWS. Nó gồm nhiều thành phần:

- **EC2 instance**: thuê máy ảo.
- **EBS volume**: ổ đĩa ảo gắn vào máy.
- **ELB (Elastic Load Balancer)**: chia tải giữa nhiều máy.
- **ASG (Auto Scaling Group)**: tự động tăng/giảm số máy.

**Khi tạo instance, bạn chọn:**

| Hạng mục  | Lựa chọn                                                   |
| --------- | ---------------------------------------------------------- |
| OS        | Linux (phổ biến nhất), Windows, macOS                      |
| CPU, RAM  | Tuỳ nhu cầu                                                |
| Storage   | Gắn qua mạng (EBS, EFS) hoặc gắn cứng (EC2 Instance Store) |
| Network   | Tốc độ card mạng, loại public IP                           |
| Firewall  | **Security Group**                                         |
| Bootstrap | **EC2 User Data**                                          |

**EC2 User Data**

- Là script chạy khi máy khởi động lần đầu (bootstrapping).
- **Chỉ chạy 1 lần**, không chạy lại ở các lần start sau.
- Chạy bằng **root**, nên mọi lệnh đều có quyền sudo.
- Dùng để cài update, cài phần mềm, tải file.
- Script càng dài thì máy càng lâu mới sẵn sàng.

## [x] Bài 33: Hands-on, tạo EC2 đầu tiên

**Các bước tạo (Console → EC2 → Instances → Launch instances):**

1. **Name tag**: ví dụ "My First Instance".
2. **AMI** (hệ điều hành): Amazon Linux 2, kiến trúc 64-bit x86. Bản này nằm trong Free Tier.
3. **Instance type**: `t2.micro` (1 vCPU, 1 GB RAM), Free Tier. Nếu region không có t2 thì dùng t3.micro.
4. **Key pair**: dùng để SSH. Chọn RSA, định dạng `.pem` (Mac, Linux, Windows 10+) hoặc `.ppk` (Windows 7/8 dùng PuTTY).
5. **Network, Security Group**: mở **SSH (22)** và **HTTP (80)** từ anywhere. Không cần HTTPS lúc này.
6. **Storage**: 8 GB gp2. Free Tier cho tối đa 30 GB EBS.
   - **Delete on termination = Yes** (mặc định): terminate instance thì volume bị xoá theo.
7. **Advanced, User Data**: dán script `ec2-user-data.sh`. Script này update, cài `httpd` và ghi file HTML "Hello World".

**Free Tier**: 750 giờ t2.micro mỗi tháng, tương đương chạy liên tục 1 máy.

**Sau khi launch:**

- Trạng thái đi từ _Pending_ sang _Running_ trong khoảng 10-15 giây.
- Thông tin cần biết:
  - **Instance ID**: định danh duy nhất.
  - **Public IPv4**: dùng để truy cập từ internet.
  - **Private IPv4**: dùng trong mạng nội bộ AWS.
- **Truy cập web phải dùng `http://`**, không phải `https://`, nếu không sẽ bị loading vô tận. Nếu vào quá sớm thì chờ vài phút rồi refresh.
- Trang web hiển thị **private IP**, vì script đã code như vậy.

**Vòng đời instance**

| Hành động     | Kết quả                                                       |
| ------------- | ------------------------------------------------------------- |
| **Stop**      | Ngừng tính tiền compute, giữ nguyên volume. Có thể start lại. |
| **Start**     | Chạy lại. **Public IP có thể đổi**, private IP giữ nguyên.    |
| **Terminate** | Xoá hẳn instance (và volume nếu bật delete on termination).   |

## [x] Bài 34: Các loại EC2 Instance

**Quy tắc đặt tên: `m5.2xlarge`**

- `m`: **class** (họ instance)
- `5`: **generation** (thế hệ, càng mới càng tốt)
- `2xlarge`: **size** (kích cỡ trong cùng class)

**6 nhóm chính**

| Nhóm                      | Dùng cho                                                                                     | Tên bắt đầu bằng                 |
| ------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------- |
| **General Purpose**       | Cân bằng CPU, RAM, network. Web server, code repo.                                           | T, M                             |
| **Compute Optimized**     | Cần CPU mạnh. Batch processing, media transcoding, HPC, ML, game server.                     | **C**                            |
| **Memory Optimized**      | Cần RAM lớn. In-memory DB, cache (ElastiCache), BI, xử lý big data real-time.                | **R** (RAM), X1, Z1, High Memory |
| **Storage Optimized**     | Đọc/ghi nhiều trên ổ local. OLTP, SQL/NoSQL, Redis, data warehouse, distributed file system. | **I, D, H1**                     |
| **Accelerated Computing** | GPU, chip chuyên dụng                                                                        | (đề cập tên, không đi sâu)       |
| **HPC Optimized**         | Tính toán hiệu năng cao                                                                      | (đề cập tên, không đi sâu)       |

**So sánh ví dụ**

| Instance    | vCPU | RAM    | Đặc điểm       |
| ----------- | ---- | ------ | -------------- |
| t2.micro    | 1    | 1 GB   | Free Tier      |
| r5.16xlarge | 16   | 512 GB | Nghiêng về RAM |
| c5d.4xlarge | 16   | 32 GB  | Nghiêng về CPU |

**Công cụ hữu ích**: [ec2instances.info](https://ec2instances.info) để so sánh mọi instance (giá On-Demand, Reserved, RAM, vCPU) và có thể search, sắp xếp.

## Điểm cần nhớ cho đề thi

1. User Data chạy **một lần, bằng root, lúc boot lần đầu**.
2. **Stop/start thì public IP đổi, private IP không đổi.**
3. Stop không tính tiền compute, terminate là xoá luôn.
4. Security Group mở port 22 (SSH) và 80 (HTTP). HTTPS là 443.
5. Nhận diện nhóm theo chữ cái: **C = compute, R = RAM, I/D/H1 = storage, T/M = general**.
6. Không cần thuộc từng instance, chỉ cần biết nhóm nào hợp workload nào.

Muốn mình ghi bản này vào [EC2-Fundamentals.md](section-progress/section5/EC2-Fundamentals.md) không? Mình chưa sửa file nào.
