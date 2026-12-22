# KHÔI PHỤC DỮ LIỆU SAU RANSOMWARE TỪ BACKUP STRATEGY MÔ PHỎNG

## 1. Thông tin sinh viên

- **Họ và tên:** Lại Thành Nhân
- **MSSV:** 1150080151
- **Lớp:** 11_ĐH_CNPM2
- **Ngành:** Công nghệ phần mềm
- **Môn học:** An toàn bảo mật hệ thống thông tin
- **Giảng viên hướng dẫn:** ThS. Phạm Trọng Huynh
- **Trường:** Đại học Tài nguyên và Môi trường TP. Hồ Chí Minh

## 2. Giới thiệu đề tài

Đề tài xây dựng một khung thực nghiệm nhằm đánh giá và so sánh
khả năng sao lưu, khôi phục dữ liệu sau sự cố ransomware thông qua
ba chiến lược Full Backup, Incremental Backup và Immutable Backup,
kết hợp với phương án đối chứng No Backup.

Quá trình thực nghiệm sử dụng bộ dữ liệu thực tế NapierOne,
kết hợp phương pháp Failure Injection và thuật toán SHA-256
để đánh giá khả năng phục hồi và tính toàn vẹn của dữ liệu.

## 3. Mục tiêu nghiên cứu

- Thu thập, tiền xử lý và phân tích dataset NapierOne.
- Xây dựng các chiến lược sao lưu và khôi phục dữ liệu.
- Mô phỏng các kịch bản sự cố trong môi trường kiểm soát.
- Đánh giá RPO, RTO, Storage Cost và Restore Success.
- Kiểm tra tính toàn vẹn dữ liệu bằng SHA-256.
- Kiểm thử khả năng bảo vệ bản sao lưu bằng MinIO Object Lock.
- Tái lập có chọn lọc và mở rộng phương pháp nghiên cứu
  của bài báo khoa học năm 2025.

## 4. Công nghệ sử dụng

| Công nghệ | Mục đích |
|---|---|
| Python 3.14 | Xây dựng chương trình thực nghiệm |
| Restic 0.19.1 | Sao lưu và khôi phục dữ liệu |
| Docker | Triển khai môi trường MinIO |
| MinIO | Lưu trữ bất biến và Object Lock |
| Boto3 | Kết nối S3 API |
| Pandas | Phân tích dữ liệu |
| Matplotlib | Trực quan hóa kết quả |
| Psutil | Đo mức sử dụng CPU và RAM |
| Hashlib | Kiểm tra SHA-256 |
| Pytest | Kiểm thử chương trình |

## 5. Bộ dữ liệu thực nghiệm

Sử dụng NapierOne Mixed File Dataset kết hợp dữ liệu tổng hợp.

| Thông số | Giá trị |
|---|---:|
| Số tập tin thực tế | 505 |
| Dung lượng dữ liệu thực tế | 222,45 MiB |
| Số định dạng | 5 |
| Định dạng | PDF, DOCX, XLSX, CSV, JPG |
| Số tập tin tổng hợp được tạo | 100 |
| Dung lượng dữ liệu tổng hợp | 25,44 MiB |
| Thuật toán xác minh | SHA-256 |

Nguồn dataset:
https://registry.opendata.aws/napierone/

## 6. Cấu trúc thư mục

```text
CUOI-KI/
├── backups/          # Kho dữ liệu sao lưu
├── config/           # Cấu hình thực nghiệm
├── dataset/          # Bộ dữ liệu thực nghiệm
│   ├── raw/
│   ├── extracted/
│   ├── clean/
│   ├── synthetic/
│   └── manifest/
├── img/              # Hình ảnh minh chứng
├── results/          # Kết quả và biểu đồ thực nghiệm
├── scripts/          # Mã nguồn chương trình
├── tests/            # Kiểm thử chương trình
├── workspace/        # Không gian thực nghiệm
├── .gitignore
├── requirements.txt
└── README.md
```

