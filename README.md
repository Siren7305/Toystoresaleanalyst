# 📊 Tóm tắt Báo cáo Phân tích Toy Stores (2022 – 09/2023)

## 1. Giới thiệu chung

* **Mục tiêu:** Đánh giá hiệu quả kinh doanh, danh mục sản phẩm, tính mùa vụ và quản trị tồn kho của chuỗi bán lẻ **Toy Stores**, từ đó đề xuất chiến lược cho Quý IV/2023 và năm 2024.

* **Dữ liệu & Công cụ:** Phân tích **>800.000** giao dịch, **35** sản phẩm (5 ngành hàng), **50** cửa hàng (4 loại hình vị trí) và **\~30.000** đơn vị tồn kho bằng **Power BI** (mô hình Star Schema & DAX).

## 2. Cấu trúc nội dung báo cáo

1. **Bối cảnh & Dữ liệu:** Mục tiêu, quy mô 4 bảng dữ liệu và phương pháp thực hiện.

2. **Kết quả phân tích & Phân nhóm:** Đi sâu vào 5 khía cạnh (*Thống kê mô tả, Tổng quan, Cửa hàng, Sản phẩm, Mùa vụ & Tồn kho*).

3. **Kết luận & Khuyến nghị:** Giải pháp ngắn hạn cho Quý IV/2023 và dài hạn cho năm 2024.

## 3. Các nội dung trọng tâm đã phân tích

* **Tổng quan tài chính:** Doanh thu 2023 đạt **6,96 triệu USD** (giảm nhẹ 6,9%), nhưng lợi nhuận giảm sâu **17%** (còn 1,82 triệu USD), khiến biên lợi nhuận giảm từ **29,27%** xuống **26,20%** do áp lực chi phí vận hành và tồn kho.

* **Hiệu suất Cửa hàng (*Store Performance*):**

  * **Downtown** là trụ cột chính (\~57% doanh thu); **Airport** tăng trưởng mạnh nhất nhờ du lịch; **Residential** có doanh số bình quân tăng gần gấp đôi.

  * Chia cửa hàng thành 4 nhóm (*Star Performers, Growth Drivers, Potential Stores, Low Performers*), trong đó nhóm dẫn đầu (*Star*) chỉ chiếm \~12% cửa hàng nhưng tạo ra **>40% doanh thu**.

* **Hiệu suất Sản phẩm (*Product Performance*):**

  * **Art & Crafts** tăng trưởng bứt phá (từ 12,12% lên **25,84%** tỷ trọng doanh thu), thay thế nhóm **Electronics** đang suy giảm mạnh. Phân khúc giá **\$10–$20** mang lại hiệu quả cao nhất.

  * Phân loại 35 sản phẩm thành **6 nhóm chiến lược** (từ nhóm *"Siêu sao"* như *Colorbuds, Action Figure* đến nhóm *"Gánh nặng"* cần thanh lý như *Monopoly, Teddy Bear*).

* **Xu hướng & Mùa vụ (*Trend & Seasonality*):**

  * Hai mùa cao điểm chính là **Quý IV** (đỉnh tháng 12) và **Quý I** (tháng 3–4); **tháng 8–9** là mùa thấp điểm.

  * Đề xuất chuỗi cung ứng linh hoạt: **Push** (đẩy hàng trước mùa vụ cho nhóm tăng trưởng), **Hybrid Push-Pull** (hàng mùa vụ đơn cực) và **Zero Inventory** (ngừng nhập nhóm suy giảm).

* **Quản trị Tồn kho (*Inventory*):**

  * Chỉ ra **bài toán mất cân đối kép**: Tồn kho tăng **69%** nhưng đọng ở hàng bán chậm, trong khi hàng chủ lực lại liên tục thiếu hụt (*stockout* tăng từ 2 lên 35 vụ/tuần).

  * Phân loại cửa hàng thành 3 nhóm theo tốc độ vòng quay tồn kho (*High, Medium, Low*) để điều phối và xả hàng tồn.
