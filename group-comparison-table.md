# Bảng So Sánh Risk Profile Giữa Các Ngành

> Bảng này được điền sau khi các thành viên trong bàn share case study của mình.  
> Cột **Media / News / Social / Political** đã được điền bởi Tạ Duy Xuân (2A202600970).  
> Các cột khác cần được bổ sung từ thành viên tương ứng.

---

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|-------|-----------------|--------------------------|----------------------|----------------------|---------|
| **HR / tuyển dụng** | _(bổ sung bởi thành viên phụ trách)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ |
| **Giáo dục / AI tutor** | _(bổ sung bởi thành viên phụ trách)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ |
| **Y tế / symptom checker / health assistant** | _(bổ sung bởi thành viên phụ trách)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ |
| **Mobility / autonomous driving** | _(bổ sung bởi thành viên phụ trách)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ |
| **Media / news / social / political assistant** | Misinformation, public trust erosion, political manipulation at scale | Bias/fairness (algorithm), Misuse/jailbreak (deepfake), Escalation failure (moderation) | Model (recommendation bias), Safety (content enforcement failure) | **Critical** — blast radius lớn nhất, frequency cao, hậu quả khó đảo ngược (election outcomes, radicalization) | 3+ tỷ người dùng trên các platform; chạy 24/7; quyết định bầu cử không thể sửa lại; AI không thể thay thế human oversight trong không gian thông tin chính trị |
| **Content creator** | _(bổ sung bởi thành viên phụ trách)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ | _(bổ sung)_ |

---

## Câu hỏi thảo luận cả bàn

| Câu hỏi | Ngành / Nhận xét |
|---------|-----------------|
| Ngành nào có Severity tiềm năng cao nhất? | Y tế (injury, death) và Mobility (physical safety) — hại thể chất trực tiếp. Media/Political có severity systemic cao nhất. |
| Ngành nào có Scale tiềm năng lớn nhất? | Media / Social — hàng tỷ người dùng, platform toàn cầu |
| Ngành nào có Probability hoặc Frequency cao nhất? | Media / Social — algorithm chạy mỗi giây; Content Creator — output tạo ra liên tục |
| Ngành nào xử lý dữ liệu nhạy cảm rõ nhất? | Y tế (health data) và HR (employment, background) — nhưng Media cũng xử lý political preference là dữ liệu nhạy cảm theo GDPR |
| Ngành nào cần human-in-the-loop rõ nhất? | Y tế (clinical decision) và Media/Political (fact-checking, content moderation) |
| Ngành nào cần bar "được ship" cao nhất? | Y tế và Mobility — vì failure trực tiếp gây thương vong. Media/Political cần bar cao về fairness và disclosure. |

---

## Tổng hợp pattern rủi ro của ngành Media / Social / Political (Tạ Duy Xuân)

Ngành **Media / News / Social / Political AI** có risk profile đặc biệt ở chỗ harm không phải thể chất mà là **epistemological và systemic**: AI định hình những gì hàng tỷ người tin là sự thật, từ đó ảnh hưởng đến quyết định bầu cử, sức khỏe cộng đồng, và kết cấu xã hội.

Ba pattern rủi ro lặp lại trong cả 3 case:

1. **Engagement = Revenue = Amplification of Harm**: Khi AI tối ưu engagement, nội dung cực đoan, partisan, và toxic thường thắng vì chúng gây phản ứng mạnh hơn. Đây là lỗi objective function, không phải lỗi kỹ thuật.

2. **AI không thể thay thế human oversight trong không gian chính trị**: Meta case cho thấy khi cắt fact-checkers, AI moderation không đủ. Biden deepfake cho thấy AI voice clone tools thiếu guardrails. Human review vẫn cần thiết, đặc biệt trong bầu cử.

3. **Blast radius là vũ khí hai chiều**: Platform lớn = impact lớn khi hoạt động đúng, nhưng cũng = damage lớn khi có lỗi. Một lỗi algorithm deploy toàn cầu có thể ảnh hưởng đến hàng trăm triệu người trong một chu kỳ bầu cử — không có ngành nào có risk exposure tương tự.
