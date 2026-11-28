# VPBank DS Credit Card Performance Dashboard
## Dashboard Blueprint – Wireframe chi tiết 8 trang

**Phiên bản:** 1.1 – bổ sung khung phân tích MTD, MoM, Daily Trend và bình quân 3 ngày làm việc gần nhất  
**Mục đích:** Tài liệu đặc tả cấu trúc dashboard, bố cục visual, KPI, phân tích và tương tác phục vụ quản trị hiệu quả kinh doanh thẻ tín dụng kênh Direct Sales (DS).  
**Đối tượng sử dụng:** Ban lãnh đạo kinh doanh, quản lý Trung tâm, quản lý Phòng/Team và bộ phận Business Performance.

---

## 1. Executive design principles

### 1.1. Mục tiêu quản trị

Dashboard cần trả lời được 5 câu hỏi điều hành:

1. **Kết quả:** Kênh DS đang đạt bao nhiêu thẻ so với mục tiêu và kỳ so sánh?
2. **Động lực:** Trung tâm, phòng, team, DAO, campaign và product nào đang đóng góp vào kết quả?
3. **Năng suất:** Kết quả tăng/giảm đến từ quy mô DAO, tỷ lệ DAO active hay năng suất trên DAO active?
4. **Chất lượng:** Thẻ phát hành có được kích hoạt và phát sinh giao dịch hay không?
5. **Hành động:** Đơn vị/nhóm nào cần được ưu tiên hỗ trợ hoặc có thể nhân rộng cách làm?

### 1.2. Nguyên tắc thiết kế

- Thiết kế theo tỷ lệ **16:9**, ưu tiên canvas 1920 × 1080; cần kiểm tra lại ở độ phân giải laptop.
- Nền trắng hoặc xám rất nhạt; bố cục theo lưới 12 cột, căn chỉnh nhất quán và có khoảng trắng.
- Một visual chỉ nên trả lời một câu hỏi phân tích chính.
- Ưu tiên biểu đồ dễ so sánh: KPI card, line chart, horizontal bar, matrix/heatmap, scatter plot, funnel và waterfall.
- Màu sắc phải có ý nghĩa: màu thương hiệu cho dữ liệu chính; xanh lá cho kết quả tích cực; đỏ/cam cho cảnh báo; xám cho dữ liệu nền.
- Hạn chế 3D chart, gauge không cần thiết, pie chart nhiều lát và quá nhiều màu phân loại.
- Mọi chỉ số cần có định nghĩa, grain, nguồn dữ liệu, quy tắc thời gian và quy tắc xử lý dữ liệu thiếu.
- Không diễn giải tương quan thành quan hệ nhân quả nếu chưa có bằng chứng.

### 1.3. Design system đề xuất

| Thành phần | Quy chuẩn |
|---|---|
| Canvas | 16:9; 1920 × 1080 tham chiếu |
| Background | `#FFFFFF`; vùng phụ `#F5F7F8` |
| VPBank Green | `#00A651` |
| Deep Green | `#007A3B` |
| Navy | `#0E2841` |
| Teal | `#018581` |
| Warning | `#E08A1E` |
| Negative | `#C83E4D` |
| Text primary | `#1F2933` |
| Text secondary | `#687782` |
| Grid | 12 cột; khoảng cách và lề nhất quán |
| Typography | Segoe UI hoặc Aptos; tiêu đề 24–30 pt, KPI 26–34 pt, nội dung 10–14 pt tùy canvas |

**Lưu ý:** Mã màu là đề xuất thiết kế; cần đối chiếu brand guideline chính thức trước khi phát hành.

### 1.4. Khung trang dùng chung

- **Header:** Tên trang, kỳ báo cáo, thời điểm refresh gần nhất.
- **Global slicers – bộ lọc nghiệp vụ bắt buộc:** `BI_PROJECT`, `BI_CHANNEL`, `BI_SUB_UNIT`, `CAMPAIGN_GROUP`, `CAMPAIGN_CODE`, `PRODUCT_DETAIL`.
- **Global slicers – bộ lọc thời gian:** Reporting Year/Month, As-of Date/Cut-off Date và Period View (MTD, Full Month, Daily; có thể bổ sung QTD/YTD nếu nhu cầu quản trị yêu cầu).
- **Global slicers – bộ lọc tổ chức/đối tượng đề xuất:** Center/Region, `BI_POSITION`, `SALE_CONTRACT_TYPE` hoặc Contract Type, DAO/Employee ID (chỉ khi được phân quyền).
- **Advanced filter pane:** `PRODUCT_GROUP`, `PRODUCT_CODE`, `ISSUED_METHOD`, Customer Class, Gender, Age Band, Province/City, Credit Limit Band, Card Status/Activation Cohort.
- **Nguyên tắc:** 6 bộ lọc nghiệp vụ bắt buộc phải xuất hiện nhất quán trên các trang; các bộ lọc bổ sung được bố trí trong Advanced Filters để tránh làm chật vùng hiển thị. Chỉ hiển thị bộ lọc có mapping và dữ liệu được xác nhận.
- **Main canvas:** KPI row ở trên; phân tích xu hướng và đóng góp ở giữa; bảng chi tiết/insight ở cuối.
- **Navigation:** Thanh điều hướng 8 trang, đánh dấu trang hiện tại.
- **Footer:** Nguồn dữ liệu, thời điểm cập nhật, ghi chú định nghĩa KPI và trạng thái dữ liệu.

### 1.5. Quy tắc tương tác toàn dashboard

- Đồng bộ bộ lọc giữa các trang bằng **Sync slicers** khi phù hợp.
- Có nút **Reset filters** để trở về trạng thái mặc định.
- Hỗ trợ cross-filter/cross-highlight có kiểm soát.
- Drilldown theo cấu trúc tổ chức: Center → Room → Team → DAO.
- Drill-through từ các visual tổng hợp đến trang chi tiết tương ứng.
- Tooltip hiển thị giá trị hiện tại, kỳ so sánh, variance, growth và định nghĩa ngắn.
- Không để slicer hoặc cross-filter tạo ra tổng số không nhất quán giữa các trang.
- Thiết lập cascading filters theo quan hệ dữ liệu: `BI_PROJECT` → `BI_CHANNEL` → `BI_SUB_UNIT`; Campaign Group → Campaign Code; Product Group → Product Code → `PRODUCT_DETAIL`.
- Khi chọn một giá trị ở cấp cha, slicer cấp con chỉ hiển thị các giá trị hợp lệ tương ứng; tránh hiển thị giá trị không có quan hệ.
- Các slicer phải có trạng thái mặc định rõ ràng (All hoặc kỳ báo cáo mới nhất đã chốt); không tự động giữ bộ lọc ẩn gây sai lệch số liệu.
- Có nút/tuỳ chọn Clear Advanced Filters riêng nếu danh sách bộ lọc nâng cao dài.
- Phân biệt bộ lọc toàn cục (áp dụng xuyên trang) với bộ lọc riêng của visual/page; ghi rõ các ngoại lệ.


### 1.6. Global filter specification

#### A. Bộ lọc bắt buộc theo yêu cầu nghiệp vụ

