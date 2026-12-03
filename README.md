📊 Tóm tắt Báo cáo Phân tích Kinh doanh Toy Stores (2022 – 09/2023)
> **Công cụ & Phương pháp:** Star Schema, Thống kê mô tả, Phân tích đa chiều (Multidimensional Analysis), DAX Logic & Power BI Dashboard.
1. Giới thiệu chung & Quy mô dữ liệu
Bài báo cáo thực hiện phân tích dữ liệu hoạt động kinh doanh của hệ thống bán lẻ đồ chơi Toy Stores trong giai đoạn từ 01/2022 đến 09/2023. Mục tiêu cốt lõi là đo lường hiệu quả vận hành, đánh giá danh mục sản phẩm, nhận diện tính mùa vụ, kiểm soát bài toán tồn kho và đề xuất chiến lược tối ưu cho Quý IV/2023 cũng như năm 2024.
Cấu trúc bộ dữ liệu (4 bảng chính)
Sales (Giao dịch): Hơn 800.000 dòng giao dịch bán hàng.
Products (Sản phẩm): 35 mã sản phẩm (SKU) thuộc 5 nhóm ngành hàng (Toys, Games, Electronics, Art & Crafts, Sports & Outdoors).
Stores (Cửa hàng): 50 cửa hàng đặt tại 29 thành phố, phân bổ theo 4 loại hình vị trí (Downtown, Commercial, Residential, Airport).
Inventory (Tồn kho): Gần 30.000 đơn vị hàng hóa đang lưu kho.
2. Cấu trúc nội dung báo cáo
Báo cáo được tổ chức chặt chẽ thành 3 phần lớn:
Phần I: Bối cảnh, Mục đích, Tổng quan dữ liệu & Phương pháp thực hiện
Phần II: Kết quả phân tích và phân nhóm — Gồm 5 mảng trọng tâm:
Phân tích thống kê mô tả (Descriptive Statistics)
Tổng quan hiệu quả kinh doanh (Overview)
Hiệu suất theo cửa hàng (Store Performance)
Hiệu suất theo sản phẩm (Product Performance)
Xu hướng & Mùa vụ (Trend & Seasonality) và Quản trị tồn kho (Inventory)
Phần III: Kết luận tổng hợp và Khuyến nghị chiến lược — Định hướng hành động cho Quý IV/2023 và năm 2024.
3. Các nội dung trọng tâm đã phân tích
A. Thống kê mô tả & Tổng quan tài chính (2022 vs. 2023)
Hiệu quả tài chính: Tổng doanh thu năm 2023 đạt 6,96 triệu USD (giảm nhẹ 6,9% so với mức 7,48 triệu USD của năm 2022). Tuy nhiên, lợi nhuận giảm sâu tới 17% (từ 2,19 triệu xuống 1,82 triệu USD), kéo biên lợi nhuận giảm từ 29,27% xuống 26,20% do áp lực chi phí vận hành và tồn kho tăng cao.
Độ ổn định vận hành: Độ lệch chuẩn doanh số ($S.D$) giảm nhẹ từ `15.87` xuống `15.15`, phản ánh sự phân bổ doanh số giữa các cửa hàng dần cân bằng và ổn định hơn.
B. Hiệu suất theo Cửa hàng & Vị trí địa lý (Store Performance)
Theo loại hình vị trí:
Downtown: Giữ vững vị thế trụ cột (chiếm ~57% tổng doanh thu và hàng tồn kho).
Airport: Tốc độ tăng trưởng doanh thu bình quân ngày mạnh nhất nhờ sự phục hồi du lịch (tăng từ $629.48 lên $810.48).
Residential: Doanh số bình quân tăng đột biến gần gấp đôi (từ `45.10` lên `99.10`), mở ra dư địa mở rộng lớn.
Commercial: Duy trì dòng tiền ổn định nhưng chịu áp lực chi phí mặt bằng cao.
Phân nhóm 4 loại cửa hàng (dựa trên Total Sales & Profit Margin):
Star Performers (10–12% số cửa hàng): Đóng góp >40% tổng doanh thu (tiêu biểu: Toys Ciudad de Mexico 2).
Growth Drivers (~20%): Doanh thu cao nhưng biên lợi nhuận thấp (< 28%).
Potential Stores (25–30%): Quy mô vừa và nhỏ nhưng biên lợi nhuận cao (≥ 28%).
Low Performers (~35%): Hiệu suất kém cả về doanh thu lẫn lợi nhuận (như Toluca 2, Merida 1), cần tái cấu trúc hoặc hợp nhất.
C. Hiệu suất Danh mục & Phân khúc Sản phẩm (Product Performance)
Dịch chuyển cơ cấu ngành hàng: Art & Crafts bứt phá mạnh mẽ (tăng tỷ trọng doanh thu từ 12,12% lên 25,84%) và trở thành động lực tăng trưởng chính nhờ giá vốn thấp. Ngược lại, Electronics sụt giảm mạnh (từ 19,25% xuống 11,58%) do cạnh tranh gay gắt và biên lợi nhuận thấp.
Khoảng giá tối ưu: Phân khúc trung cấp từ $10 – $20 chiếm tỷ trọng đóng góp lớn nhất vào cả doanh thu lẫn lợi nhuận trong suốt 2 năm.
Phân loại 6 nhóm sản phẩm chiến lược (DAX Logic):
Elite Revenue Optimizers (Siêu sao): Doanh thu, lợi nhuận và biên lợi nhuận đều cao (Action Figure, Colorbuds, Deck Of Cards).
Profit Margin Enhancers (Bò sữa): Bán chạy nhưng biên lợi nhuận thấp (Lego Bricks, Magic Sand, Nerf Gun).
Pricing Strategists: Doanh thu cao nhưng lợi nhuận đóng góp không tương xứng (Dino Egg, Rubik's Cube).
Market Expansion Leaders: Lợi nhuận và biên cao nhưng quy mô bán còn hạn chế (Barrel O' Slime, Etch A Sketch).
Revenue Growth Drivers (Viên ngọc thô): Biên lợi nhuận rất hấp dẫn (≥ 35%) nhưng doanh số còn thấp (Jenga, Plush Pony).
Product Review Candidates (Gánh nặng): Hiệu suất kém toàn diện, cần thanh lý (Monopoly, Teddy Bear, Classic Dominoes).
D. Xu hướng & Tính Mùa vụ (Trend & Seasonality)
Chu kỳ mùa vụ:
Quý IV (đỉnh Tháng 12): Mùa cao điểm nhất trong năm, dẫn dắt bởi nhóm Toys và Games.
Tháng 3 – 4: Mùa cao điểm thứ hai đầu năm, bùng nổ ở nhóm Art & Crafts (tăng >450% trong T1–T2/2023).
Mùa hè (Tháng 6 – 8): Đỉnh tiêu thụ của Sports & Outdoors và nhóm cửa hàng tại Airport.
Tháng 8 – 9: Mùa thấp điểm chung của toàn hệ thống.
Mô hình chuỗi cung ứng linh hoạt (Agile Strategy Model): Áp dụng chiến lược Push (Đẩy hàng trước mùa vụ) cho nhóm tăng trưởng; Hybrid Push-Pull cho nhóm mùa vụ đơn cực; và Lean/Zero Inventory (ngừng nhập, xả hàng) cho nhóm suy giảm (Electronics).
E. Quản trị Tồn kho (Inventory)
Bài toán mất cân đối kép: Tổng tồn kho toàn hệ thống tăng 69% (đạt gần 30.000 đơn vị) nhưng chủ yếu bị "đóng băng" ở các mặt hàng bán chậm (Mr. Potatohead, Mini Basketball Hoop). Trong khi đó, các sản phẩm bán chạy và biên lợi nhuận cao (Colorbuds, Barrel O' Slime, Jenga) lại liên tục thiếu hàng (stockout).
Xu hướng thiếu hàng mang tính hệ thống: Số sự cố hết hàng tăng tuyến tính từ 2 vụ (tuần 1) lên 35 vụ (tuần 9), nghiêm trọng nhất tại các chi nhánh như Toys Toluca 2, Cuernavaca 1, Tuxtla Gutierrez 1.
Phân loại cửa hàng theo vòng quay tồn kho (Inventory Turnover):
High Performance (`≥ 17.000`): Nhân rộng mô hình và ưu tiên bổ sung hàng nhanh.
Medium Performance (`13.000 – 17.000`): Rà soát loại bỏ hàng bán chậm để tối ưu vòng quay.
Low Performance (`< 13.000`): Thanh lý khẩn cấp hàng tồn đọng và tái cấu trúc danh mục SKU.
