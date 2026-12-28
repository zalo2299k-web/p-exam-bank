# p-exam-bank

Gói cập nhật ngân hàng câu hỏi cho P_Exam. App đọc `bank_manifest.json` và tải các gói trong `packs/`.

Tạo gói mới: `python tools\make_bank_update.py ... --base-url https://raw.githubusercontent.com/zalo2299k-web/p-exam-bank/main/packs` (xem hướng dẫn phần D2).
Thứ tự đưa lên: file `.zip` vào `packs/` trước, `bank_manifest.json` sau.
