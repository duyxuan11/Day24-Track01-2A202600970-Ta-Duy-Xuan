# Harm Map Worksheet — Case 01: Biden Deepfake Robocall

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|-----------------|--------------------------|--------------|-------------------|-------------------|-----------|----------|-------|-------------|-----------|---------|
| Cử tri nghe robocall và tin đây là giọng Biden thật | Cử tri New Hampshire (đặc biệt cử tri Dân chủ chưa quyết định đi bỏ phiếu) | Misuse / jailbreak — AI voice cloning bị dùng để mạo danh nhân vật chính trị | Safety — không có cơ chế phát hiện / ngăn chặn deepfake audio tại điểm phân phối (carrier, robocall platform) | Voter suppression: cử tri không đi bỏ phiếu dựa trên thông tin sai, tác động đến kết quả bầu cử | Misinformation, Dignity loss (Biden bị mạo danh), Opportunity loss (cử tri mất quyền bầu cử hiệu quả) | **Critical** | **Medium** | **Medium** | **Low** | Severity Critical vì election outcome không thể đảo ngược sau khi xảy ra. Scale Medium vì nhắm vào 1 bang cụ thể (không phải toàn quốc). Probability Medium vì cần kẻ xấu có chủ đích + công cụ + infrastructure. Frequency Low vì là incident đầu tiên loại này — nhưng có xu hướng tăng. |
| Tin tức về robocall lan truyền trước bầu cử | Công chúng rộng hơn, cử tri cả nước | Misuse / jailbreak | UX — thiếu watermark, disclosure, hoặc cơ chế xác thực audio chính trị | Erosion of trust: ngay cả khi biết là giả, mọi người bắt đầu nghi ngờ audio thật của chính trị gia | Misinformation, Public trust loss | **High** | **High** | **High** | **Medium** | Chỉ cần 1 incident để gieo hạt nghi ngờ ("lần sau có thể là deepfake"). Ảnh hưởng rộng hơn bản thân vụ việc vì tạo precedent tâm lý. |
| AI voice cloning tools thương mại được tận dụng | Nhà cung cấp AI voice tools, platforms | Misuse / jailbreak | Safety — thiếu guardrails ngăn clone giọng nhân vật công chúng | Platform liability và reputational harm | Dignity loss (nhân vật bị clone), Privacy loss | **High** | **Medium** | **High** | **Medium** | Công cụ voice cloning dễ tiếp cận, chi phí thấp → barrier to entry thấp cho kẻ xấu. Probability cao vì tools sẵn có. |

---

## Tổng hợp phân tích

**Failure mode chủ đạo:** Misuse / jailbreak — AI được dùng đúng chức năng (synthesize voice) nhưng sai mục đích (mạo danh chính trị gia để voter suppression).

**Layer bắt đầu lỗi:** Safety — lỗi nằm ở thiếu cơ chế an toàn tại nhiều điểm: (1) platform voice cloning không có guardrails với public figures, (2) robocall carrier không có phát hiện deepfake, (3) không có hệ thống disclosure AI-generated content bắt buộc.

**Harm lens chính:** Misinformation (thông tin sai về ý định của Biden) + Dignity loss (Biden bị mạo danh) + Opportunity loss (cử tri có thể đã mất cơ hội bầu cử).

**Điều đáng chú ý:** Đây là case "low frequency, high impact" — không xảy ra thường xuyên nhưng mỗi lần xảy ra đều để lại hậu quả khó đảo ngược (election outcome, erosion of trust về audio/video thật).

**Nếu là team sản phẩm, sửa gì trước:**
1. Thêm guardrail cứng: không cho phép clone giọng nói của chính trị gia, quan chức chính phủ đương nhiệm
2. Require watermark/disclosure kỹ thuật số trong audio AI-generated
3. Phối hợp với carrier để detect và flag robocall nghi là deepfake
