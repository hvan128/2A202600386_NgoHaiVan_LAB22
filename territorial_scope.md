# Territorial Scope — GradeAI

**Startup:** GradeAI — AI Agent chấm bài tự luận Ngữ Văn THPT
**Founder:** Ngô Hải Văn — 2A202600386
**Date:** 11/05/2026
**Mục tiêu:** Xác định luật nào áp dụng + 4 deadline cần note vào Notion

---

## Câu hỏi 1 — User EU?

### Trạng thái hiện tại
- **User EU hiện có:** 0 (toàn bộ 50 GV pilot ở 3 trường THPT tư thục tại VN, không có chi nhánh EU)
- **Mục tiêu khách hàng theo PRD Day 17:** Giáo viên Ngữ Văn THPT **tại Việt Nam** — segment thuần nội địa
- **Vision Path Lab 17:** Mở rộng sang môn khác (Sử/Địa/GDCD) + cấp khác (THCS) + THPTQG — **vẫn trong VN**
- **Kế hoạch mở rộng EU 12 tháng tới:** **KHÔNG**

### Kết luận
- **EU AI Act áp dụng = NO** (hiện tại + ít nhất 12 tháng tới)
- **GDPR áp dụng = NO** (không xử lý dữ liệu cá nhân của EU resident)
- **Italy Law 132/2025 = NO** (không phát tán deepfake hoặc thao túng financial markets có user Ý)

### Lưu ý
- Nếu sau M18 launch B2B tier trường tư thục và có 1 trường quốc tế tại VN với dữ liệu của học sinh có hộ chiếu EU → **scope thay đổi**. Cần re-audit khi bắt đầu B2B sales với trường quốc tế.
- **Watchpoint:** Một số trường THPT tư thục VN có học sinh diện nước ngoài (hộ chiếu EU). Nếu trường đó là B2B customer + dữ liệu bài làm chứa thông tin học sinh EU citizen → GDPR có thể bị kích hoạt. **Phải check trước khi onboard trường loại này.**

---

## Câu hỏi 2 — Dữ liệu Việt Nam?

### Loại dữ liệu cá nhân đang xử lý (5 loại)

| # | Loại dữ liệu | Có/Không | Mức nhạy cảm | Nguồn |
|---|--------------|----------|--------------|-------|
| 1 | Tên/SĐT/Email | ✓ | Cơ bản | GV đăng ký tài khoản; tên học sinh trong bài làm (OCR) |
| 2 | Hành vi (browsing, click, edit pattern) | ✓ | Cơ bản | Helicone log + app telemetry (GV edit nhận xét, click pattern) |
| 3 | Vị trí (IP, GPS) | ✓ (IP only) | Cơ bản | Log truy cập web app — không thu GPS |
| 4 | Biometric (face, voice) | ✗ | -- | Không thu (chỉ OCR văn bản viết tay, không nhận diện chữ ký) |
| 5 | Tài chính (giao dịch, thẻ) | ✓ (khi paid) | Trung bình | Khi GV trả 200K/tháng — qua payment gateway (Stripe VN hoặc VNPay), không lưu raw card |
| **+** | **Dữ liệu giáo dục (điểm số, bài làm)** ⚠️ | ✓ | **CAO** | **Bài làm học sinh + điểm số = personal data về người chưa thành niên** |

### Có chuyển dữ liệu ra nước ngoài không?

| Vendor | Loại data chuyển | Nơi đặt server | Cross-border? |
|--------|------------------|----------------|---------------|
| **Anthropic (Claude Sonnet API)** | Bài viết của HS (sau OCR) + rubric + prompt | USA (us-east-1) | ✓ **CÓ** |
| **Google Cloud Vision API** | Ảnh chụp bài viết tay (chứa tên HS + chữ viết) | USA / multi-region | ✓ **CÓ** |
| **Helicone** (logging proxy) | Metadata + sample request/response | USA | ✓ **CÓ** |
| **AWS S3 / RDS** (giả định) | DB chính + bucket bài làm | Hiện đang ở us-east-1 | ✓ **CÓ** |

→ **100% data flow của GradeAI hiện đang chuyển ra nước ngoài (USA).**

