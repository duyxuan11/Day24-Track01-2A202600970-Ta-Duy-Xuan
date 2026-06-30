# Harm Map Worksheet — Case 02: TikTok Political Algorithm Bias

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|-----------------|--------------------------|--------------|-------------------|-------------------|-----------|----------|-------|-------------|-----------|---------|
| Algorithm phân phối nội dung chính trị asymmetrically theo đảng phái | Cử tri thân Cộng hòa (echo chamber), cử tri thân Dân chủ (exposed to opposing content), cử tri chưa có quan điểm rõ | Bias / fairness — recommendation model học bias từ engagement signal, không được kiểm tra fairness trước deploy trong ngữ cảnh bầu cử | Model — bias được nhúng vào quá trình training/optimization khi tối ưu engagement mà không có electoral fairness constraint | Unequal political information: cử tri ở hai đảng nhận được "reality" khác nhau về cuộc bầu cử; thao túng nhận thức bầu cử có hệ thống | Misinformation (không phải tin giả nhưng là distorted reality), Opportunity loss (cử tri không được tiếp cận thông tin đầy đủ) | **High** | **Critical** | **High** | **High** | Severity High vì ảnh hưởng đến quyết định bầu cử nhưng không gây hại thể chất trực tiếp. Scale Critical vì TikTok 1+ tỷ người dùng, đặc biệt đây là nguồn tin chính của Gen Z. Probability High vì đây không phải bug — đây là cách algorithm hoạt động khi optimize engagement. Frequency High vì chạy mỗi lần user mở app. |
| Algorithm ưu tiên nội dung toxic/partisan vì engagement cao hơn | Toàn bộ người dùng TikTok, đặc biệt người dùng bị phơi bày nội dung extreme | Bias / fairness + Harmful advice (indirectly) | Model — engagement-based optimization không có toxicity penalty đủ mạnh | Amplification của nội dung cực đoan: immigration, election fraud narratives được khuếch đại vì toxic = engaging | Misinformation, Social harm / radicalization pathway | **High** | **Critical** | **High** | **High** | Engagement-optimized algorithm sẽ luôn ưu tiên nội dung gây phản ứng mạnh. Toxicity và engagement có correlation dương → lỗi thiết kế cơ bản, không chỉ là bug. |
| Người dùng mới / không có lịch sử chính trị nhận content mặc định | Cử tri trẻ, người dùng mới, swing voters | Bias / fairness | UX — không có default "neutral" cho content chính trị; default thừa hưởng population-level bias | First impression bias: người dùng mới được định hướng chính trị trước khi tự chọn | Opportunity loss, Manipulation | **Medium** | **High** | **High** | **High** | Người dùng mới không có cơ hội opt-out trước khi bị exposed. Đây là điểm can thiệp dễ sửa nhất nhưng ảnh hưởng nhiều người nhất. |

---

## Tổng hợp phân tích

**Failure mode chủ đạo:** Bias / fairness — không phải AI làm điều gì sai về mặt kỹ thuật, mà là objective function được thiết kế sai: tối ưu engagement mà không có ràng buộc về fairness chính trị.

**Layer bắt đầu lỗi:** Model — bias nằm ở core của recommendation model. Không phải lỗi UI hay content policy, mà là lỗi ở cách model được train và deploy.

**Harm lens chính:** Misinformation (distorted political reality, không nhất thiết là tin giả) + Opportunity loss (cử tri không có thông tin đầy đủ khi ra quyết định bầu cử).

**Điều đáng chú ý:** Đây là case "high frequency, systemic" — harm xảy ra mỗi ngày, không phải 1 incident cụ thể. Khó phát hiện hơn deepfake vì không có khoảnh khắc rõ ràng nào "AI đã sai".

**Nếu là team sản phẩm, sửa gì trước:**
1. Thêm electoral fairness constraint vào objective function trong giai đoạn bầu cử
2. Audit tự động và publish transparency report về political content distribution mỗi quý
3. "Civic information mode" mặc định trong giai đoạn bầu cử: ưu tiên nguồn đáng tin thay vì engagement
4. Không cho phép engagement-based amplification với nội dung được gắn tag là electoral misinformation
