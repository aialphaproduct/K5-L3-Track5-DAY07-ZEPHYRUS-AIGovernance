# TEAM · Track 5 · Day 07

- **Tên nhóm**: ZEPHYRUS
- **Lớp**: E305
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub           | Họ và tên           | MSSV        | Phân công |
| --: | -------------------- | ------------------- | ----------- | --------- |
|   1 | aialphaproduct       | Lưu Thanh Mỹ        | 2A202603532 | Phần 1 (#1): Chu trình 1–3 (vòng đời, sự cố, Y1–Y4) và ghi chép `lab-7.md` |
|   2 | thanhnt-da           | Nguyễn Trường Thành | 2A202603512 | Phần 2 (#2): Lab A bước 1–3 (nguồn gốc, datasheet mục 2, thuộc tính) |
|   3 | dungtran16042003-afk | Nguyễn Tấn Dũng     | 2A202603734 | Phần 3 (#3): Lab A bước 4–6 (datasheet mục 1, 3–7, kết luận, Y5–Y6, tự kiểm) |
|   4 | hann1holic           | Lê Huy Anh          | 2A202603786 | Phần 4 (#4): Lab B bước 7–9 (khảo sát, shadow AI, Luật 134, risk register) |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | @aialphaproduct | (không phân vai) | @aialphaproduct |
| Chu trình 2 · rủi ro AI | @aialphaproduct | (không phân vai) | @aialphaproduct |
| Chu trình 3 · yêu cầu kiểm được | @aialphaproduct | (không phân vai) | @aialphaproduct |
| Lab 7 | @thanhnt-da (Lab A bước 1–3), @dungtran16042003-afk (Lab A bước 4–6), @hann1holic (Lab B bước 7–9) | @thanhnt-da (rà và merge PR #5, #6, #7) | Mỗi người chạy script của phần mình; @thanhnt-da chạy `python3 -m labkit` trên `main` |

Nhóm không luân phiên vai theo từng chu trình mà chia Lab 7 thành bốn phần theo issue #1–#4 (xem cột Phân công). Bảng trên ghi theo commit và PR thực tế.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hann1holic

- Việc đã làm: Phụ trách Lab B bước 7–9 ([PR #5](https://github.com/aialphaproduct/K5-L3-Track5-DAY07-ZEPHYRUS-AIGovernance/pull/5)). Dùng Codex hỗ trợ phân loại 14 phản hồi khảo sát, bổ sung 4 công cụ shadow AI, đối chiếu mức rủi ro theo luật cho 11 hệ thống và lập sổ 10 rủi ro. Hai mục DriverFast sử dụng số liệu Lab A. Cả ba script kiểm tra Lab B đều chạy qua.
- Điều học được: Mức rủi ro theo luật và tác động nội bộ cần được đánh giá riêng. DriverFast có mức `THAP` theo luật vì tuyển dụng tư nhân nằm ngoài phạm vi Danh mục QĐ 33/2026, nhưng vẫn có tác động nội bộ `CAO` vì có thể ảnh hưởng đến cơ hội việc làm. Tỷ số duyệt thấp nhất/cao nhất theo khu vực là 0,66 trong dữ liệu Lab A, nên cần kiểm thử công bằng theo khu vực trước khi mở rộng triển khai.

### @thanhnt-da

- Việc đã làm: Phần 2 (#2), Lab A bước 1–3. Quyết định nguồn trong `quyet-dinh-nguon.csv`: chỉ giữ S1B_APP và lọc 23 hồ sơ đã phản đối huấn luyện (còn 977 hồ sơ), loại S1A, S2, S3. Viết mục 2 Thành phần của `datasheet.md` bằng số từ `kiem_datasheet.py`, và quyết định 15 cột trong `quyet-dinh-thuoc-tinh.csv` (giới tính, tuổi, hôn nhân, khu vực để `KIEM_DINH`; bỏ `ho_ten`, `thiet_bi` vì là biến đại diện). Có dùng trợ lý AI (Claude) để đọc số liệu và soạn lý do; nhóm đã kiểm lại với `ket-qua/so-lieu-datasheet.md`.
- Điều học được: Nhãn tốt chưa đủ để dùng một nguồn. S3 có tương quan điểm test với nhãn +0,38 nhưng vẫn phải loại vì dữ liệu chỉ được chuyển giao "phục vụ vận hành", không có đồng ý cho huấn luyện. Và bỏ một cột nhạy cảm không làm hết thiên lệch: tên đệm đoán được giới tính hoàn toàn (V = 1,00), còn tỉnh lân cận được duyệt 38% so với 57% dù điểm test gần bằng, nên phải giữ các cột đó riêng để còn đo được công bằng.
### @aialphaproduct

- Việc đã làm: Phụ trách Phần 1 (#1), Chu trình 1–3 ([PR #7](https://github.com/aialphaproduct/K5-L3-Track5-DAY07-ZEPHYRUS-AIGovernance/pull/7)). Điền 10 kiểm soát vòng đời vào `vong-doi.csv` (K1–K8 trải đều 7 giai đoạn từ DU_LIEU đến GIAM_SAT; M1 bổ sung GIAM_SAT để phát hiện thiên lệch trôi dạt, M2 bổ sung KIEM_DINH để xác nhận khả năng thu hồi trước khi phát hành). Điền 6 sự cố AI thực tế vào `su-co.csv` (S1–S6 phủ CONG_BANG, AN_NINH, GIAI_THICH, BEN_VUNG, TRACH_NHIEM, RIENG_TU; bốn giai đoạn gốc khác nhau, đủ bốn nhóm kiểm soát NIST; ba mức luật CAO). Điền 4 yêu cầu kiểm được vào `yeu-cau-kiem-duoc.csv` (Y1–Y4 phủ 4/5 nguyên tắc OECD: công bằng disparate impact ratio ≥ 0,8, minh bạch 100% thư từ chối có lý do, an toàn chênh lệch F1 ≤ 0,02, trách nhiệm 100% quyết định có owner tra được). Cả ba script `kiem_vong_doi.py`, `kiem_su_co.py`, `kiem_yeu_cau_ai.py` đều chạy qua, `py -m labkit` không còn lỗi. Có dùng trợ lý AI (Claude) để tra cứu số liệu và soạn mô tả; kiểm lại từng dòng với script trước khi push.
- Điều học được: Kiểm soát dữ liệu (N1–N6) là điều kiện cần nhưng chưa đủ cho AI: S4 (xe tự lái Uber Tempe) và S1 (DriverFast) đều qua được các cửa kiểm soát dữ liệu mà vẫn gây hại vì không có kiểm thử tình huống biên và không phát hiện nhãn lệch trước khi triển khai. Giai đoạn gốc của sự cố quan trọng hơn giai đoạn phát hiện: S1 bị phát hiện ở TRIEN_KHAI nhưng gốc rễ ở DU_LIEU — nhãn được gán sai từ trước khi mô hình được xây. Và một nguyên tắc OECD như "minh bạch" chỉ trở thành kiểm soát thực sự khi có con số (100% thư từ chối có lý do cụ thể, gửi trong 5 ngày làm việc) và owner là chức danh nghiệp vụ (Trưởng phòng Tuyển dụng tài xế), không phải bộ phận kỹ thuật.
### @dungtran16042003-afk

- Việc đã làm: Phần 3 (#3), Lab A bước 4–6 (PR #6). Viết mục 1, 3–7 của `datasheet.md` bằng số từ `ket-qua/so-lieu-datasheet.md`, chỉ ra nhãn của nhân viên tuyển dụng lặp lại thiên lệch theo khu vực, tuổi, giới tính và nêu 4 việc không được dùng tập dữ liệu. Chốt kết luận `DUNG_CO_DIEU_KIEN` và viết Y5 (kiểm và gán lại nhãn lệch, tỷ số duyệt ≥ 0,8) và Y6 (xử lý `nam_kinh_nghiem` bị trống, chênh lệch ≤ 5 điểm phần trăm theo giới). Review và approve PR #5 (Lab B) của @hann1holic. Có dùng trợ lý AI (Claude) để soạn nháp và chạy script kiểm; nhóm cần kiểm lại với số liệu, riêng mục 6 chưa đối chiếu ma trận truy cập Ngày 5 và hai mốc 10 ngày, 90 ngày ở mục 7 là đề xuất cần Pháp chế xác nhận.
- Điều học được: Một nguồn có đồng ý hợp lệ vẫn chưa đủ để dùng. S1B_APP qua được cửa pháp lý nhưng nhãn vẫn lệch: tỉnh lân cận được duyệt 38% so với 57% dù điểm test gần bằng (73,0 so với 73,6), nên kết luận đúng là "dùng có điều kiện" chứ không phải "dùng được". Điều kiện chỉ có giá trị khi viết thành yêu cầu có con số và owner, ví dụ tỷ số ≥ 0,8 thay cho "phải công bằng", để mỗi phiên bản mô hình đều đo lại được.