| Global filter | Vai trò phân tích | Hành vi đề xuất |
|---|---|---|
| `BI_PROJECT` | Chọn dự án/luồng kinh doanh | Bộ lọc cấp cao; tác động đến các danh mục channel/sub-unit có liên quan |
| `BI_CHANNEL` | Chọn kênh/đơn vị bán | Lọc danh sách `BI_SUB_UNIT` và các kết quả bên dưới |
| `BI_SUB_UNIT` | Chọn đơn vị/team/sub-unit | Phân tích sâu hiệu quả theo đơn vị; cần xác nhận định nghĩa thực tế của trường |
| `CAMPAIGN_GROUP` | Chọn nhóm chiến dịch | Lọc danh sách Campaign Code thuộc nhóm |
| `CAMPAIGN_CODE` | Chọn chiến dịch cụ thể | Cho phép so sánh hiệu quả từng campaign |
| `PRODUCT_DETAIL` | Chọn sản phẩm chi tiết | Phân tích volume và mix theo sản phẩm cụ thể |

**Quy tắc dữ liệu:** Giữ nguyên tên trường nguồn đúng như Data Dictionary. Không tự suy diễn `BI_CHANNEL` là Room hoặc `BI_SUB_UNIT` là Team nếu chưa được Data Owner xác nhận. Nếu có mapping tổ chức chính thức, thể hiện tên thân thiện cho người dùng nhưng vẫn lưu lineage về tên trường nguồn.

#### B. Bộ lọc thời gian bắt buộc

| Filter | Mục đích | Quy tắc |
|---|---|---|
| Reporting Year / Month | Chọn kỳ báo cáo | Có thể chọn một tháng hoặc nhiều tháng nếu visual hỗ trợ |
| As-of Date / Cut-off Date | Chốt ngày dữ liệu | Dùng ngày dữ liệu hoàn chỉnh gần nhất, không mặc định ngày hệ thống |
| Period View | MTD / Full Month / Daily | Điều khiển logic measure và cách diễn giải |
| Date Range (tùy chọn) | Phân tích một khoảng ngày tùy chỉnh | Không được phá vỡ logic MTD/MoM chuẩn; cần hiển thị nhãn Custom Period |

#### C. Bộ lọc bổ sung nên cân nhắc

| Nhóm | Filter đề xuất | Lý do sử dụng | Ưu tiên |
|---|---|---|---|
| Tổ chức | Center / Region | So sánh vùng và trung tâm | Cao |
| Tổ chức | `BI_POSITION` / Sale Position | Phân tích theo cấp bậc/chức danh bán hàng | Cao |
| Nhân sự | DAO / Employee ID | Drill xuống cá nhân; cần RLS và kiểm soát quyền | Trung bình |
| Nhân sự | Tenure / `WORK_MONTH_GROUP` | Tách nhân sự mới và nhân sự có kinh nghiệm | Cao |
| Nhân sự | `SALE_CONTRACT_TYPE` | So sánh loại hợp đồng/lao động | Trung bình |
| Campaign | Campaign Status / Campaign Period | Loại trừ hoặc nhận diện campaign chưa/đã kết thúc | Trung bình, nếu có dữ liệu |
| Product | `PRODUCT_GROUP` | Phân tích nhóm sản phẩm | Cao |
| Product | `PRODUCT_CODE` | Đi sâu từ nhóm xuống mã sản phẩm | Cao |
| Issuance | `ISSUED_METHOD` | So sánh phương thức phát hành | Trung bình |
| Customer | `CUS_CLASS` / Customer Class | Phân tích cơ cấu phân khúc khách hàng | Trung bình |
| Customer | Gender, Age Band, Province/City | Phân tích nhân khẩu học; chỉ dùng khi hợp lệ và cần thiết | Thấp/Trung bình |
| Credit | Credit Limit Band | Phân tích phân bố hạn mức | Trung bình, Page 07 |
| Quality | Card Status / Activation Cohort | Phân tích kích hoạt và chất lượng thẻ | Cao, Page 08 |

#### D. Phân tầng giao diện filter

Để giữ dashboard gọn và dễ sử dụng, không nên đặt toàn bộ filter trên một hàng. Đề xuất chia thành:

1. **Primary filter bar (luôn hiển thị):** `BI_PROJECT`, `BI_CHANNEL`, `BI_SUB_UNIT`, `CAMPAIGN_GROUP`, `CAMPAIGN_CODE`, `PRODUCT_DETAIL`, Reporting Month.
2. **Time controls:** As-of Date/Cut-off Date và Period View; có thể đặt ở góc phải header.
3. **Advanced Filters (panel thu gọn):** Center/Region, Position, DAO, Tenure, Contract Type, Product Group/Code, Issued Method, Customer và Quality filters.
4. **Filter chips:** Hiển thị các lựa chọn đang áp dụng; hỗ trợ xóa từng filter và Reset All.
5. **Filter summary:** Hiển thị số lượng điều kiện lọc đang hoạt động và cảnh báo khi dữ liệu bị giới hạn mạnh.

#### E. Hành vi cascading và đồng bộ

- `BI_PROJECT` → `BI_CHANNEL` → `BI_SUB_UNIT`.
- `CAMPAIGN_GROUP` → `CAMPAIGN_CODE`.
- `PRODUCT_GROUP` → `PRODUCT_CODE` → `PRODUCT_DETAIL`.
- Center/Region → các đơn vị trực thuộc, nếu hierarchy đã được chuẩn hóa.
- Đồng bộ các global filters giữa 8 trang; cho phép page-level filters riêng khi cần nhưng phải thể hiện rõ.
- Khi một filter không có giá trị phù hợp, hiển thị trạng thái “Không có dữ liệu phù hợp” thay vì để visual trả về số liệu không rõ ngữ cảnh.
- Không tạo quan hệ many-to-many trực tiếp chỉ để làm slicer cascading; ưu tiên dimension/bridge table có grain và relationship rõ ràng.
- Kiểm tra trường hợp campaign hoặc product thay đổi mapping theo thời gian; cân nhắc effective date nếu lịch sử cần được giữ đúng.

#### F. Khuyến nghị triển khai Power BI

- Dùng dimension tables riêng cho Project, Channel, Sub Unit, Campaign, Product, Organization, Date và các thuộc tính nhân sự/khách hàng khi cần.
- Dùng Sync slicers cho global filters; tắt sync đối với filter chỉ có ý nghĩa ở một trang.
- Với các hierarchy dài, dùng slicer dạng dropdown có search; bật multi-select chỉ khi nghiệp vụ cần.
- Cân nhắc Field Parameters hoặc calculation groups cho lựa chọn góc nhìn MTD/Full Month/Daily, nhưng phải kiểm thử kỹ measure context.
- Không dùng `PRODUCT_DETAIL` hoặc DAO làm filter mặc định chọn sẵn nếu có nguy cơ làm dashboard mở ra ở trạng thái bị giới hạn dữ liệu.
- Kiểm thử RLS để bảo đảm người dùng chỉ thấy Project/Channel/Sub Unit/DAO nằm trong phạm vi được cấp quyền.


---

## 2. Information architecture – 8 trang dashboard

| # | Trang | Câu hỏi quản trị trọng tâm | Ưu tiên |
|---:|---|---|---|
| 01 | Executive Overview | Kết quả tổng thể đang ở đâu và cần hành động gì? | P0 |
| 02 | Center Performance | Trung tâm nào đóng góp/tạo gap lớn nhất? | P0 |
| 03 | Room & Team Performance | Phòng/Team nào đang dẫn dắt hoặc kéo giảm kết quả? | P0 |
| 04 | DAO Productivity Intelligence | Năng suất và mức độ active của lực lượng bán ra sao? | P0 |
| 05 | Campaign Intelligence | Campaign nào tạo volume và tăng trưởng? | P1 |
| 06 | Product Intelligence | Cơ cấu sản phẩm và thay đổi mix ảnh hưởng thế nào? | P1 |
| 07 | Credit Limit & Customer Analytics | Chất lượng hạn mức và cấu trúc khách hàng ra sao? | P2 |
| 08 | Card Quality & Activation Funnel | Thẻ phát hành chuyển đổi thành active/first spend thế nào? | P1 |

