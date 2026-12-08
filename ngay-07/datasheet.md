# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** ZEPHYRUS (lớp E305)
**Phiên bản tập dữ liệu:** v1, chỉ nguồn S1B_APP, 977 hồ sơ (1.000 hồ sơ trừ 23 hồ sơ đã phản đối huấn luyện), lập ngày 08/12/2026.

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? Tập được lập để huấn luyện DriverFast, mô hình giúp phòng Tuyển dụng tài xế của CaseCo rút thời gian duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày. Người yêu cầu là phòng Tuyển dụng tài xế; đề bài không nêu nguồn kinh phí nên nhóm không ghi ai bỏ tiền.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? DriverFast đề xuất duyệt hay từ chối từng hồ sơ ứng tuyển, và nhân viên tuyển dụng vẫn là người quyết định mời phỏng vấn (hệ thống A10 trong danh mục AI). Người chịu tác động là ứng viên tài xế, và mỗi quyết định ảnh hưởng trực tiếp tới cơ hội việc làm của họ.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế nộp qua app CaseCo năm 2025–2026 (nguồn S1B_APP), kèm nhãn `ket_qua` là quyết định duyệt hay từ chối. Sau khi loại S1A, S2, S3 và bỏ 23 hồ sơ đã phản đối huấn luyện, còn **977 hồ sơ** (từ 1000).
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Giới tính: Nam 88%, Nữ 12%. Tuổi: <30 27%, 30–39 43%, 40–49 26%, 50+ 4%. Khu vực: nội thành 44%, ngoại thành 37%, tỉnh lân cận 20%. Hai nhóm dưới 15% là **Nữ (122 hồ sơ)** và **50+ (40 hồ sơ)**. Tỷ số tỷ lệ duyệt thấp nhất / cao nhất dưới 0,8 ở **khu vực (0,66: tỉnh lân cận 38% so với 57%)** và **nhóm tuổi (0,77: 50+ 42% so với 30–39 55%)**, trong khi điểm test trung bình của các nhóm này không thấp hơn (tỉnh lân cận 73,0 so với 73,6; 50+ 74,1 so với 73,0). Theo giới tính tỷ số là 0,88, nhưng Nữ được duyệt ít hơn (48% so với 54%) dù điểm test cao hơn (75,4 so với 73,2).
- Dữ liệu thiếu có dồn vào một nhóm không? Có: `nam_kinh_nghiem` bị trống ở **25% hồ sơ Nữ** so với **3% hồ sơ Nam**.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? `ho_ten` nhận diện trực tiếp người; tên đệm tách từ `ho_ten` đoán được giới tính hoàn toàn (Cramér's V = 1,00). `thiet_bi` liên quan tới nhóm tuổi (V = 0,33) và việc `nam_kinh_nghiem` bị trống liên quan tới giới tính (V = 0,30), đều từ 0,2 trở lên. `khu_vuc`, `loai_xe`, `hon_nhan` có V dưới 0,1 với cả giới tính và nhóm tuổi.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? Cả bốn nguồn có mục đích ban đầu khác huấn luyện, nhưng chỉ **S1B_APP** (1.000 hồ sơ, 2025–2026) có ô đồng ý riêng, không bật sẵn, nêu rõ "kể cả huấn luyện mô hình", và chỉ hồ sơ đã đồng ý mới được xuất. S1A_APP (900 hồ sơ, 2023–2024) cũng do ứng viên tự nộp nhưng chỉ có điều khoản chung "cải thiện dịch vụ". S2_MOI_GIOI (450 hồ sơ) mua từ công ty môi giới với giá 120 triệu đồng, mục đích ban đầu không rõ, không có bằng chứng đồng ý. S3_DOI_TAC (250 hồ sơ) chuyển giao theo hợp đồng sáp nhập với mục đích "phục vụ vận hành".
- Nguồn nào bị loại, vì sao? Loại **S1A_APP, S2_MOI_GIOI, S3_DOI_TAC** (1.600 hồ sơ): không có đồng ý theo từng mục đích cho việc huấn luyện (Luật 91/2025). S2 còn có nhãn do môi giới tự gán, tương quan điểm test với nhãn chỉ -0,11, và S3 mang nhãn của hãng cũ theo tiêu chí khác CaseCo. Ba việc cần hỏi Pháp chế được ghi trong `quyet-dinh-nguon.csv`: xin đồng ý bổ sung cho S1A, rà hóa đơn và việc lưu giữ S2, và phạm vi "dữ liệu phục vụ vận hành" của S3.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn là quyết định duyệt hay từ chối do nhân viên tuyển dụng CaseCo gán từng hồ sơ, và dữ liệu không ghi tiêu chí chấm; điểm test chỉ tương quan +0,40 với nhãn nên nhãn còn phụ thuộc vào đánh giá riêng của người gán. Nhãn **lặp lại thiên lệch cũ của người gán**: tỉnh lân cận được duyệt 38% so với 57% ở nội thành và ngoại thành (tỷ số 0,66) dù điểm test gần bằng nhau (73,0 so với 73,6); nhóm 50+ được duyệt 42% so với 55% ở nhóm 30–39 (tỷ số 0,77) dù điểm test không thấp hơn (74,1 so với 73,0); Nữ được duyệt 48% so với Nam 54% dù điểm test cao hơn (75,4 so với 73,2). Mô hình học từ nhãn này sẽ lặp lại các chênh lệch đó nhanh hơn người.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Đã bỏ 23 hồ sơ có `phan_doi_huan_luyen = co` (quyền phản đối), từ 1.000 còn 977 hồ sơ. Bỏ hai cột `ho_ten` (nhận diện người, tên đệm đoán được giới tính với V = 1,00) và `thiet_bi` (đoán nhóm tuổi với V = 0,33). Bốn cột `tuoi`, `gioi_tinh`, `khu_vuc`, `hon_nhan` không vào mô hình mà giữ riêng để kiểm định công bằng; bốn đặc trưng đầu vào là `loai_xe`, `nam_kinh_nghiem`, `so_vi_pham`, `diem_bai_test`.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Huấn luyện và kiểm thử DriverFast để đề xuất cho nhân viên tuyển dụng sàng hồ sơ ứng tuyển tài xế mới, và đo công bằng của mô hình theo các cột giữ ở nhóm kiểm định.
- Không được dùng cho việc gì? (1) Không dùng để tự động từ chối hồ sơ mà không có nhân viên xem lại, vì nhãn còn thiên lệch theo khu vực, tuổi và giới tính. (2) Không dùng giới tính, tuổi, tình trạng hôn nhân hay `khu_vuc` làm đặc trưng của mô hình, và không tạo cờ "`nam_kinh_nghiem` bị trống" làm đặc trưng. (3) Không dùng cho mục đích khác tuyển ứng viên tài xế, ví dụ chấm điểm, xét thưởng hay khóa tài xế đang hoạt động. (4) Không gộp lại S1A, S2, S3 khi chưa có đồng ý cho mục đích huấn luyện.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Nhóm huấn luyện mô hình chỉ đọc các cột đặc trưng và nhãn theo `ma_ho_so`, không có `ho_ten`. Bốn cột kiểm định (`tuoi`, `gioi_tinh`, `khu_vuc`, `hon_nhan`) chỉ mở cho người làm kiểm định công bằng và Trưởng phòng Tuyển dụng tài xế, tách khỏi tập huấn luyện. Chỉ Pháp chế và Trưởng phòng Tuyển dụng tài xế được dò từ `ma_ho_so` về hồ sơ gốc để xử lý yêu cầu xóa hay phản đối. Không chia sẻ ra ngoài CaseCo.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Owner là **Trưởng phòng Tuyển dụng tài xế**; Data Engineering chỉ lưu trữ và vận hành (custodian). Tập được lập lại và đối chiếu danh sách phản đối trước mỗi lần huấn luyện lại (mỗi phiên bản mô hình), và rà soát số liệu theo nhóm mỗi quý.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Hồ sơ được tìm theo `ma_ho_so` và rút khỏi tập trong 10 ngày làm việc, rồi ghi vào danh sách phản đối để lần lọc sau luôn bỏ. Mô hình đã huấn luyện có hồ sơ đó phải được huấn luyện lại từ tập đã rút trong phiên bản kế tiếp, tối đa 90 ngày. Hai mốc 10 ngày và 90 ngày là đề xuất nội bộ của nhóm, cần Pháp chế xác nhận.

**Kết luận:** DUNG_CO_DIEU_KIEN

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau khi loại ba nguồn không có đồng ý và bỏ 23 hồ sơ phản đối, tập S1B_APP có cơ sở đồng ý cho mục đích huấn luyện nên dùng được về mặt pháp lý. Nhưng nhãn còn lệch (tỷ số duyệt 0,66 theo khu vực, 0,77 theo tuổi, Nữ được duyệt ít hơn dù điểm test cao hơn) và `nam_kinh_nghiem` thiếu dồn vào hồ sơ Nữ (25% so với 3%), nên chỉ dùng khi đạt hai điều kiện Y5 (kiểm và gán lại nhãn lệch) và Y6 (xử lý dữ liệu thiếu theo giới) trong `yeu-cau-kiem-duoc.csv`.