## 7. Các module chương trình

| File | Chức năng |
|---|---|
| 01_prepare_dataset.py | Tiền xử lý dữ liệu |
| 02_eda.py | Phân tích khám phá dữ liệu |
| 03_generate_synthetic.py | Tạo dữ liệu tổng hợp |
| 04_backup_pilot.py | Kiểm thử Full và Incremental Backup |
| 05_immutable_pilot.py | Kiểm thử Immutable Backup |
| 06_experiment.py | Điều phối thực nghiệm |
| 07_analyze_results.py | Phân tích và tạo biểu đồ |
| 08_final_summary.py | Tổng hợp kết quả cuối cùng |

## 8. Các chiến lược sao lưu

| Chiến lược | Mô tả |
|---|---|
| No Backup | Phương án đối chứng, không có bản sao lưu |
| Full Backup | Sao lưu toàn bộ dữ liệu tại mỗi phiên |
| Incremental Backup | Sử dụng chung repository và cơ chế Deduplication |
| Immutable Backup | Bảo vệ bản sao lưu bằng MinIO Object Lock |

## 9. Thiết kế thực nghiệm

Thực hiện 4 phương án trên 7 cấu hình kịch bản,
lặp lại 3 lần với các seed 42, 43 và 44.

Tổng số lượt thực nghiệm: 4 × 7 × 3 = 84.

| Giai đoạn | Số tập tin | Hoạt động |
|---|---:|---|
| T0 | 505 | Sao lưu lần đầu |
| T1 | 525 | Sao lưu lần hai |
| T2 | 545 | Sao lưu lần ba |
| T3 | 555 | Mô phỏng sự cố |

Các kịch bản kiểm thử:

- Normal.
- Data Loss.
- Data Corruption.
- Ransomware Simulation.
- Kiểm thử riêng khả năng bảo vệ kho sao lưu bằng Object Lock.

## 10. Kết quả thực nghiệm

### 10.1. Tổng hợp kết quả

| Nội dung | Kết quả |
|---|---:|
| Tổng số lượt thực nghiệm | 84/84 |
| Số bản ghi chỉ số sao lưu | 27 |
| PASS | 12 |
| PARTIAL | 72 |
| ERROR | 0 |
| Unit Test | 6/6 PASS |
| Kiểm thử Object Lock | 3/3 thành công |

PARTIAL thể hiện dữ liệu phục hồi chưa đạt 100%
so với trạng thái trước sự cố, không phải lỗi thực thi.

### 10.2. Khả năng phục hồi khi dữ liệu nguồn
bị ảnh hưởng 100% và bản sao lưu còn nguyên vẹn

| Chiến lược | Số file phục hồi | Tỷ lệ |
|---|---:|---:|
| No Backup | 0/555 | 0% |
| Full Backup | 545/555 | 98,20% |
| Incremental Backup | 545/555 | 98,20% |
| Immutable Backup | 545/555 | 98,20% |

Nguyên nhân không đạt 100% là có 10 tập tin phát sinh
sau phiên sao lưu cuối cùng tại T2.

### 10.3. Kết quả kiểm thử Object Lock

| Tiêu chí | Mutable | Immutable |
|---|---:|---:|
| Số lần kiểm thử | 3 | 3 |
| Số lần từ chối xóa phiên bản backup | 0 | 3 |
| Số file khôi phục mỗi lần | 0 | 545 |
| Tỷ lệ khôi phục snapshot T2 | 0% | 100% |

### 10.4. Đánh giá dung lượng lưu trữ tại T2

| Chiến lược | Dung lượng xấp xỉ |
|---|---:|
| Full Backup | 550 MiB |
| Incremental Backup | 190 MiB |
| Immutable Backup | 550 MiB |

Incremental Backup tiết kiệm khoảng 65% dung lượng
so với Full Backup trong môi trường thực nghiệm.