---

# 3. Wireframe chi tiết từng trang

## Page 01 – Executive Overview

**Mục tiêu:** Cung cấp bức tranh điều hành tổng thể, phát hiện gap và xác định động lực tăng trưởng.

### Bố cục đề xuất

| Vùng | Visual | Nội dung/measure | Kích thước tương đối |
|---|---|---|---|
| Header | Page title + reporting date | DS Credit Card Performance – Executive Overview | 1 hàng |
| Filter | Primary global slicers | BI_PROJECT, BI_CHANNEL, BI_SUB_UNIT, CAMPAIGN_GROUP, CAMPAIGN_CODE, PRODUCT_DETAIL; Reporting Month/As-of Date | 1–2 hàng hoặc filter bar có thể thu gọn |
| KPI row | 6 KPI cards | New Cards MTD; Unique CIF MTD; Active DAO; Active DAO Rate; CC per Active DAO; MTD Growth vs Prior MTD | 6 cột |
| KPI row phụ | 3 KPI cards | MoM Growth & Status; Average Cards – 3 Latest Business Days; Latest Business Day Cards | 3 cột hoặc dải KPI phụ |
| Mid-left | Daily Sales Trend – column + line | Daily Cards theo ngày; 3-business-day moving average; có thể bật cumulative MTD và prior-period comparison | 7/12 cột |
| Mid-right | Center Contribution – horizontal bar | Cards by Center; share of total; variance contribution | 5/12 cột |
| Bottom-left | Campaign Mix – stacked bar/treemap | Share by Campaign Group | 4/12 cột |
| Bottom-middle | Center Performance Matrix | Actual, LM, variance, growth, share, rank | 5/12 cột |
| Bottom-right | Management Insights | Key wins, negative movers, alerts, action cues | 3/12 cột |

### KPI cards

1. **New Cards:** Số thẻ phát hành trong kỳ theo định nghĩa thống nhất.
2. **Unique CIF:** Số khách hàng duy nhất có phát hành thẻ.
3. **Active DAO:** Số DAO có phát sinh phát hành trong kỳ.
4. **Active DAO Rate:** Active DAO / Eligible DAO.
5. **CC per Active DAO:** New Cards / Active DAO.
6. **MTD Growth:** Tăng trưởng New Cards so với kỳ MTD tương đương.

**KPI phụ bắt buộc cho điều hành nhịp bán:**
- **MoM Growth & Status:** Tăng trưởng tháng so với tháng liền trước; phân loại Tăng trưởng / Duy trì / Sụt giảm.
- **Average Cards – 3 Latest Business Days:** Bình quân doanh số/ngày của 3 ngày làm việc gần nhất, loại trừ thứ Bảy và Chủ nhật.
- **Latest Business Day Cards:** Doanh số của ngày làm việc gần nhất có dữ liệu hoàn chỉnh.

Có thể đặt Activation Rate và First Spend Rate ở hàng KPI chất lượng riêng hoặc tooltip.

### Management insights

- Highlight trung tâm có đóng góp tăng trưởng lớn nhất.
- Highlight trung tâm có gap tuyệt đối lớn nhất.
- Cảnh báo tỷ trọng Zero Sale DAO cao.
- Cảnh báo tăng trưởng volume đi cùng suy giảm Activation/First Spend.
- Nêu rõ insight là mô tả dữ liệu; action owner và deadline cần được bổ sung từ quy trình quản trị.
- Nếu 3-day average thấp hơn mức bình quân cần thiết để đạt target tháng, hiển thị cảnh báo run-rate; công thức run-rate/required daily pace cần được định nghĩa theo số ngày làm việc còn lại.

### Drill path

Executive → Center → Room → Team → DAO.

---

## Page 02 – Center Performance

**Mục tiêu:** So sánh hiệu quả giữa các Trung tâm, xác định đơn vị đóng góp và tạo ra gap.

### Đơn vị phân tích

- DSA_NORTH_1
- DSA_NORTH_2
- DSA_SOUTH_1
- DSA_SOUTH_2
- TLS_NORTH
- TLS_SOUTH

Tên đơn vị cần được map theo danh mục tổ chức chính thức; không hard-code nếu danh mục có thể thay đổi.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top | KPI cards | Total Cards, Center đạt target, Best Growth Center, Largest Negative Gap |
| Left | Center Ranking – horizontal bar | Actual Cards theo Center, sắp xếp giảm dần |
| Right | Variance Diverging Bar | Chênh lệch Current MTD so với Prior MTD; hiển thị cả variance tuyệt đối và tỷ lệ giảm/tăng |
| Middle | Daily Trend – small multiples/line | Xu hướng doanh số từng Center theo ngày; kèm đường bình quân trượt 3 ngày làm việc |
| Bottom-left | Center Performance Matrix | Actual, LM, variance, growth, contribution, rank |
| Bottom-right | Contribution to Growth | Đóng góp tuyệt đối của từng Center vào tăng/giảm toàn kênh |

### Bảng dữ liệu tối thiểu

| Center | Actual MTD | Prior MTD | Variance | Growth % | Status | Decline Rate % | Share % | Rank |
|---|---:|---:|---:|---:|---:|---:|
| Center A | — | — | — | — | — | — |
| Center B | — | — | — | — | — | — |

### Câu hỏi phân tích

- Trung tâm nào đóng góp lớn nhất vào tổng volume?
- Trung tâm nào tạo ra phần lớn tăng trưởng hoặc suy giảm?
- Tăng trưởng có tập trung vào một vài trung tâm hay lan tỏa?
- Trung tâm tăng trưởng do volume, DAO active hay productivity?

---

## Page 03 – Room & Team Performance

**Mục tiêu:** Đi sâu từ Center xuống Phòng/Team để nhận diện điểm sáng, điểm nghẽn và khả năng nhân rộng.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top | KPI cards | Total Rooms, Total Teams, Top Room, Bottom Room, Rooms with Growth |
| Left | Room Ranking | Actual Cards theo BI_CHANNEL/Room |
| Center | Team Heatmap | BI_SUB_UNIT theo Actual, Growth, Productivity, Active DAO Rate |
| Right | Growth × Productivity Scatter | Mỗi điểm là Room/Team; bubble size = Actual Cards |
| Bottom-left | Top/Bottom Movers | Các Room/Team tăng/giảm mạnh nhất theo variance |
| Bottom-right | Room × Campaign Matrix | Campaign mix theo Room, tìm mô hình hiệu quả |

### Scatter plot – cách đọc

- **High Growth / High Productivity:** Nhóm có thể nhân rộng thực hành tốt.
- **High Growth / Low Productivity:** Cần kiểm tra liệu tăng trưởng đến từ quy mô lực lượng hoặc campaign đặc thù.
- **Low Growth / High Productivity:** Có thể thiếu nguồn lực/lead/cơ hội bán.
- **Low Growth / Low Productivity:** Nhóm cần ưu tiên phân tích nguyên nhân và action plan.

### Drilldown

Center → Room (`BI_CHANNEL`) → Team (`BI_SUB_UNIT`) → DAO.

Cần xác nhận mapping thực tế giữa BI_CHANNEL, BI_SUB_UNIT và danh mục tổ chức tại thời điểm phát sinh giao dịch.

---

## Page 04 – DAO Productivity Intelligence

**Mục tiêu:** Phân tích năng suất lực lượng bán, mức độ active và quy mô DAO không phát sinh.

