# Brief Case 02 — TikTok Political Algorithm Bias (U.S. Election 2024)

| Field | Nội dung |
|-------|----------|
| **Tên case** | TikTok Pro-Republican Algorithm Bias — U.S. Presidential Election 2024 |
| **Ngành** | Media / News / Social / Political Assistant |
| **Tổ chức / sản phẩm** | TikTok (ByteDance) — recommendation algorithm hệ thống For You Page (FYP) |
| **Use case AI** | Machine learning-based recommendation algorithm quyết định nội dung chính trị nào được hiển thị trong feed người dùng |
| **Thời điểm** | Chiến dịch bầu cử tổng thống Mỹ 2024 (tháng 7–11/2024) |
| **Case xảy ra chuyện gì?** | Nghiên cứu audit phát hiện TikTok's recommendation algorithm có thiên lệch có hệ thống: tài khoản thân Cộng hòa nhận được nhiều nội dung phù hợp quan điểm của họ hơn, trong khi tài khoản thân Dân chủ bị đưa nhiều nội dung trái quan điểm hơn. Algorithm cũng ưu tiên nội dung độc hại và partisan thu hút engagement cao (nội dung về nhập cư và gian lận bầu cử có mức toxicity cao nhất). |
| **Stakeholder bị ảnh hưởng** | Cử tri Mỹ (đặc biệt tại 3 bang được nghiên cứu); người dùng TikTok thân Dân chủ bị phơi bày nhiều hơn với nội dung đối lập; hệ sinh thái thông tin bầu cử |
| **Số liệu chính** | **323 audit experiments** với tài khoản sock-puppet được kiểm soát; **51,680 video chính trị** được phân tích từ chu kỳ bầu cử 2024. Tài khoản thân Cộng hòa nhận "significantly more ideologically aligned content" so với tài khoản thân Dân chủ. Tài khoản thân Dân chủ bị expose nhiều hơn với nội dung đối lập. Nội dung về immigration và election fraud có toxicity cao nhất nhưng engagement cao nhất. |
| **Trích nguồn ngắn** | "Republican-leaning accounts received significantly more ideologically aligned content than Democratic-leaning accounts, while Democratic-leaning accounts were more frequently exposed to opposing viewpoints" — Nature, 2025. |
| **Nguồn 1** | Nature — "Systematic partisan content skews in TikTok during the 2024 US elections" (2025). URL: https://www.nature.com/articles/s41586-026-10447-1 |
| **Nguồn 2** | Harvard Kennedy School Misinformation Review — "Toxic politics and TikTok engagement in the 2024 U.S. election". URL: https://misinforeview.hks.harvard.edu/article/toxic-politics-and-tiktok-engagement-in-the-2024-u-s-election/ |
| **Nguồn 3** | PSYPost — "TikTok's recommendations skewed towards Republican content during the 2024 U.S. presidential race" (2025). URL: https://www.psypost.org/tiktoks-algorithm-exhibited-pro-republican-bias-during-2024-presidential-race-study-finds/ |
| **Ghi chú độ tin cậy** | Primary source: peer-reviewed research đăng trên Nature (journal uy tín cao nhất). Methodology rõ ràng: 323 controlled experiments. Secondary source: Harvard Kennedy School (tổ chức nghiên cứu uy tín). Không có conflict giữa các nguồn. Độ tin cậy rất cao. |

---

## Tóm tắt fact chính

- **Loại AI:** Recommendation algorithm (machine learning, collaborative filtering + behavioral signals)
- **Bias detected:** Asymmetric political content distribution theo đảng phái
- **Cơ chế:** Algorithm ưu tiên engagement → nội dung độc hại / partisan thu hút clicks nhiều hơn → được đẩy nhiều hơn → reinforcement loop
- **Hậu quả tiềm tàng:** Cử tri thân Cộng hòa bị echo chamber hóa, cử tri thân Dân chủ bị expose cross-partisan content nhiều hơn → bất đối xứng thông tin trong bầu cử
- **Tại sao case này mạnh:** Methodology khoa học nghiêm ngặt (RCT-style audit), công bố trên Nature, quy mô lớn (51K+ video), timing rõ ràng gắn với bầu cử thực
