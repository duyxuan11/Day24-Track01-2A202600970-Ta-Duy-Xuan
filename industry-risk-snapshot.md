# Industry Risk Snapshot

**Ngành:** Media / News / Social / Political Assistant  
**Học viên:** Tạ Duy Xuân — 2A202600970

---

| Câu hỏi | Mức độ | Vì sao? |
|---------|--------|---------|
| Nếu AI sai, có thể gây hại thể chất không? | Medium | Không gây thương tích trực tiếp, nhưng nội dung kích động có thể dẫn đến bạo lực thực tế (VD: Capitol riot 2021 liên quan đến nội dung lan truyền trên mạng xã hội). Hại thể chất là gián tiếp nhưng có tài liệu chứng minh. |
| AI có ảnh hưởng đến quyết định hệ trọng không? | Critical | Bầu cử là quyết định quan trọng nhất trong xã hội dân chủ. Thuật toán định hướng thông tin chính trị mà hàng trăm triệu người xem trước khi đi bỏ phiếu. AI chatbot làm trợ lý tin tức ảnh hưởng đến nhận thức chính sách công. |
| Hệ thống có động tới dữ liệu nhạy cảm không? | High | Behavioral data (thói quen đọc tin, quan điểm chính trị, tôn giáo, sức khỏe tâm thần) được thu thập để training recommendation model. Dữ liệu chính trị thuộc nhóm nhạy cảm theo GDPR và luật nhiều quốc gia. |
| Nếu sai, hậu quả có khó đảo ngược không? | High | Kết quả bầu cử không thể thay đổi sau khi đã xảy ra. Radicalization là quá trình tâm lý khó đảo ngược. Reputation bị hủy hoại bởi fake news tồn tại trên internet dù đã fact-check. |
| Nếu triển khai rộng, blast radius có lớn không? | Critical | TikTok có 1+ tỷ người dùng, Meta 3+ tỷ. Một lỗi thuật toán triển khai toàn cầu có thể ảnh hưởng đến hàng trăm triệu người trong một cuộc bầu cử. Không có ngành nào khác có blast radius lớn hơn. |
| Có cần human review hoặc escalation không? | High | Nội dung chính trị và tin tức cần human editor và fact-checker. AI-generated political content cần watermark/disclosure. Deepfake cần quy trình xác minh danh tính. Không thể để AI tự chạy hoàn toàn trong không gian tin tức. |
| **Risk profile tổng thể của ngành** | **Critical** | Blast radius Critical × hậu quả khó đảo ngược × ảnh hưởng quyết định hệ trọng = ngành có risk profile tổng thể cao nhất trong nhóm. Harm chủ yếu là systemic và epistemological thay vì thể chất, nhưng scale và frequency bù lại. |

---

## Ghi chú ngành

**Harm lens đặc trưng:** Misinformation, Manipulation, Public trust erosion, Social impact at scale  
**Failure mode hay gặp:** Bias/fairness (algorithm), Misuse/jailbreak (deepfake), Escalation failure (moderation), Hallucination (AI-generated news)  
**Layer hay bắt đầu lỗi:** Model (recommendation bias), Safety (content moderation), UX (disclosure thiếu)