### KPI row

- Total/Eligible DAO.
- Active DAO.
- Zero Sale DAO.
- Active DAO Rate.
- Average Cards per Active DAO.
- Average Cards per Eligible DAO.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top-left | Productivity Distribution – histogram/column | Phân bố DAO theo số thẻ phát hành |
| Top-right | Top/Bottom DAO | DAO có volume cao/thấp nhất, kèm Team/Room |
| Middle-left | Zero Sale by Team | Số lượng và tỷ lệ DAO Zero Sale theo Team |
| Middle-right | Productivity Decomposition – waterfall | Phân rã thay đổi volume thành quy mô DAO, Active Rate, Productivity |
| Bottom | DAO Detail Table | DAO, Team, eligible days, cards, productivity, status, rank |

### Productivity bands đề xuất

| Band | Số thẻ/DAO/kỳ |
|---|---:|
| Super Star | ≥ 20 |
| Good | 10–19 |
| Average | 5–9 |
| Low | 1–4 |
| Zero Sale | 0 |

Các ngưỡng trên là phân nhóm khởi tạo để thảo luận, không phải chuẩn đánh giá hiệu suất chính thức. Cần hiệu chỉnh theo target, số ngày làm việc, tenure và đặc thù từng nhóm.

### Decomposition logic


define:

`New Cards = Eligible DAO × Active DAO Rate × Cards per Active DAO`

Từ đó phân tích thay đổi volume theo ba cấu phần:

1. Thay đổi quy mô Eligible DAO.
2. Thay đổi Active DAO Rate.
3. Thay đổi Cards per Active DAO.

### Nguyên tắc công bằng khi đánh giá DAO

- Eligible DAO phải lấy từ roster/HR hoặc nguồn quản lý lực lượng, không suy ra từ bảng giao dịch.
- Kiểm soát DAO mới, DAO nghỉ việc, nghỉ dài ngày, điều chuyển và số ngày làm việc thực tế.
- Không so sánh DAO mới gia nhập với DAO có tenure dài mà không có điều chỉnh.
- Định nghĩa rõ DAO active theo kỳ và theo loại hoạt động.

---

## Page 05 – Campaign Intelligence

**Mục tiêu:** Đánh giá campaign theo volume, tăng trưởng, contribution, mix và mức độ phụ thuộc.

### Phân cấp phân tích

`Campaign Group → Campaign Code → Center → Room → Team`

Nhóm campaign tham khảo:

- SHOPEE
- ALTERNATIVE STRATEGY
- OPEN MARKET
- SALARY GOV
- ADDITIONAL CARD 247
- CASA

Danh sách cần được chuẩn hóa từ mapping chính thức; không coi các tên ví dụ là danh mục đầy đủ.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top | KPI cards | Campaigns Active, Top Campaign Share, Top 3 Share, Campaigns with Growth |
| Left | Campaign Contribution – bar/Pareto | Cards và cumulative share theo Campaign Group/Code |
| Right | Campaign Mix – 100% stacked bar | Cơ cấu campaign theo Center hoặc thời gian |
| Middle | Campaign Daily Trend | Xu hướng volume theo campaign được chọn |
| Bottom-left | Center × Campaign Matrix | Volume, share và growth theo Center/Campaign |
| Bottom-right | Concentration Analysis | Top 1 share, Top 3 share và HHI |

### Chỉ số tập trung

- **Top 1 Share:** Tỷ trọng campaign lớn nhất trong tổng volume.
- **Top 3 Share:** Tỷ trọng cộng dồn của ba campaign lớn nhất.
- **HHI:** Tổng bình phương thị phần campaign, với share biểu diễn dạng số thập phân từ 0 đến 1.

`HHI = Σ (Campaign Share_i ^ 2)`

Chỉ so sánh HHI khi phạm vi, kỳ và cách phân nhóm campaign tương đương. HHI không tự nó kết luận rủi ro kinh doanh; cần xem thêm tính ổn định, tính mùa vụ và khả năng thay thế campaign.

### Câu hỏi quản trị

- Tăng trưởng đến từ campaign nào?
- Campaign nào có volume lớn nhưng đang giảm tốc?
- Campaign nào chỉ hiệu quả ở một số Center/Room?
- Kênh có đang phụ thuộc quá lớn vào một vài campaign?

---

## Page 06 – Product Intelligence

**Mục tiêu:** Theo dõi hiệu quả danh mục sản phẩm và tác động của thay đổi product mix.

### Phân cấp sản phẩm

`PRODUCT_GROUP → PRODUCT_CODE → PRODUCT_DETAIL → CONTRACT_TYPE`

Ví dụ product có thể gồm StepUp, Lady, S Rewards, JCB Z, Number 1, MWG, Mobifone, Yojo. Cần đối chiếu với product master và mapping hiện hành.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top | KPI cards | Total Cards, Product Groups, Top Product, Largest Mix Shift |
| Left | Product Contribution | Cards, share, variance theo Product Group/Code |
| Right | Product Mix Trend – 100% stacked area/bar | Thay đổi cơ cấu sản phẩm theo tháng |
| Middle-left | Mix Shift Analysis | Chênh lệch tỷ trọng sản phẩm theo percentage points |
| Middle-right | Growth × Share Scatter | Nhận diện sản phẩm có share lớn/tăng trưởng cao hoặc thấp |
| Bottom | Center × Product Matrix | Cơ cấu và hiệu quả sản phẩm theo Center |

### Phân biệt growth và mix shift

- **Growth %:** Tốc độ tăng/giảm volume của một sản phẩm.
- **Mix Share %:** Tỷ trọng sản phẩm trong tổng volume.
- **Mix Shift (pp):** Share kỳ này trừ share kỳ trước, tính bằng điểm phần trăm.

Không diễn giải mix shift là tăng trưởng volume. Một sản phẩm có thể tăng volume nhưng giảm share nếu tổng danh mục tăng nhanh hơn.

---

## Page 07 – Credit Limit & Customer Analytics

**Mục tiêu:** Hiểu cấu trúc khách hàng và phân phối hạn mức được cấp; hỗ trợ đánh giá chất lượng đầu vào.

### KPI row

- Average Credit Limit.
- Median Credit Limit.
- Total Credit Limit.
- Number/Share of Cards with Limit > 100M.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top | KPI cards | Average, Median, Total Limit, High-limit Share |
| Left | Credit Limit Distribution – histogram | Phân phối hạn mức |
| Right | Limit Band Mix | Tỷ trọng thẻ theo dải hạn mức |
| Middle-left | Customer Segment Mix | CUS_CLASS và các phân khúc được phê duyệt |
| Middle-right | Customer Demographics | GENDER, AGE, PROVINCE_CITY nếu được phép sử dụng |
| Bottom | Segment × Limit Matrix | Hạn mức theo nhóm khách hàng/địa bàn |

### Dải hạn mức tham khảo

- Dưới 10 triệu.
- 10–30 triệu.
- 30–50 triệu.
- 50–100 triệu.
- Trên 100 triệu.

Các band cần xác nhận theo chính sách sản phẩm, phân phối thực tế và quy định dữ liệu. Có thể dùng median và percentile để tránh average bị ảnh hưởng bởi outlier.

### Nguyên tắc diễn giải

- Credit Limit không đồng nghĩa với dư nợ, doanh số chi tiêu, doanh thu hay lợi nhuận.
- Không suy luận chất lượng tín dụng chỉ từ hạn mức được cấp.
- Tuân thủ phân quyền và chính sách dữ liệu đối với thông tin khách hàng/nhân khẩu học.
- Hạn chế hiển thị dữ liệu ở cấp cá nhân nếu không có mục đích nghiệp vụ và quyền truy cập phù hợp.

