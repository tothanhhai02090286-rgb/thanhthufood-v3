# 🍖 Thanh Thư Food — v3

Ứng dụng web quản lý bán hàng (bán lẻ & bán sỉ) cho shop thực phẩm, chạy hoàn toàn trong trình duyệt trên **GitHub Pages**.

## Nâng cấp chính so với bản v1/v2

| Tính năng | v2 (cũ) | v3 (mới) |
|---|---|---|
| Lưu trữ cục bộ | `localStorage` (giới hạn ~5MB) | **IndexedDB** (dung lượng gần như không giới hạn) |
| Đồng bộ Google Drive | Ghi đè toàn bộ, dễ mất dữ liệu | **Gộp theo từng bản ghi** có `updatedAt` — giữ bản mới hơn, tránh ghi đè nhầm |
| Tự động di trú dữ liệu | — | Tự động migrate dữ liệu cũ từ `localStorage` sang IndexedDB (chỉ 1 lần) |
| Khả năng chịu lỗi | — | Fallback tự động về `localStorage` nếu trình duyệt chặn IndexedDB |

## Tính năng
- Quản lý danh mục sản phẩm & giá bán lẻ / bán sỉ
- Quản lý khách hàng + **bảng giá sỉ riêng từng khách**
- Hóa đơn, công nợ, doanh thu theo khoảng ngày
- AI nhận diện từ ảnh & giọng nói (FreeLLMAPI / Gemini)
- Đồng bộ Google Drive đa thiết bị (qua Google Apps Script)

## Triển khai
Đã host sẵn trên GitHub Pages. Sau khi push code lên branch `main`, bật **Settings → Pages → Deploy from branch: main**.
