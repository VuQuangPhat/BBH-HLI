# BBH-HLI: Biên bản họp giao ban HLI

Mã bộ não: VH-001 trong DANH_MUC_NAO (Sheet MASTER BRAIN). Link, ID chỉ lấy ở DANH_MUC_NAO.

## Dữ liệu ở đâu
- App nhiều người dùng, đăng nhập Google qua Firebase Auth (dự án Firebase `bbh-hli`).
- Dữ liệu làm việc nằm ở Firestore: `meetings` (biên bản, kèm `history`, `rev`, `locked`, `editUntil`), `taskStatus` (trạng thái và ghi chú từng việc, khóa `mid__tid`), `reports` (báo cáo phòng), `editors` (vai trò, phòng).
- Sheet bộ não "BBH giao ban HLI - dữ liệu" (tab hop, viec, HUONG_DAN) chỉ lưu bản đã ký, do chủ xuất từ app (Công cụ quản lý > Xuất sang Sheet). App không đọc Sheet.
- Không nối app đọc thẳng Sheet: làm vậy sẽ mất phần soạn, khóa sửa, phân quyền (anh Phát chọn phương án này ngày 21/12/2026).

## Xuất sang Sheet
- Chỉ tài khoản chủ (`OWNERS`) thấy nút. Điều kiện: cuộc họp đã khóa, có link biên bản đã ký, không có bản đang sửa.
- Mã họp GB-YYYYMMDD (họp thứ hai trong ngày thêm chữ b, c); mã việc = mã họp + số việc trong biên bản (2 chữ số).
- Ghi kiểu RAW (không chạy công thức). Xuất lại thì cập nhật đúng dòng theo mã, không xóa dòng. Cùng mã nhưng link khác thì từ chối.
- Quyền ghi lấy bằng `reauthenticateWithPopup` thêm scope `spreadsheets`, chỉ khi bấm xuất; đăng nhập thường của mọi người không đổi.
- Cần: Google Sheets API bật trong Google Cloud của dự án `bbh-hli`; tài khoản xuất có quyền sửa Sheet.
- `SHEET_ID` trong mã trang phải khớp DANH_MUC_NAO dòng VH-001 cột noi_ghi; đổi Sheet thì sửa cả hai.

## Quy tắc sửa
- Chỉ sửa và đẩy khi anh Phát nói rõ "sửa lên app".
- Tăng số "Phiên bản N" ở chân trang và đặt tên commit "Phiên bản N: ..." mỗi lần đẩy.
- Trang phải tự co giãn (máy tính rộng, điện thoại); kiểm ở cỡ rất hẹp, thường, rất rộng trước khi giao.
