# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- **Danh mục và ưu tiên** ([danh mục AI](../khung-ai/danh-muc-ai.csv)): 15 hệ thống được rà, **11 là hệ thống AI** (A02, A04, A07, A09 là quy tắc viết tay), trong đó **8 có tác động nội bộ CAO** (A05, A08, A10, A11, A12, A13, A14, A15) và **4 là shadow AI** (A12–A15). Theo Luật 134 và NĐ 142, không hệ thống nào thuộc Danh mục QĐ 33/2026: 2 hệ thống `TRUNG_BINH` (A06, A13), 9 hệ thống `THAP`. Ưu tiên quản trị trước **A10 DriverFast**: hệ thống ra đề xuất về cơ hội việc làm, chưa triển khai nên còn kịp đặt kiểm soát, và rủi ro công bằng R01 có điểm 20 (tỷ số duyệt 0,66 theo khu vực, 0,77 theo tuổi). Song song, **dừng ngay bốn công cụ shadow A12–A15** vì chúng đang gửi dữ liệu ra ngoài mỗi ngày hoặc mỗi tuần (R06, R07 điểm 20; R08, R09 điểm 16) và dừng thì ít tốn kém.
- **Kiểm soát của quản trị dữ liệu dùng lại trên vòng đời AI** ([vòng đời](../../ngay-07/vong-doi.csv)): cơ sở pháp lý và đồng ý theo mục đích (K6) ở `DINH_HINH`; catalog và lineage (K1), quy tắc chất lượng (K2), phân loại trường (K3) ở `DU_LIEU`, K1 và K3 cả ở `XAY_DUNG`; DPIA (K7) ở `DINH_HINH` và cập nhật ở `KIEM_DINH`; ma trận truy cập (K4) ở `TRIEN_KHAI`; quy trình yêu cầu của chủ thể (K8) ở `TRIEN_KHAI` và `GIAM_SAT`; lịch lưu giữ và tiêu hủy (K5) ở `THU_HOI`.
- **Kiểm soát mới riêng cho AI**: M1 thẩm định công bằng định kỳ trên dữ liệu mới ở `GIAM_SAT` (phát hiện trôi dạt thiên lệch); M2 quy trình thu hồi quyết định và thông báo người bị ảnh hưởng, kiểm tra ở `KIEM_DINH` trước khi phát hành. Kèm theo: kiểm thử công bằng theo khu vực và tuổi trên tập holdout trước mỗi phiên bản, chặn mở rộng nếu tỷ số < 0,8 (R01, Y1, Y5).
- **Datasheet bắt buộc trước khi huấn luyện** ([datasheet DriverFast](../../ngay-07/datasheet.md)): không tập dữ liệu nào được dùng để huấn luyện hay huấn luyện lại khi chưa có datasheet đủ 7 mục có số liệu và dòng kết luận. **Owner nghiệp vụ của tập dữ liệu duyệt** (với DriverFast là Trưởng phòng Tuyển dụng tài xế), **Pháp chế đồng ký** khi tập có dữ liệu cá nhân. Datasheet được lập lại ở mỗi phiên bản tập dữ liệu; kết luận `DUNG_CO_DIEU_KIEN` thì các điều kiện phải thành yêu cầu kiểm được (như Y5, Y6) trước khi dùng. Tập DriverFast v1: 977 hồ sơ S1B_APP, kết luận `DUNG_CO_DIEU_KIEN`.
- **Thuộc tính nhạy cảm giữ riêng để kiểm định** ([quyết định thuộc tính](../../ngay-07/quyet-dinh-thuoc-tinh.csv)): `gioi_tinh`, `tuoi`, `hon_nhan` (Bộ luật Lao động 2019, khoản 8 Điều 3) và `khu_vuc` (nhãn lệch theo khu vực, tỷ số 0,66) để ở `KIEM_DINH`: không vào mô hình, chỉ mở cho người làm kiểm định công bằng và owner. Bỏ hẳn `ho_ten` (tên đệm đoán giới tính, V = 1,00) và `thiet_bi` (đoán nhóm tuổi, V = 0,33).
- **Bốn yêu cầu kiểm được từ nguyên tắc AI của OECD** ([yêu cầu kiểm được](../../ngay-07/yeu-cau-kiem-duoc.csv)): Y1 quyền con người: tỷ số tỷ lệ duyệt nhóm thấp nhất / cao nhất ≥ 0,8 theo giới tính và nhóm tuổi, Trưởng phòng Tuyển dụng tài xế, mỗi phiên bản. Y2 minh bạch: 100% thư từ chối nêu lý do và cách khiếu nại, gửi trong 5 ngày làm việc, Trưởng phòng Tuyển dụng tài xế, mỗi quyết định. Y3 an toàn: F1 ≥ 0,80 và không giảm quá 0,02 so với phiên bản trước trên tập kiểm định 195 hồ sơ, Trưởng phòng Tuyển dụng tài xế, mỗi phiên bản. Y4 trách nhiệm: 100% quyết định từ chối có người chịu trách nhiệm ghi danh, tra cứu được trong 30 ngày, Giám đốc vận hành, liên tục.