---

## Page 08 – Card Quality & Activation Funnel

**Mục tiêu:** Theo dõi chuyển đổi sau phát hành, không chỉ tối ưu số lượng thẻ.

### Funnel đề xuất

`New Card Issued → Activated → First Spend → Active Card`

Cần thống nhất định nghĩa nghiệp vụ cho từng trạng thái, thời điểm bắt đầu đo và cửa sổ quan sát.

### Bố cục visual

| Vùng | Visual | Nội dung |
|---|---|---|
| Top | KPI cards | Activation Rate, First Spend Rate, Active Card Rate, D7/D30/D60 Conversion |
| Left | Conversion Funnel | Số lượng và conversion giữa các bước |
| Right | Quality Trend | Xu hướng Activation/First Spend theo cohort |
| Middle | Center Comparison | So sánh chất lượng theo Center |
| Bottom-left | Cohort Heatmap | D7/D30/D60 conversion theo tháng phát hành |
| Bottom-right | Quality Matrix | Chất lượng theo Center/Campaign/Product |

### Cohort logic

- Nhóm thẻ theo tháng phát hành (issue cohort).
- Theo dõi activation/first spend trong các cửa sổ D7, D30, D60 kể từ ngày phát hành.
- Chỉ đưa vào mẫu số các cohort đã đủ thời gian quan sát tương ứng.
- Cohort chưa đủ tuổi quan sát phải hiển thị N/A/Immature, không được mặc định là 0%.
- Xác định rõ mẫu số: thẻ phát hành, thẻ hợp lệ hay khách hàng; không trộn các grain.

### Cảnh báo quản trị

- Volume tăng nhưng Activation Rate giảm.
- First Spend Rate thấp ở một số campaign hoặc Center.
- Chênh lệch lớn giữa các cohort hoặc nhóm sản phẩm.
- Tỷ lệ chuyển đổi giảm liên tục qua nhiều kỳ.

---

# 4. Data model & data architecture

## 4.1. Mô hình dữ liệu khuyến nghị

Ưu tiên mô hình star schema để giảm độ phức tạp của measure và đảm bảo hiệu năng.

### Fact tables

- `Fact_CC_Issuance`: sự kiện phát hành thẻ; grain cần chốt là một dòng trên một thẻ hoặc một hợp đồng-thẻ.
- `Fact_Card_Status`: lịch sử trạng thái thẻ theo thời gian, phục vụ activation/first spend/active cohort.

### Dimension tables

- `Dim_Date`: ngày, tháng, quý, năm, ngày làm việc, kỳ MTD tương đương.
- `Dim_Organization`: Center, Room, Team và lịch sử hiệu lực tổ chức.
- `Dim_DAO_Roster`: DAO, trạng thái nhân sự, ngày vào/nghỉ, ngày đủ điều kiện, đơn vị quản lý.
- `Dim_Campaign`: Campaign Group, Campaign Code và mapping chuẩn hóa.
- `Dim_Product`: Product Group, Product Code, Product Detail, Contract Type.
- `Dim_Customer`: CIF và thuộc tính khách hàng được phép sử dụng.
- `Dim_Card`: Card/Contract identifiers và thuộc tính thẻ.

## 4.2. Grain và khóa dữ liệu

| Nội dung | Grain/khóa đề xuất | Lưu ý |
|---|---|---|
| Card issuance | Một thẻ hoặc một bản ghi phát hành duy nhất | Chọn `ACNT_CONTRACT_ID` hoặc `CARD_NUMBER` sau khi xác minh nghiệp vụ |
| Customer | CIF | Dùng DISTINCTCOUNT(CIF) |
| DAO | DAO ID | Cần roster độc lập với giao dịch |
| Campaign | Campaign Code | Chuẩn hóa code và group |
| Product | Product Code/Detail | Quản lý mapping hiệu lực |
| Organization | Org key + effective date | Xử lý điều chuyển và lịch sử tổ chức |

### Các kiểm tra dữ liệu bắt buộc

- Một hợp đồng có thể có nhiều thẻ hay không?
- Có thẻ phụ/additional card không; có tính vào New Cards không?
- Card Number hoặc Contract ID có thể thay đổi/được tái sử dụng không?
- DAO có thể chuyển Center/Room/Team trong kỳ không?
- Campaign code null, sai mapping hoặc đổi tên được xử lý thế nào?
- Status có lịch sử hay chỉ lưu trạng thái hiện tại?
- Credit limit null, zero hoặc outlier có ý nghĩa gì?
- Có duplicate do join dimension hoặc do nhiều snapshot không?

## 4.3. Lịch sử tổ chức

Nên áp dụng effective dating (ví dụ SCD Type 2) cho các thay đổi Center/Room/Team nếu báo cáo lịch sử cần phản ánh đơn vị tại thời điểm phát sinh. Không gán toàn bộ lịch sử DAO vào đơn vị hiện tại nếu điều này làm sai lệch kết quả quá khứ.

---

# 5. KPI dictionary & business logic

| KPI | Công thức/logic | Lưu ý |
|---|---|---|
| New Cards | DISTINCTCOUNT(Card ID) trong kỳ | Chọn đúng Card ID theo grain đã thống nhất |
| Unique CIF | DISTINCTCOUNT(CIF) | Khách hàng duy nhất có phát hành |
| Eligible DAO | DAO đủ điều kiện theo roster trong kỳ | Không lấy từ fact issuance |
| Active DAO | DAO có ít nhất một card issuance trong kỳ | Chốt điều kiện active |
| Active DAO Rate | Active DAO / Eligible DAO | Tránh chia cho 0 |
| Zero Sale DAO | Eligible DAO − Active DAO | Kiểm tra roster và điều kiện eligible |
| CC per Active DAO | New Cards / Active DAO | Năng suất trên DAO active |
| CC per Eligible DAO | New Cards / Eligible DAO | Năng suất trên tổng lực lượng đủ điều kiện |
| Variance | Current MTD − Prior MTD | So sánh cùng số ngày/kỳ tương đương |
| Growth % | Variance / Prior MTD | Nếu prior = 0, hiển thị N/A hoặc blank |
| Share % | Segment Cards / Total Cards | Tổng mẫu số phải theo filter context phù hợp |
| MTD Cards | Số thẻ từ đầu tháng đến As-of Date | Chỉ tính đến ngày dữ liệu đã chốt; không tự động lấy ngày hệ thống |
| Prior MTD Cards | Số thẻ từ đầu tháng trước đến ngày tương đương | So sánh cùng số ngày lịch hoặc cùng số ngày làm việc theo quy tắc được chọn |
| MTD Variance | Current MTD Cards − Prior MTD Cards | Dương là tăng; âm là giảm |
| MTD Growth % | MTD Variance / Prior MTD Cards | Prior MTD = 0 thì hiển thị N/A/blank, không hiển thị vô cực |
| Full-month MoM Growth % | (Tháng hoàn tất hiện tại − tháng hoàn tất liền trước) / tháng liền trước | Chỉ dùng khi cả hai tháng đã hoàn tất; tháng đang chạy phải dùng MTD comparable |
| 3 Latest Business Days Average | Tổng Cards của 3 ngày làm việc gần nhất / 3 | Loại trừ thứ Bảy, Chủ nhật; chỉ lấy ngày có dữ liệu hoàn chỉnh |
| Daily Cards | DISTINCTCOUNT(Card ID) theo từng ngày phát hành | Một ngày trên trục thời gian; phải thống nhất ngày phát hành |
| 3-Business-Day Moving Average | Bình quân Daily Cards của 3 ngày làm việc gần nhất tính đến từng ngày | Không lấy 3 ngày lịch; bỏ qua cuối tuần |
| MoM Status | Phân loại theo MoM Growth % | Ngưỡng Tăng trưởng/Duy trì/Sụt giảm phải là tham số cấu hình được phê duyệt |
| Decline Rate % | ABS(MTD Variance hoặc MoM Variance) / kỳ so sánh khi variance âm | Chỉ hiển thị khi sụt giảm; nên hiển thị kèm mức giảm tuyệt đối |
| Activation Rate | Activated Cards / Eligible Issued Cards | Định nghĩa activated và observation window |
| First Spend Rate | Cards with First Spend / Eligible Issued Cards | Cohort đủ thời gian quan sát |
| Average Limit | Average Credit Limit theo grain đã chốt | Kiểm tra duplicate card/customer |
| Median Limit | Median Credit Limit | Bền vững hơn với outlier |

