# VietReceipt OCR

[Tải bộ model v1](https://github.com/phamduyductam-design/VietReceipt-models/releases/download/v1.0.0/vietreceipt-ocr-v1.zip) từ GitHub Releases, không cần đăng nhập.

Gói gồm 210 tệp dùng cho phiên bản CPU của [VietReceipt](https://github.com/phamduyductam-design/vietreceipt-deploy). Trong đó có Header KIE, VietOCR, TATR, bộ phát hiện chữ ONNX, PaddleOCR cho Footer, bộ phân loại Footer và dữ liệu tiếng Việt của Tesseract. Bản này dùng Tesseract và quy tắc phân vùng dự phòng vì thiếu Reader PP-OCRv3 và PP-DocLayoutV3.

## Khôi phục bằng PowerShell

Chạy trong thư mục kho này, chọn đường dẫn đích mới bên ngoài kho Git.

```powershell
Invoke-WebRequest https://github.com/phamduyductam-design/VietReceipt-models/releases/download/v1.0.0/vietreceipt-ocr-v1.zip -OutFile vietreceipt-ocr-v1.zip
$expected = (Get-Content SHA256SUMS).Split(' ')[0]
if ((Get-FileHash vietreceipt-ocr-v1.zip -Algorithm SHA256).Hash -ne $expected) { throw 'SHA256 mismatch' }
Expand-Archive vietreceipt-ocr-v1.zip -DestinationPath ../private-runtime
$env:VIETRECEIPT_RUNTIME = (Resolve-Path ../private-runtime).Path
```

Sau khi giải nén, thư mục đích có hai thư mục con là `models` và `deploy`. Tệp `manifest.json` chứa SHA-256 từng tệp. Làm tiếp theo hướng dẫn triển khai Modal trong kho web, bỏ qua bước stage_runtime.py. Mã truy cập được quản lý riêng bằng Modal Secret.
