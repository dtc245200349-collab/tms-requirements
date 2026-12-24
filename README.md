# TMS • Hệ thống quản lý đào tạo ICTU
AMS331 | Phân tích và quản lý yêu cầu | 12 tháng | 3 BA, 5 Dev, 2 QA, 1 PO và 1 RE Lead

## Ma trận truy vết
|Nhu cầu|Tính năng|Ca sử dụng|Kiểm thử|
|---|---|---|---|
|#1 NEED-01|#3 FEAT-01|#6 UC-DK-01|TC01 – tranh chỗ cuối, TC02 – thiếu tiên quyết|
|#1 NEED-01|#4 FEAT-02|#7 UC-TKB-01|TC03 – lịch hợp lệ, TC04 – trùng phòng|
|#2 NEED-02|#5 FEAT-03|#8 UC-CT-01|TC05 – tổng tín chỉ, TC06 – bản nháp|

## Kế hoạch
- Phase 1 — MVP (tháng 1–4) • Đăng ký và xếp lịch
- Phase 2 — Enhanced (tháng 5–8) • Tra cứu chương trình
- Phase 3 — Advanced (tháng 9–12) • Cảnh báo học vụ và báo cáo. Chưa có issue trong mẫu.

## Tự kiểm tra 5.3.10
1. Theo kế hoạch ban đầu, Backlog có 3 thẻ (#2, #5, #8), In Analysis có 3 (#1, #4, #7), Specified có 2 (#3, #6). Ba cột cuối đều trống vì chưa có bằng chứng triển khai. #4 và #7 bị blocked do thiếu xác nhận phòng và ca. Dev có thể bắt đầu #6 với dữ liệu lịch mẫu vì đã có tiêu chí nghiệm thu và nhãn ready-for-dev. Tích hợp cần lịch thật từ #4.
2. Template giúp người viết nhớ các trường như FEAT cha và tiêu chí nghiệm thu. Actions kiểm tra xem số issue có trỏ đúng FEAT và FEAT có liên kết ngược hay không. Có thể dùng riêng từng công cụ. Chỉ dùng mẫu vẫn có thể để trống, chỉ dùng Actions thì người viết phải sửa lỗi sau khi gửi.
3. Auto-add bỏ sót UC thiếu nhãn. Check Traceability quét cả tiêu đề UC và mục FEAT cha khi mở, sửa hoặc vào 09 giờ thứ Hai giờ Việt Nam. BA xem lỗi ở Actions, bổ sung nhãn và hai liên kết rồi chạy lại. Nếu cả tiêu đề và nội dung đều không nhận diện được UC, BA rà soát các issue needs-analysis chưa có nhãn loại.
4. Xem mã đầy đủ trong .github/workflows/tms.yml. Khi mở issue thường, workflow thêm needs-analysis. Với bug, điều kiện của job sai nên bỏ qua. Sau khi duyệt, BA gỡ needs-analysis và thêm ready-for-dev.
5. Với 12 người và 80 UC, nhóm có thể chia bộ lọc theo phase, NEED và người phụ trách. Khi một FEAT thay đổi, khó tổng hợp UC và test bị ảnh hưởng nếu chỉ dựa vào liên kết tay. RE Lead duyệt ma trận mỗi tuần, QA cập nhật mã test, BA ghi thay đổi bằng CR. Khi cần bắt buộc phê duyệt nhiều cấp hoặc quản lý nhiều baseline, cân nhắc công cụ RM chuyên dụng.

## Chi tiết 8 issue
### #1 [NEED-01] Tự động hóa đăng ký môn học
In Analysis • Phase 1 — MVP • feature, NEED-01, P0-Critical, FURPS-F, needs-analysis

#### Nhu cầu
NEED-01 — Rút thời gian xử lý đăng ký từ 5 ngày xuống dưới 1 ngày.
#### Phạm vi và tiêu chí nghiệm thu
Phòng Đào tạo đo từ lúc nhận yêu cầu đến lúc trả kết quả. Mỗi hồ sơ hợp lệ phải có kết quả trong 24 giờ, không nhập lại dữ liệu.
#### Kano và phụ thuộc
Performance • Cần dữ liệu lớp mở và lịch học.
#### Yêu cầu con
- [ ] #3 FEAT-01
- [ ] #4 FEAT-02

### #2 [NEED-02] Minh bạch thông tin đào tạo
Backlog • Phase 2 — Enhanced • feature, NEED-02, P1-High, FURPS-F, needs-analysis

#### Nhu cầu
NEED-02 — Sinh viên cần tự tra cứu đúng chương trình áp dụng cho khóa học.
#### Phạm vi và tiêu chí nghiệm thu
Sinh viên xem được toàn bộ học phần bắt buộc và tự chọn theo bản đã công bố. Đối chiếu mã môn và số tín chỉ với bản gốc phải khớp.
#### Kano và phụ thuộc
Basic • Cần chương trình đã duyệt.
#### Yêu cầu con
- [ ] #5 FEAT-03

### #3 [FEAT-01] Đăng ký trực tuyến
Specified • Phase 1 — MVP • feature, NEED-01, P0-Critical, FURPS-F, ready-for-dev

#### Nhu cầu
#1 NEED-01 — Rút thời gian xử lý đăng ký từ 5 ngày xuống dưới 1 ngày.
#### Phạm vi và tiêu chí nghiệm thu
Sinh viên chọn lớp. Hệ thống kiểm tra tiên quyết, lịch và chỗ trống trước khi lưu. Không cho phép đăng ký trùng.
#### Kano và phụ thuộc
Basic • Cần lịch từ #4 và danh sách lớp mở.
#### Yêu cầu con
- [ ] #6 UC-DK-01

### #4 [FEAT-02] Xếp thời khóa biểu
In Analysis • Phase 1 — MVP • feature, NEED-01, P0-Critical, FURPS-F, needs-analysis, blocked

#### Nhu cầu
#1 NEED-01 — Rút thời gian xử lý đăng ký từ 5 ngày xuống dưới 1 ngày.
#### Phạm vi và tiêu chí nghiệm thu
Cán bộ lập lịch theo phòng và giảng viên. Không cho lưu hai lớp trùng phòng hoặc giảng viên trong cùng ca.
#### Kano và phụ thuộc
Basic • Chờ Phòng Đào tạo xác nhận danh sách phòng và ca học.
#### Yêu cầu con
- [ ] #7 UC-TKB-01

### #5 [FEAT-03] Tra cứu chương trình đào tạo
Backlog • Phase 2 — Enhanced • feature, NEED-02, P1-High, FURPS-F, needs-analysis

#### Nhu cầu
#2 NEED-02 — Sinh viên cần tự tra cứu đúng chương trình áp dụng cho khóa học.
#### Phạm vi và tiêu chí nghiệm thu
Sinh viên chọn ngành và khóa để xem môn, nhóm môn và tín chỉ. Chỉ hiển thị phiên bản đã công bố.
#### Kano và phụ thuộc
Performance • Cần danh mục ngành và khóa.
#### Yêu cầu con
- [ ] #8 UC-CT-01

### #6 [UC-DK-01] Đăng ký lớp học phần
Specified • Phase 1 — MVP • use-case, NEED-01, P0-Critical, FURPS-F, ready-for-dev

#### FEAT cha
#3 FEAT-01
#### User Story
Là sinh viên, tôi muốn đăng ký lớp còn chỗ để lập kế hoạch học kỳ.
#### Tiền điều kiện
Đã đăng nhập đúng vai trò. Đợt đăng ký đang mở.
#### Luồng chính
1. Chọn học kỳ và lớp.
2. Kiểm tra tiên quyết, lịch, đăng ký trùng và sĩ số.
3. Xác nhận và lưu đăng ký, cập nhật số chỗ.
#### Tiêu chí chấp nhận và ngoại lệ
- [ ] Khi lớp còn 1 chỗ và hai sinh viên đủ điều kiện xác nhận đồng thời, chỉ một người thành công, lớp còn 0 chỗ.
- [ ] Nếu thiếu tiên quyết, trùng lịch hoặc đã đăng ký, báo đúng lý do và giữ nguyên sĩ số.

### #7 [UC-TKB-01] Xếp lịch lớp học phần
In Analysis • Phase 1 — MVP • use-case, NEED-01, P0-Critical, FURPS-F, needs-analysis, blocked

#### FEAT cha
#4 FEAT-02
#### User Story
Là cán bộ đào tạo, tôi muốn phân phòng và ca để tránh xung đột lịch.
#### Tiền điều kiện
Đã đăng nhập đúng vai trò. Đã có lớp và giảng viên.
#### Luồng chính
1. Chọn lớp, phòng, ca và giảng viên.
2. Kiểm tra sức chứa và lịch phòng, lịch giảng viên.
3. Lưu và hiển thị lịch lớp.
#### Tiêu chí chấp nhận và ngoại lệ
- [ ] Nếu phòng đủ chỗ và lịch trống, lưu đúng một ca.
- [ ] Nếu trùng phòng, trùng giảng viên hoặc thiếu chỗ, báo lỗi và không lưu. Chờ xác nhận danh sách phòng và ca.

### #8 [UC-CT-01] Xem chương trình theo khóa
Backlog • Phase 2 — Enhanced • use-case, NEED-02, P1-High, FURPS-F, needs-analysis

#### FEAT cha
#5 FEAT-03
#### User Story
Là sinh viên, tôi muốn xem chương trình của khóa mình để chọn môn đúng lộ trình.
#### Tiền điều kiện
Đã đăng nhập đúng vai trò. Đã có ngành và khóa tuyển sinh.
#### Luồng chính
1. Chọn ngành và khóa.
2. Tìm phiên bản đã công bố.
3. Hiển thị học phần theo kỳ và tổng tín chỉ.
#### Tiêu chí chấp nhận và ngoại lệ
- [ ] Khi có bản công bố, tổng tín chỉ khớp danh mục từng kỳ.
- [ ] Nếu chưa công bố, hiển thị thông báo và không lộ bản nháp.