### 5.1. MTD comparison

- **MTD (Month-to-Date)** là doanh số tích lũy từ ngày đầu tháng đến ngày chốt dữ liệu (As-of Date).
- Current MTD phải so sánh với cùng số ngày đã trôi qua hoặc cùng số ngày làm việc của kỳ trước. Cần chọn một quy tắc thống nhất và ghi rõ trên dashboard.
- Không so sánh MTD chưa hoàn tất với toàn bộ tháng trước.
- Nếu ngày báo cáo rơi vào ngày nghỉ/lễ, cần quy định rõ cut-off và business calendar.
- Header/dashboard phải hiển thị rõ: `MTD: 01/MM/YYYY – DD/MM/YYYY | Data cut-off: DD/MM/YYYY`.
- Nếu dữ liệu cập nhật trễ, As-of Date phải là ngày dữ liệu hoàn chỉnh gần nhất, không mặc định là ngày hiện tại.

### 5.2. Month-to-Month (MoM) growth & performance status

Dashboard cần phân biệt hai phép so sánh để tránh hiểu sai:

1. **MTD vs Prior MTD:** So sánh doanh số từ đầu tháng đến cùng cut-off của tháng hiện tại với cùng khoảng thời gian tương ứng của tháng liền trước. Đây là phép so sánh chính khi tháng hiện tại chưa kết thúc.
2. **Full Month MoM:** So sánh tổng doanh số của tháng đã hoàn tất với tháng liền trước đã hoàn tất. Chỉ sử dụng khi cả hai tháng đều đóng kỳ.
3. **YoY (tùy chọn):** So sánh cùng tháng hoặc cùng khoảng MTD với cùng kỳ năm trước. Không gọi YoY là MoM.

#### Công thức

- `MTD Variance = Current MTD Cards − Prior MTD Cards`
- `MTD Growth % = MTD Variance / Prior MTD Cards`
- `Full Month MoM Variance = Current Closed Month Cards − Previous Closed Month Cards`
- `Full Month MoM Growth % = Full Month MoM Variance / Previous Closed Month Cards`
- `Decline Rate % = ABS(Variance) / Comparison Period Cards` khi Variance < 0.

Nếu kỳ so sánh bằng 0, hiển thị `N/A` hoặc `New`; không gán tăng trưởng 100% hoặc một giá trị tùy ý.

#### Phân loại trạng thái: Tăng trưởng – Duy trì – Sụt giảm

Không nên dùng một ngưỡng cố định cho mọi đơn vị. Thiết kế ngưỡng cấu hình được theo cấp độ dashboard, ví dụ toàn kênh/Center/Room/Team:

| Trạng thái | Điều kiện đề xuất | Cách hiển thị |
|---|---|---|
| Tăng trưởng | Growth % > +T | Xanh lá |
| Duy trì | -T ≤ Growth % ≤ +T | Xám/xanh trung tính |
| Sụt giảm | Growth % < -T | Đỏ/cam |
| Chưa đủ dữ liệu | Kỳ so sánh = 0 hoặc dữ liệu chưa hoàn chỉnh | N/A |

`T` là ngưỡng dung sai (materiality threshold) do Business Owner phê duyệt, có thể cấu hình theo cấp quản lý. Ví dụ ±3% chỉ là giá trị minh họa, không phải ngưỡng mặc định chính thức.

Dashboard cần hiển thị đồng thời:
- Doanh số kỳ hiện tại.
- Doanh số kỳ so sánh.
- Variance tuyệt đối (số thẻ tăng/giảm).
- Growth %.
- Trạng thái Tăng trưởng/Duy trì/Sụt giảm.
- Với trạng thái Sụt giảm: hiển thị **tỷ lệ giảm (%)** và **số thẻ giảm tuyệt đối**.

#### Quy tắc diễn giải

- Tăng trưởng dương nhưng volume nhỏ cần được xem cùng quy mô nền.
- Tăng trưởng âm không nhất thiết là hiệu quả kém nếu có thay đổi về ngày làm việc, quy mô DAO hoặc campaign; cần phân tích driver.
- Không cộng các tỷ lệ growth của các đơn vị để ra growth toàn kênh. Growth tổng phải tính từ tổng doanh số hai kỳ.
- Trạng thái duy trì phản ánh biến động nằm trong vùng dung sai, không đồng nghĩa hiệu quả tốt hay đạt target.

### 5.3. Daily sales trend & 3 latest business days average

#### Mục tiêu phân tích

Dashboard phải cho phép người quản lý theo dõi nhịp bán hàng theo ngày, nhận diện xu hướng tăng/giảm gần đây và phát hiện sớm dấu hiệu hụt tốc độ trước khi kết thúc tháng.

#### Visual bắt buộc

1. **Daily Sales Trend – column chart:** Doanh số thẻ phát hành từng ngày theo ngày phát hành.
2. **3-Business-Day Moving Average – line:** Đường bình quân trượt của 3 ngày làm việc gần nhất, đặt trên cùng biểu đồ Daily Sales Trend.
3. **Cumulative MTD – line (toggle hoặc visual phụ):** Doanh số tích lũy từ đầu tháng đến từng ngày, so sánh với đường cumulative của kỳ MTD trước tương ứng.
4. **Daily comparison tooltip:** Daily Cards, mức thay đổi so với ngày làm việc tương ứng trước đó (nếu có), 3-day average và MTD cumulative.

#### Quy tắc tính bình quân 3 ngày gần nhất

- Lấy **3 ngày làm việc gần nhất có dữ liệu hoàn chỉnh**, tính lùi từ As-of Date.
- Loại trừ thứ Bảy và Chủ nhật theo `Dim_Date[IsWorkingDay]` hoặc `Dim_Date[DayOfWeek]`.
- Không lấy 3 ngày lịch liên tiếp. Ví dụ nếu As-of Date là thứ Hai thì ba ngày làm việc gần nhất thông thường là thứ Sáu, thứ Hai và thứ Năm tuần trước (nếu thứ Sáu và thứ Hai đã có dữ liệu hoàn chỉnh).
- Nếu doanh nghiệp có lịch nghỉ lễ, khuyến nghị loại trừ thêm ngày nghỉ lễ bằng business calendar; yêu cầu tối thiểu hiện tại là loại thứ Bảy và Chủ nhật.
- Chỉ tính trên ngày có dữ liệu hoàn chỉnh. Nếu thiếu một trong ba ngày, hiển thị số ngày thực tế được tính (`2/3 days`) hoặc N/A theo quy định; không âm thầm chia cho 3.
- Bình quân 3 ngày gần nhất = Tổng Cards của 3 ngày làm việc được chọn / 3.
- Với moving average trên biểu đồ, tại mỗi ngày D, lấy ba ngày làm việc gần nhất tính đến D, không phải ba ngày lịch gần nhất.