### Kết luận
- **PDPL (91/2025/QH15) áp dụng = YES — gần như chắc chắn** (xử lý dữ liệu cá nhân của công dân VN tại VN)
- **CTIA (Cross-border Transfer Impact Assessment) cần nộp = YES** — bắt buộc vì 100% flow ra USA
- **DPIA (Data Protection Impact Assessment) cần nộp trong 60 ngày = YES** — đặc biệt vì xử lý dữ liệu của người chưa thành niên (học sinh) thuộc nhóm nhạy cảm cao theo PDPL
- **PDPL Điều 8 risk:** Nếu engineer paste bài làm vào ChatGPT public (không phải Claude for Work) → **phạt 10× doanh thu liên quan**. Đã có rule trong `Lab21/rules_rails_ritual.md` — cần verify enforced.
- **PDPL Điều 30 risk:** GradeAI là AI + xử lý big data educational → bắt buộc tuân thủ 5 yêu cầu: security by design, auditable, DPO (ân hạn 5 năm cho startup), DPIA 60 ngày, tuân thủ đạo đức.

### Action ngay tuần này
1. **Nộp DPIA** — startup mới bắt đầu xử lý từ Q1/2026 → đếm ngược 60 ngày từ ngày đầu pilot. Nếu pilot đã chạy >60 ngày → **đang vi phạm**.
2. **Nộp CTIA** — soạn 1 file mô tả: nơi đến (USA), mục đích (AI grading + OCR), bảo đảm bảo vệ (Anthropic Teams SOC 2 Type II, Google Cloud SCC), cơ chế khiếu nại.
3. **Audit data minimization**: bài làm có cần chứa tên thật học sinh không? **Có thể PII-strip trước khi gửi qua Claude API** (chỉ giữ bài viết, replace tên bằng `<STUDENT_TOKEN>`). Đây là quick win lớn.

---

## Câu hỏi 3 — Tầng rủi ro Luật AI VN?

### Phân loại theo Điều 9 Luật AI VN 134/2025/QH15

GradeAI ánh xạ vào **2 đặc điểm cùng lúc:**
- **Lĩnh vực giáo dục** → theo Điều 9, giáo dục thuộc tầng **CAO**
- **Tác động đến quyền cơ bản của người chưa thành niên** (điểm số ảnh hưởng kết quả học tập, có thể ảnh hưởng cơ hội vào đại học) → tăng nặng

### Lập luận chi tiết

> GradeAI là hệ thống AI áp dụng trong lĩnh vực giáo dục, gợi ý nhận xét và điểm số ảnh hưởng trực tiếp đến đánh giá học tập của học sinh THPT — đối tượng chưa thành niên. Theo Điều 9 Luật AI VN 134/2025/QH15, các hệ thống AI tác động đáng kể tới quyền cơ bản (bao gồm quyền được đánh giá công bằng trong giáo dục) thuộc **tầng CAO**.
>
> Lập luận phòng thủ "AI chỉ hỗ trợ, GV ký quyết định cuối" (theo Plan B của Risk R2 Lab 21) có thể đẩy phân loại xuống Trung bình — nhưng đây là position phải được **document rõ ràng trong DPIA + thiết kế UX hardgate** (đã có trong Lab 21 C1 mitigation: block "Xác nhận điểm" khi confidence < 0.70). Không có UX hardgate → mặc định Cao.

### Phân loại đề xuất: **TẦNG CAO** (conservative)

**Lý do chọn conservative thay vì push xuống Trung bình:**
1. Risk R2 Lab 21 đã cảnh báo: "tên sản phẩm là GradeAI — educational grading AI. Đây là definition của high-risk AI trong nhiều jurisdiction."
2. PDPL ưu đãi cho startup KHÔNG áp dụng cho Luật AI tầng Cao — nhưng ân hạn 18 tháng cho health/edu/finance giúp giảm gánh nặng implement.
3. Phân loại Cao = tự tin với investor (signal compliance maturity) + giảm rủi ro re-classify khi Bộ KH&CN audit.

### Nghĩa vụ tương ứng (Tầng CAO)

| # | Nghĩa vụ | Status hiện tại | Deadline |
|---|----------|-----------------|----------|
| 1 | Đánh giá phù hợp (Conformity Assessment) | ✗ Chưa làm | Trước launch paid version |
| 2 | Đăng ký với CSDL AI quốc gia | ✗ Chưa (cổng đang xây) | Khi cổng mở (sau 1/3/2026) |
| 3 | Giám sát con người (human oversight) | ✓ Có — GV review, hardgate confidence | Đã đáp ứng |
| 4 | Báo cáo sự cố nghiêm trọng | ✗ Chưa có process | 1 tuần (template trong Lab 21 incident_playbook đã có nền tảng) |
| 5 | Lưu log đầy đủ | ✓ Có qua Helicone | Đã đáp ứng |
| 6 | Thông báo Bộ KH&CN qua cổng AI quốc gia | ✗ | Khi cổng mở |
| 7 | Đại diện pháp lý VN (nếu vendor nước ngoài) | ⚠️ Anthropic/Google chưa rõ có đại diện VN — **rủi ro** | Audit vendor — phải làm tuần này |

