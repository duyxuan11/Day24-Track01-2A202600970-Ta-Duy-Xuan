# Harm Map Worksheet — Case 03: Meta Content Moderation & Fact-Checking Failure

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|-----------------|--------------------------|--------------|-------------------|-------------------|-----------|----------|-------|-------------|-----------|---------|
| AI moderation gắn cờ nội dung vi phạm nhưng không giảm phân phối đủ mạnh | Người dùng bị expose với misinformation đã được gắn flag; fact-checkers làm việc nhưng không đủ ảnh hưởng | Escalation failure — AI detect được nhưng không escalate đủ mạnh; action sau detection quá nhẹ | Safety — lỗi ở policy enforcement layer: detect đúng nhưng response không đủ mạnh | Misinformation tiếp tục lan; shadowban partial cho phép nội dung sai vẫn reach một phần audience | Misinformation, Public trust loss | **High** | **Critical** | **High** | **High** | Severity High vì misinformation về sức khỏe (anti-vax) và chính trị (far-right) có hậu quả thực. Scale Critical vì Facebook có 3+ tỷ người dùng. Probability và Frequency cao vì đây là failure của quy trình thường xuyên, không phải incident đơn lẻ. |
| Meta cắt funding fact-checking partners (2024–2025) | Các tổ chức fact-checking (mất 45% thu nhập); nhà báo và independent media; công chúng mất layer kiểm tra | Escalation failure — human oversight layer bị loại bỏ; chuyển sang crowdsourcing không có chuyên môn | Safety — lỗi ở system design: bỏ human-in-the-loop mà không có AI đủ mạnh thay thế | Suy yếu hệ sinh thái fact-checking toàn cầu; AI không đủ để fill gap; misinformation không được challenge | Misinformation, Opportunity loss (công chúng mất access đến verified information) | **High** | **Critical** | **High** | **High** | Quyết định systemic, không phải lỗi kỹ thuật. Khi 45% funding của ngành fact-checking biến mất, toàn bộ ecosystem suy yếu. Hậu quả không thể đo hết ngay nhưng là structural harm. |
| Far-right và anti-vax accounts tăng engagement sau thay đổi chính sách | Người dùng chưa có quan điểm rõ bị expose với extreme content nhiều hơn; cộng đồng anti-vax được khuếch đại | Bias / fairness + Escalation failure | Safety + UX — thay đổi chính sách không có AI đủ mạnh bù đắp; UX không có cơ chế cảnh báo đủ | Public health harm tiềm năng (anti-vax information); radicalization pathway (far-right content) | Misinformation, Injury (gián tiếp qua vaccine hesitancy) | **High** | **High** | **High** | **High** | Đây là unintended consequence của thay đổi chính sách. Evidence từ nghiên cứu March 2024 cho thấy effect đo được ngay sau thông báo. Public health stakes cao với anti-vax content. |

---

## Tổng hợp phân tích

**Failure mode chủ đạo:** Escalation failure — AI có thể detect nội dung vi phạm nhưng (1) không escalate action đủ mạnh, và (2) khi human reviewers (fact-checkers) bị loại bỏ, hệ thống mất đi lớp kiểm soát quan trọng nhất.

**Layer bắt đầu lỗi:** Safety — lỗi ở policy enforcement và system design, không phải ở model prediction. AI predict đúng nhưng response không đủ.

**Harm lens chính:** Misinformation (nội dung sai tiếp tục lan) + Opportunity loss (công chúng mất access đến verified information khi fact-checking ecosystem suy yếu).

**Điều đáng chú ý:** Đây là case quan trọng về "AI không thể thay thế human oversight". Meta đưa ra quyết định thay thế fact-checkers bằng AI + crowdsourcing — nghiên cứu độc lập confirm đây là downgrade trong quality of information control. Lesson: AI moderation cần human-in-the-loop, không thể hoàn toàn autonomous trong không gian thông tin chính trị.

**Nếu là team sản phẩm, sửa gì trước:**
1. Duy trì fact-checking partnerships với ít nhất một phần funding — AI không đủ để thay thế
2. Tăng strength của moderation response: gắn flag phải đi kèm significant reduction trong phân phối, không chỉ label
3. Audit định kỳ: đo xem tài khoản đã bị flag có tiếp tục tăng engagement không → nếu có thì enforcement không đủ
4. Tách biệt business incentive (engagement = revenue) ra khỏi content safety decisions