#### Cách đọc xu hướng

- Daily Cards tăng và 3-day average tăng: nhịp bán có dấu hiệu cải thiện.
- Daily Cards biến động nhưng 3-day average ổn định: chưa đủ bằng chứng về đổi chiều xu hướng.
- Daily Cards và 3-day average cùng giảm: tín hiệu hụt tốc độ cần kiểm tra.
- Daily Cards cao bất thường: kiểm tra campaign burst, batch posting, backdated issuance hoặc dữ liệu dồn ngày trước khi kết luận.

#### Phân tích theo cấp tổ chức

Daily Trend cần hỗ trợ drill/filter theo:
- Toàn kênh DS.
- Center.
- Room (`BI_CHANNEL` nếu mapping được xác nhận).
- Team (`BI_SUB_UNIT` nếu mapping được xác nhận).
- DAO (chỉ khi cần phân tích chi tiết và tuân thủ quyền truy cập).

### 5.4. Rate vs percentage-point movement

- Growth của một tỷ lệ có thể tính theo relative change.
- Thay đổi tỷ lệ nên được thể hiện thêm bằng percentage points (pp).
- Ví dụ: Activation Rate tăng từ 40% lên 45% là +5 pp, tương đương +12,5% relative growth.

### 5.5. DAX starter patterns

Các công thức dưới đây là mẫu khởi tạo; cần thay tên bảng/cột bằng data model thực tế.

```DAX
New Cards =
DISTINCTCOUNT ( Fact_CC_Issuance[Card_ID] )

Unique CIF =
DISTINCTCOUNT ( Fact_CC_Issuance[CIF] )

Active DAO =
CALCULATE (
    DISTINCTCOUNT ( Fact_CC_Issuance[DAO_ID] ),
    Fact_CC_Issuance[Card_ID] <> BLANK()
)

CC per Active DAO =
DIVIDE ( [New Cards], [Active DAO] )

Variance Cards =
[New Cards] - [Prior MTD Cards]

Growth Cards % =
DIVIDE ( [Variance Cards], [Prior MTD Cards] )
```

**Quan trọng:** Measure Active DAO ở trên chỉ là pattern minh họa. Trong mô hình production, cần bảo đảm danh sách DAO eligible/active được xác định đúng theo roster, ngày hiệu lực và filter context. Prior MTD measure cũng cần được thiết kế theo business calendar, không mặc định dùng full previous month.

#### Pseudocode/DAX pattern cho 3 ngày làm việc gần nhất

Cần có `Dim_Date[IsWorkingDay]` và ngày dữ liệu hoàn chỉnh được xác định từ pipeline/source control. Dưới đây là pattern định hướng; cần kiểm thử trong model thực tế và bảo đảm visual đang ở đúng filter context:

```DAX
Daily Cards =
[New Cards]

Latest Complete Data Date =
MAX ( Fact_CC_Issuance[Issue_Date] )

Average Cards - 3 Latest Business Days =
VAR CutoffDate = [Latest Complete Data Date]
VAR Last3BusinessDates =
    TOPN (
        3,
        FILTER (
            ALL ( Dim_Date ),
            Dim_Date[Date] <= CutoffDate
                && Dim_Date[IsWorkingDay] = TRUE ()
        ),
        Dim_Date[Date], DESC
    )
VAR AvailableDays = COUNTROWS ( Last3BusinessDates )
VAR CardsInLast3Days =
    CALCULATE (
        [New Cards],
        REMOVEFILTERS ( Dim_Date ),
        Last3BusinessDates
    )
RETURN
    IF (
        AvailableDays = 3,
        DIVIDE ( CardsInLast3Days, 3 ),
        BLANK ()
    )
```

**Lưu ý triển khai:** `Latest Complete Data Date` không nên chỉ là `MAX(Issue_Date)` nếu ngày đó có thể mới nhận dữ liệu một phần. Nên lấy ngày chốt hoàn chỉnh từ bảng kiểm soát refresh hoặc tham số As-of Date được phê duyệt. Với measure moving average theo từng điểm ngày trên line chart, phải giữ ngày hiện tại của điểm dữ liệu làm cutoff thay vì dùng một cutoff toàn trang.

---

# 6. Management intelligence – từ dashboard đến quyết định

Dashboard không nên dừng ở mô tả số liệu. Mỗi trang nên giúp người quản lý xác định nguyên nhân cần kiểm chứng và hành động tiếp theo.

| Analytical lens | Câu hỏi | Visual/technique |
|---|---|---|
| Contribution Analysis | Đơn vị nào đóng góp vào tăng/giảm? | Contribution bar, waterfall |
| Mix Shift Analysis | Cơ cấu campaign/product thay đổi thế nào? | 100% stacked chart, pp bridge |
| Top/Bottom Movers | Đơn vị nào biến động mạnh nhất? | Ranked bar, variance table |
| Productivity Decomposition | Volume đổi do headcount, active rate hay productivity? | Driver waterfall/decomposition |
| Campaign Concentration | Kết quả có phụ thuộc vào ít campaign? | Pareto, Top 1/Top 3, HHI |
| Cohort Analysis | Chất lượng chuyển đổi sau phát hành thay đổi thế nào? | D7/D30/D60 cohort heatmap |
| Early Warning | Đâu là dấu hiệu suy giảm cần can thiệp? | Threshold alerts, trend rules |

### Quy tắc tạo insight

Một insight tốt nên có cấu trúc:

1. **Observation:** Điều gì đã xảy ra?
2. **Magnitude:** Mức độ lớn/nhỏ ra sao?
3. **Driver:** Nhóm nào hoặc cấu phần nào đóng góp?
4. **Implication:** Ý nghĩa quản trị là gì?
5. **Action to validate:** Cần kiểm tra hoặc hành động gì tiếp theo?

Không tự động gán nguyên nhân cho một biến chỉ vì biến đó đồng biến với kết quả.

---

# 7. Navigation & drill-through design

## 7.1. Navigation chính

1. Executive Overview
2. Center Performance
3. Room & Team Performance
4. DAO Productivity
5. Campaign Intelligence
6. Product Intelligence
7. Credit Limit & Customer
8. Card Quality & Activation

## 7.2. Hidden drill-through pages đề xuất

### Center Detail

- KPI và trend của Center được chọn.
- Ranking Room/Team.
- Campaign/Product mix.
- DAO productivity và quality metrics.

### Team Detail

- Kết quả Team theo ngày.
- DAO roster và productivity distribution.
- Top/Bottom DAO.
- Campaign/Product mix và quality funnel.

### DAO Detail

- DAO profile ở mức dữ liệu nghiệp vụ được phép.
- Eligible days, cards, productivity, trend.
- Campaign/product contribution.
- Trạng thái active/zero sale theo kỳ.

---

# 8. Governance, refresh & access control

- Xác định data owner cho từng nguồn và KPI owner cho từng định nghĩa.
- Ghi nhận thời điểm refresh gần nhất, thời điểm dữ liệu chốt và độ trễ nguồn.
- Thiết lập kiểm tra reconciliation giữa dashboard và báo cáo nguồn.
- Quản lý quyền truy cập theo vai trò; cân nhắc Row-Level Security theo Center/đơn vị.
- Không hiển thị thông tin định danh khách hàng hoặc DAO vượt quá nhu cầu nghiệp vụ.
- Theo dõi thay đổi KPI definition, mapping campaign/product và cơ cấu tổ chức bằng version control.
- Thiết lập cảnh báo khi refresh thất bại, dữ liệu thiếu hoặc số liệu lệch ngưỡng.