### Plan B nếu push xuống Trung bình
- Cần thêm: (a) UX hardgate tuyệt đối — AI **không bao giờ** hiển thị điểm tự động, GV phải nhập tay điểm rồi AI chỉ gợi ý nhận xét; (b) Document rõ "AI không chấm điểm — AI chỉ generate feedback"; (c) Brand reposition theo R2 Plan B.
- **Hậu quả nếu push xuống:** chỉ phải dán nhãn ("đây là AI") + thông báo Bộ KH&CN — không cần đăng ký CSDL AI quốc gia.
- **Quyết định:** Giữ tầng Cao đến khi có hơn 500 GV active + traction rõ — lúc đó có resource để đầu tư compliance đầy đủ, không cần dùng Plan B reposition.

---

## 4 deadlines đã note vào Notion + Calendar

```
Hôm nay (11/05/2026)
   │
   ├─ 01/01/2026 [✓ đã qua] PDPL 91/2025/QH15 hiệu lực
   │                       → Đã trong vùng phải tuân thủ. DPIA + CTIA đang lùi
   │
   ├─ 01/03/2026 [✓ đã qua] Luật AI VN 134/2025/QH15 hiệu lực
   │                       → Tự phân loại tầng Cao xong (file này). Chờ cổng KH&CN
   │
   ├─ 02/08/2026 [~3 tháng nữa] EU AI Act high-risk hiệu lực đầy đủ
   │                       → KHÔNG ảnh hưởng GradeAI (chưa có user EU)
   │                       → Re-check trước khi onboard trường có HS EU citizen
   │
   └─ 01/03/2027 [~10 tháng nữa] Hết ân hạn 12 tháng cho non-health/edu/finance
                            → GradeAI là edu → có ân hạn 18 tháng (đến 01/09/2027)
                            → Tận dụng để build compliance đầy đủ
```

### Checklist note vào Notion

- [x] 01/01/2026 — PDPL hiệu lực (đã qua) — **Đang vi phạm nếu chưa nộp DPIA → ưu tiên #1 tuần này**
- [x] 01/03/2026 — Luật AI VN hiệu lực (đã qua) — **Phân loại Cao tự nguyện, chờ cổng KH&CN mở để đăng ký**
- [ ] 02/08/2026 — EU AI Act high-risk (3 tháng nữa) — **N/A nhưng watchpoint cho B2B trường quốc tế**
- [ ] **01/09/2027** — Hết ân hạn 18 tháng cho lĩnh vực giáo dục → **mọi nghĩa vụ tầng Cao phải done trước**
- [ ] 01/03/2027 — Hết ân hạn 12 tháng cho non-edu (không áp dụng GradeAI)

---

## Tổng kết Workshop 2

| Câu hỏi | Trả lời ngắn | Luật áp dụng |
|---------|--------------|--------------|
| 1. User EU? | NO (0 user EU, không plan 12 tháng tới) | EU AI Act = N/A, GDPR = N/A |
| 2. Dữ liệu VN? | YES (100% data flow ra USA) | **PDPL Điều 8 + Điều 30 + DPIA + CTIA** |
| 3. Tầng rủi ro AI VN? | **CAO** (giáo dục + đối tượng chưa thành niên) | Luật AI VN Điều 9 + 7 nghĩa vụ tầng Cao |

### 3 việc cần làm tuần này (xếp theo độ rủi ro)

1. 🔴 **Nộp DPIA cho dữ liệu bài làm học sinh** — đang quá hạn 60 ngày nếu pilot Q1 đã chạy
2. 🔴 **Audit data minimization** — strip tên học sinh trước khi gửi Claude/Google (quick win)
3. 🟠 **Verify đại diện pháp lý VN** của Anthropic & Google Cloud — nếu không có, có thể vi phạm Điều 9 tầng Cao

---

## Câu hỏi mở (cần luật sư xác nhận)

1. Học sinh THPT (15-18 tuổi) trong PDPL có được coi là "chưa thành niên" cần consent của phụ huynh, hay chỉ <16? Định nghĩa của Việt Nam khác EU.
2. CTIA cho việc dùng Claude API qua Anthropic Teams (SOC 2 Type II) có cần submit riêng hay được miễn nếu vendor đã có đánh giá quốc tế tương đương?
3. Phân loại "Cao" tự nguyện có rủi ro bị "khóa cứng" khi pivot xuống Plan B của R2 không, hay có thể re-classify khi product evolve?
