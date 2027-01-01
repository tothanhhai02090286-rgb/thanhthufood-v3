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
- **Khung giá sỉ theo ngày hiệu lực** (xem hướng dẫn bên dưới)
- Hóa đơn, công nợ, doanh thu theo khoảng ngày
- AI nhận diện từ ảnh & giọng nói (Custom OpenAI-compatible / Gemini / InceptionLabs)
- Đồng bộ Google Drive đa thiết bị (qua Google Apps Script)

## Khung giá sỉ theo ngày hiệu lực

Bấm nút **🗓️ KHUNG GIÁ SỈ** trên header để mở bộ quản lý khung giá:

1. **Khách giữ giá cũ**: không cần làm gì — app tiếp tục dùng bảng giá hiện tại.
2. **Khách đổi giá**: chọn khách → chọn ngày hiệu lực (gợi ý sẵn `01/01/2027`) → bấm **➕ Tạo khung**. Khung mới tự sao chép giá khung liền trước; bạn chỉ sửa các mã cần đổi.
3. Bấm **💾 Lưu khung** → xem bảng đối chiếu **giá cũ → giá mới** → bấm **✅ Xác nhận lưu**.

Quy tắc hoạt động:
- Giá sỉ tự chọn theo **Ngày hóa đơn**: trước ngày hiệu lực dùng giá cũ, từ ngày hiệu lực dùng khung mới. Có banner cho biết đang dùng khung nào.
- Mỗi khách có thể có nhiều khung (VD `01/01/2027`, `01/06/2027`); trùng ngày không được phép.
- **Bảng giá gốc bị khóa** khi khách đã có khung ngày; không sửa đè giá cũ.
- Hóa đơn đã lưu giữ nguyên đơn giá tại thời điểm bán; báo cáo/lịch sử không bị tính lại.
- Nhập số liệu tháng tự chọn khung theo **từng ngày**; khung gốc đã khóa không bị ghi đè.
- Xuất/nhập JSON và đồng bộ Google Drive giữ đủ khung giá; dữ liệu/JSON cũ không có khung vẫn dùng bình thường.
- Không xóa được khung đã có hóa đơn sử dụng.

## Triển khai
Đã host sẵn trên GitHub Pages. Sau khi push code lên branch `main`, bật **Settings → Pages → Deploy from branch: main**.