---

# 9. Acceptance criteria – tiêu chí nghiệm thu

## 9.1. Data integrity

- [ ] Tổng New Cards đối soát được với nguồn dữ liệu được phê duyệt.
- [ ] Không double count do join hoặc nhiều bản ghi trạng thái.
- [ ] Unique CIF và Card count dùng đúng grain.
- [ ] DAO roster có hiệu lực theo thời gian và xác định đúng eligible population.
- [ ] Mapping Center/Room/Team/Campaign/Product được kiểm tra.
- [ ] Mapping và tính duy nhất của BI_PROJECT, BI_CHANNEL, BI_SUB_UNIT, CAMPAIGN_GROUP, CAMPAIGN_CODE, PRODUCT_DETAIL được xác nhận.
- [ ] Hierarchy cascading filters và effective-dated mappings được kiểm thử nếu có thay đổi lịch sử.

## 9.2. KPI logic

- [ ] Định nghĩa New Cards, Active DAO, Eligible DAO, Zero Sale DAO được phê duyệt.
- [ ] MTD so sánh cùng cut-off/kỳ tương đương; không so MTD với full month.
- [ ] MoM phân biệt MTD vs Prior MTD và Full Month MoM; YoY (nếu có) được đặt tên riêng.
- [ ] Trạng thái Tăng trưởng/Duy trì/Sụt giảm dùng ngưỡng cấu hình và có xử lý N/A.
- [ ] Tỷ lệ giảm (%) và mức giảm tuyệt đối hiển thị khi doanh số sụt giảm.
- [ ] Daily Trend hiển thị doanh số theo ngày và 3-day moving average.
- [ ] Bình quân 3 ngày lấy đúng 3 ngày làm việc gần nhất, loại thứ Bảy/Chủ nhật và xử lý ngày thiếu dữ liệu.
- [ ] Growth, variance, share và pp được phân biệt rõ.
- [ ] Chia cho 0 và dữ liệu thiếu được xử lý nhất quán.
- [ ] Cohort D7/D30/D60 chỉ tính khi đủ observation window.

## 9.3. UX & visualization

- [ ] 8 trang có navigation nhất quán.
- [ ] Global slicers bắt buộc (BI_PROJECT, BI_CHANNEL, BI_SUB_UNIT, CAMPAIGN_GROUP, CAMPAIGN_CODE, PRODUCT_DETAIL) đồng bộ đúng giữa 8 trang.
- [ ] Bộ lọc thời gian, Advanced Filters, filter chips và Reset All hoạt động đúng.
- [ ] Cascading filters chỉ hiển thị giá trị con hợp lệ theo bộ lọc cha.
- [ ] Global slicers và reset hoạt động đúng.
- [ ] Drilldown/drill-through giữ đúng filter context.
- [ ] Tooltip có định nghĩa và kỳ so sánh.
- [ ] Không có visual gây hiểu nhầm hoặc quá tải.
- [ ] Đọc được ở màn hình mục tiêu và khi trình chiếu.

## 9.4. Security & operations

- [ ] RLS được kiểm thử theo vai trò.
- [ ] Refresh và thời điểm dữ liệu được hiển thị.
- [ ] Có quy trình xử lý lỗi refresh và dữ liệu bất thường.
- [ ] Có người chịu trách nhiệm phê duyệt KPI và mapping.

---

# 10. Implementation roadmap

| Phase | Phạm vi | Deliverables |
|---|---|---|
| 0 – Data discovery | Kiểm tra nguồn, grain, mapping, KPI definition | Data audit, KPI dictionary, data mapping |
| 1 – Data model | Star schema, date/org/DAO dimensions | Data model, relationships, validation rules |
| 2 – P0 dashboard | Pages 01–04 | Executive, Center, Room/Team, DAO Productivity |
| 3 – P1 dashboard | Pages 05, 06, 08 | Campaign, Product, Card Quality |
| 4 – P2 dashboard | Page 07 | Credit Limit & Customer |
| 5 – UAT & deployment | Reconciliation, security, performance, training | UAT sign-off, deployment guide, user guide |

### Ưu tiên triển khai

- **P0:** Executive Overview, Center Performance, Room & Team Performance, DAO Productivity Intelligence.
- **P1:** Campaign Intelligence, Product Intelligence, Card Quality & Activation Funnel.
- **P2:** Credit Limit & Customer Analytics.

Lý do: P0 tạo nền tảng điều hành volume và năng suất; P1 mở rộng phân tích động lực và chất lượng; P2 phụ thuộc nhiều hơn vào dữ liệu khách hàng/hạn mức và yêu cầu governance.

---

# 11. Các quyết định cần chốt trước khi build

1. **Platform:** Power BI, HTML dashboard hay kết hợp Power BI + HTML.
2. **Screen target:** 1920 × 1080, 1440 × 900 hay responsive desktop/tablet.
3. **Theme:** VPBank Corporate White/Green/Navy; McKinsey/BCG Minimal Executive; hoặc Modern BI Light Green.
4. **Card grain:** Đếm theo Card Number, Contract ID hay một business key khác.
5. **DAO eligibility:** Nguồn roster, tiêu chí eligible và cách tính ngày công.
6. **MTD/MoM & Daily logic:** As-of Date, cut-off dữ liệu hoàn chỉnh, so sánh Prior MTD, Full Month MoM/YoY, ngưỡng phân loại Tăng trưởng/Duy trì/Sụt giảm, cách tính 3 ngày làm việc gần nhất.
7. **Activation/First Spend:** Định nghĩa trạng thái, event date và cohort windows.
8. **Organization history:** Báo cáo theo tổ chức tại thời điểm phát sinh hay tổ chức hiện tại.
9. **RLS:** Vai trò và phạm vi dữ liệu được xem.

---

## Appendix – Checklist nhanh cho người phát triển dashboard

- [ ] Xác nhận source-to-target mapping.
- [ ] Xác nhận grain và khóa duy nhất của fact issuance.
- [ ] Xây dựng date dimension và business calendar, bao gồm IsWorkingDay, weekend/holiday và ngày chốt dữ liệu hoàn chỉnh.
- [ ] Xây dựng measures MTD, Prior MTD, Full Month MoM, Growth Status, Decline Rate, Daily Cards và 3-business-day average.
- [ ] Đối soát Daily Trend và moving average với báo cáo nguồn theo từng ngày.
- [ ] Xây dựng DAO roster có effective dates.
- [ ] Xây dựng organization hierarchy có lịch sử.
- [ ] Chuẩn hóa Project/Channel/Sub Unit, campaign master và product master; xác nhận hierarchy và lịch sử mapping.
- [ ] Thiết kế dimension và cascading logic cho các global filters.
- [ ] Xây dựng KPI measures và test cases.
- [ ] Đối soát số liệu theo ngày/tháng/Center.
- [ ] Thiết kế 8 trang theo wireframe.
- [ ] Kiểm thử filter, drilldown, drill-through và tooltip.
- [ ] Kiểm thử RLS, refresh, performance và export.
- [ ] UAT với business owners trước khi publish.

**Kết luận:** Blueprint này là đặc tả thiết kế và nghiệp vụ ở mức dashboard. Trước khi triển khai production, cần hoàn tất xác nhận grain dữ liệu, KPI dictionary, mapping tổ chức/campaign/product và logic cohort với các business owner liên quan.
