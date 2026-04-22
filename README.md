# PQC-FileSigner

Ứng dụng desktop (Python + CustomTkinter) để ký số và xác minh chữ ký hậu lượng tử bằng thuật toán **ML-DSA-65** (`pqcrypto`).

## Tính năng chính
- Tạo cặp khóa ML-DSA-65 (`public_key.bin`, `private_key.bin`).
- Ký 1 tệp, nhiều tệp hoặc toàn bộ thư mục.
- Lưu chữ ký theo định dạng `.pqc_sig` (JSON metadata + chữ ký Base64).
- Xác minh 1 tệp, nhiều tệp hoặc thư mục.
- Kiểm tra toàn vẹn dữ liệu qua `file_sha256` trong metadata chữ ký.
- Hỗ trợ đọc chữ ký legacy (raw bytes, không metadata).
- Sinh báo cáo xác minh thư mục: `pqc_folder_report_YYYYMMDD_HHMMSS.txt`.
- Ghi log runtime tại `logs/app.log`.

## Cấu trúc dự án
```text
PQC-FileSigner/
├─ main.py
├─ README.md
├─ PQC-FileSigner.spec
├─ core/
│  ├─ __init__.py
│  ├─ crypto_engine.py
│  └─ file_handler.py
├─ ui/
│  ├─ __init__.py
│  ├─ main_window.py
│  └─ assets/
│     └─ app_background.png
└─ keys/                  # thư mục chứa khóa do ứng dụng tạo/tải
```

Lưu ý runtime:
- `logs/` được tạo tự động khi chạy app.
- Mỗi tệp được ký sẽ có thêm `<ten_tep>.pqc_sig`.
- Khi xác minh thư mục, app tạo `pqc_folder_report_*.txt` ngay trong thư mục được chọn.

## Định dạng chữ ký `.pqc_sig`
Mặc định app lưu chữ ký dưới dạng JSON UTF-8:

```json
{
  "format": "PQC-FILESIGNER-SIG-V1",
  "algorithm": "ML-DSA-65",
  "created_at_utc": "2026-03-25T01:23:45Z",
  "file_sha256": "...",
  "signer_fingerprint": "...",
  "signature_b64": "..."
}
```

Nếu không parse được JSON đúng chuẩn trên, app fallback sang chế độ legacy và coi nội dung là raw signature bytes.

## Yêu cầu môi trường
- Python 3.10+ (đã chạy tốt với 3.13).
- Hệ điều hành có GUI (Windows/Linux/macOS).

## Cài đặt
```bash
pip install customtkinter pqcrypto pillow
```

## Chạy ứng dụng
```bash
python main.py
```

## Đóng gói `.exe` (PyInstaller)
Dự án đã có sẵn file spec:

```bash
pyinstaller PQC-FileSigner.spec
```

## Quy trình sử dụng nhanh
1. Vào tab **Ký số**.
2. Tạo cặp khóa mới hoặc tải `private_key.bin`.
3. Chọn tệp/thư mục và ký để tạo `.pqc_sig`.
4. Vào tab **Xác minh**.
5. Tải `public_key.bin`, chọn dữ liệu + chữ ký để xác minh.
6. Nếu cần kiểm tra hàng loạt, dùng xác minh nhiều tệp hoặc xác minh thư mục để nhận báo cáo tổng hợp.

## Trạng thái xác minh thường gặp
- `HOP_LE`
- `THIEU_CHU_KY`
- `SAI_TOAN_VEN_DU_LIEU`
- `CHU_KY_KHONG_HOP_LE`
- `LOI_XU_LY`

## Ghi chú
- Thuật toán dùng thực tế là ML-DSA-65 từ `pqcrypto.sign.ml_dsa_65`.
- Khóa và chữ ký là dữ liệu nhị phân; cần bảo quản `private_key.bin` an toàn.
- Không commit khóa bí mật vào kho mã nguồn.