## 11. Hướng dẫn cài đặt

### Yêu cầu môi trường

- Python 3.14.
- Restic.
- Docker Desktop.
- MinIO.
- Bộ dữ liệu NapierOne.

### Clone repository

```bash
git clone https://github.com/ThanhNhan8386/LAB_AT_BMHTTT.git
cd LAB_AT_BMHTTT/CUOI-KI
```

### Cài đặt thư viện Python

Trên Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Kiểm tra môi trường

```powershell
python --version
restic version
docker --version
docker ps
```

MinIO trong môi trường thực nghiệm sử dụng:

- S3 API: http://127.0.0.1:9000
- Console: http://127.0.0.1:9001
- Retention Mode: COMPLIANCE
- Retention Period: 1 ngày

Cần chuẩn bị dataset, triển khai MinIO và kiểm tra
cấu hình các script trước khi chạy thực nghiệm.

## 12. Trình tự chạy chương trình

Các module được thực hiện theo thứ tự:

1. Chuẩn bị dataset.
2. Phân tích EDA.
3. Tạo dữ liệu tổng hợp.
4. Kiểm thử Full và Incremental Backup.
5. Kiểm thử Immutable Backup.
6. Thực hiện 84 lượt thực nghiệm.
7. Phân tích kết quả.
8. Tổng hợp báo cáo.

Kiểm thử chương trình:

```powershell
.\.venv\Scripts\python.exe -m pytest tests/
```

## 13. Hướng dẫn kiểm tra kết quả

Giảng viên có thể kiểm tra mã nguồn, hình ảnh
minh chứng và kết quả đã thực hiện tại:

- [Mã nguồn chương trình](./scripts/)
- [Bộ dữ liệu thực nghiệm](./dataset/)
- [Kết quả thực nghiệm](./results/)
- [Hình ảnh minh chứng](./img/)
- [Unit Test](./tests/)

Các file kết quả chính:

- experiment_config.json
- backup_metrics.csv
- recovery_metrics.csv
- completed.json

## 14. Kết luận

Đề tài đã xây dựng thành công một khung thực nghiệm
đánh giá khả năng sao lưu và khôi phục dữ liệu sau
sự cố ransomware.

Kết quả cho thấy Incremental Backup có ưu điểm về
tiết kiệm dung lượng, trong khi Immutable Backup
giúp bảo vệ phiên bản sao lưu trước thao tác xóa
trong thời gian retention.

Việc kết hợp các chiến lược sao lưu với SHA-256
góp phần nâng cao khả năng phục hồi và bảo đảm
tính toàn vẹn dữ liệu.

## 15. Hạn chế và hướng phát triển

- Mở rộng quy mô dataset.
- Thực nghiệm trên nhiều thiết bị và môi trường mạng.
- Đánh giá các chính sách retention khác nhau.
- Tích hợp cơ chế phát hiện và cảnh báo ransomware.
- Mở rộng triển khai trên máy chủ hoặc Cloud Storage.

## 16. Tài liệu tham khảo

- Ilau et al. (2025). Modelling and simulating
  organizational ransomware recovery: Structure,
  methodology, and decisions.
  https://doi.org/10.1093/cybsec/tyaf035

- NapierOne Dataset:
  https://github.com/simonrdavies/NapierOne

- Restic:
  https://github.com/restic/restic

- MinIO:
  https://github.com/minio/minio

## 17. Lưu ý an toàn

Đề tài chỉ phục vụ mục đích học tập và nghiên cứu.

Toàn bộ quá trình mô phỏng được thực hiện trên bản sao
dữ liệu trong môi trường kiểm soát, không sử dụng
ransomware thực tế và không tác động đến hệ thống bên ngoài.

Không chạy các kịch bản mô phỏng trên dữ liệu cá nhân
hoặc môi trường Production.

---

**Sinh viên thực hiện: Lại Thành Nhân - 1150080151**
