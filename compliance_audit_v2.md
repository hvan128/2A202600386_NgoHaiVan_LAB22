# AI Compliance Audit v2 — GradeAI

**Startup:** GradeAI — AI Agent chấm bài tự luận Ngữ Văn THPT
**Founder:** Ngô Hải Văn — 2A202600386
**Date:** 11/05/2026
**Audit method:** AI Compliance Officer prompt (handbook §8) + đối chiếu Workshop 1/2/3
**Số vi phạm tìm thấy:** **10 vi phạm** (đủ 4 loại theo yêu cầu)

---

## Cách audit này được build

1. Chạy prompt AI Compliance Officer (handbook §8) với input:
   - PRD Day 17 (`Lab17/prd.md`)
   - Marketing materials (`Lab19/pitch-memo.md`, `Lab19/twitter-pitch.md`, `Lab19/early-adopter-strategy.md`)
   - Tech stack & data flow (`Lab21/rules_rails_ritual.md`, `Lab21/risk_register_v2.md`)
2. Đối chiếu với output của Workshop 1, 2, 3 (3 file song song trong directory này)
3. Loại duplicate, merge insight, ưu tiên top 5 cho phần action plan

| Loại vi phạm | Workshop liên quan | # vi phạm tìm thấy |
|--------------|-------------------|---------------------|
| Marketing thổi phồng (kiểu Kera — Điều 198) | WS1 | **4** |
| Dữ liệu cá nhân (PDPL Điều 30) | WS2 | **3** |
| Phân loại rủi ro AI (Luật AI VN Điều 9) | WS2 | **1** |
| Vendor / payment (kiểu Pips — Điều 324) | WS3 | **2** |
| **TỔNG** | | **10** |

---

## VI PHẠM 1 — Testimonial persona giả "Cô Lan", "Thầy Minh", "Cô Hương"

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** **Điều 198 Khoản 2** (Lừa dối khách hàng) — thu lợi từ 50 triệu trở lên → tù 1-5 năm
- **Bằng chứng trong sản phẩm:** Trích nguyên văn từ `Lab19/early-adopter-strategy.md`:
  > *"Cô Lan — GV Văn 15 năm kinh nghiệm ở THPT Lê Hồng Phong — dùng GradeAI 3 tháng. Cô chỉ chỉnh sửa 20% nhận xét AI gợi ý."*
  > *"Thầy Minh — THPT Chu Văn An — trước đây mất 28 giờ mỗi đợt kiểm tra. Sau 1 tháng dùng GradeAI, còn 16 giờ. Thứ Sáu đó thầy ngủ đủ giấc lần đầu tiên trong học kỳ."*
  > *"Cô Hương — GV Văn 8 năm — sau 6 tháng dùng GradeAI, cô được BGH giao thêm phụ trách tổ bộ môn."*
- **Pattern khớp với:** **Vụ kẹo Kera 11/2025** — kịch bản livestream lặp claim không có evidence ("1 viên = 1 đĩa rau"). Cụm "biết rõ là không biết": founder BIẾT RÕ đây là persona ví dụ + LÀ KHÔNG BIẾT có GV thật tên Lan/Minh/Hương ở đúng trường + mục đích bán hàng = đủ 3 yếu tố.
- **Hành động sửa (founder làm trong 1 tuần):**
  1. Audit toàn bộ public-facing materials → xóa hoặc gắn label "PERSONA EXAMPLE (internal)"
  2. Soạn template `consent-form-testimonial.md` cho GV pilot ký bằng văn bản trước khi dùng tên thật
  3. Thay 3 persona bằng 3 GV pilot thật đã ký consent (sample tối thiểu — không quote số liệu chưa đo)
- **Deadline:** **48h** (ưu tiên #1 — không có grace period)

---

## VI PHẠM 2 — Claim "nhanh 3×" không có A/B test

- **Luật áp dụng:** BLHS Việt Nam
- **Điều:** **Điều 198 Khoản 1** (Lừa dối khách hàng — vi phạm cơ bản)
- **Bằng chứng:** Trích `Lab19/pitch-memo.md` TLDR:
  > *"GradeAI giúp giáo viên Ngữ Văn THPT Việt Nam chấm 60–120 bài tự luận **nhanh 3×** bằng AI gợi ý nhận xét theo rubric tiếng Việt."*

  Lặp lại 5+ lần trong Twitter pitch, pitch 60s, slide hero. Không có A/B test với control group, chỉ self-report của 50 GV pilot không có time-tracking objective.
- **Pattern khớp với:** **Kera** — claim quantitative "28%" thực tế 0.935%. Lặp lại 6 livestream = lặp lại trong 5 channels.
- **Hành động sửa:**
  1. Đổi mọi "nhanh 3×" → "trung bình 2-3× nhanh hơn theo pilot 50 GV (15-20 phút xuống 5-7 phút mỗi bài)" + footnote methodology
  2. Lên kế hoạch A/B test thực sự: 50 GV chia 2 nhóm (25 dùng AI, 25 control) chấm cùng tập bài → đo objective trong 1 tháng
  3. Update claim sau A/B test với con số đo được
- **Deadline:** **1 tuần** (sửa copy) + 6 tuần (A/B test)

---

## VI PHẠM 3 — Claim "LTV/CAC 4.17 — VC gold standard" khi chưa có paying customer

- **Luật áp dụng:** BLHS Việt Nam + Luật Chứng khoán (nếu IPO)
- **Điều:** **Điều 198** + có thể chạm Điều 209 (Cố ý công bố thông tin sai lệch) nếu pitch VC raise round
- **Bằng chứng:** Trích `Lab19/pitch-memo.md` Unit Economics:
  > *"**LTV / CAC: 4.17** | VC gold standard > 3 ✅"*
  > *"**CAC Payback: 2.4 tháng** | Target < 12 tháng ✅"*
  > *"**IRR (24 tháng): 48%** | WACC 20% ✅"*

  Toàn bộ 3 con số dựa trên ARPU giả định 200K VND/tháng. **Pilot 50 GV đang dùng free** (theo Lab19 early-adopter §Adoption Strategy: "Offer pilot miễn phí 1 học kỳ"). Không có 1 paying customer nào để validate.
- **Pattern khớp với:** **Kera** — bản tự công bố ghi 28.43% bột rau củ → thực tế 0.935%. Tương tự: model tài chính ghi LTV/CAC 4.17 → thực tế 0 paying customer = LTV/CAC chưa xác định.
- **Hành động sửa:**
  1. Thêm header "**Projected base scenario** — current 50 GV pilot dùng free, numbers will be validated when ≥100 GV paying"
  2. Thêm bảng compare Projected vs Validated (validated cột để trống — fill khi có paying)
  3. Khi pitch VC, **bằng miệng** nói rõ trạng thái pilot — không để VC tự suy diễn paid customers
- **Deadline:** **48h** (trước cuộc pitch tiếp theo)

---

## VI PHẠM 4 — Claim "Domain-data flywheel: OpenAI không thể copy trong 6–12 tháng"

- **Luật áp dụng:** BLHS Việt Nam + Luật Cạnh tranh
- **Điều:** **Điều 198** + Luật Cạnh tranh Điều 45 (Hành vi cạnh tranh không lành mạnh)
- **Bằng chứng:** Trích `Lab19/twitter-pitch.md` Minto Pyramid:
  > *"Domain-data flywheel: rubric THPT VN + chữ viết tay tiếng Việt = dữ liệu không thể crawl từ internet → OpenAI không thể copy trong 6–12 tháng."*
- **Pattern khớp với:** **Kera** — claim không có evidence cụ thể. OpenAI có thể partnership với 1 trường VN bất kỳ ngày mai. Con số "6-12 tháng" thuần ước đoán founder.
- **Hành động sửa:**
  1. Sửa thành: "Moat dữ liệu cần partnership với mạng lưới trường VN + thời gian thu thập feedback từ GV — khoảng thời gian này chưa được kiểm chứng cụ thể"
  2. Tránh nêu tên đối thủ trong claim cạnh tranh (rủi ro Luật Cạnh tranh)
- **Deadline:** **1 tuần**

---

## VI PHẠM 5 — Chuyển dữ liệu cá nhân học sinh ra nước ngoài không có CTIA

- **Luật áp dụng:** Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 (hiệu lực 01/01/2026)
- **Điều:** **Điều 8** (mua bán/chuyển trái phép → đến 10× khoản thu) + **Điều 30** (yêu cầu kiểm toán, security by design cho AI/big data)
- **Bằng chứng:** Trích `Lab21/rules_rails_ritual.md`:
  > *"Wrap Claude client qua Helicone proxy"* + Claude Sonnet API (Anthropic — USA)
  > *"OCR bài viết tay: Google Cloud Vision API"* (USA)

  Theo `territorial_scope.md` — **100% data flow của GradeAI đang chuyển ra USA** mà không có CTIA (Cross-border Transfer Impact Assessment) nộp Bộ Công an. Bài làm học sinh = personal data của người chưa thành niên = nhóm nhạy cảm cao.
- **Pattern khớp với:** **Vụ rò rỉ CIC 9/2025** — xử lý dữ liệu cá nhân thiếu kiểm soát. Pattern engineer paste data lên ChatGPT public là extreme case; chuyển qua API không có CTIA là vi phạm nhẹ hơn nhưng vẫn vi phạm.
- **Hành động sửa:**
  1. Soạn CTIA mô tả: data type, đích đến (Anthropic USA, Google USA), bảo đảm bảo vệ (SOC 2 Type II của Anthropic Teams), cơ chế khiếu nại
  2. Audit data minimization: replace tên học sinh bằng `<STUDENT_TOKEN>` trước khi gửi qua Claude API (giảm 80% rủi ro)
  3. Email luật sư PDPA VN review CTIA trước khi nộp
- **Deadline:** **30 ngày** (PDPL Điều 30 quy định DPIA 60 ngày; CTIA cùng timeline)

---

## VI PHẠM 6 — Chưa nộp DPIA cho dữ liệu bài làm học sinh

- **Luật áp dụng:** PDPL 91/2025/QH15
- **Điều:** **Điều 30 Khoản 5** (DPIA trong 60 ngày kể từ khi bắt đầu xử lý)
- **Bằng chứng:** Pilot 50 GV bắt đầu Q1/2026 (theo `Lab19/pitch-memo.md` Traction). PDPL hiệu lực 01/01/2026. Đến 11/05/2026 = **~130 ngày** kể từ khi đối tượng xử lý bắt đầu. **Vượt deadline 60 ngày khoảng 70 ngày**.
- **Pattern khớp với:** **Vụ rò rỉ CIC** — không có process kiểm soát data + không có audit trail. Pattern: dữ liệu được xử lý nhưng không có file chứng minh đã evaluate impact.
- **Hành động sửa:**
  1. Soạn DPIA template theo cấu trúc PDPL Điều 30: mục đích xử lý, loại data, thời gian lưu, biện pháp bảo vệ, đánh giá rủi ro
  2. Đặc biệt highlight **nhóm nhạy cảm: người chưa thành niên (học sinh THPT 15-18 tuổi)**
  3. Submit qua cổng Bộ Công an + lưu copy local + email confirm
- **Deadline:** **2 tuần** (đang quá hạn — phải hành động gấp)

---

## VI PHẠM 7 — Chưa có consent của phụ huynh/trường cho việc xử lý bài làm học sinh

- **Luật áp dụng:** PDPL 91/2025/QH15 + Nghị định 13/2023 (tiền thân)
- **Điều:** **Điều 17 PDPL** (consent rõ ràng, đầy đủ thông tin, có thể rút) + nguyên tắc consent của phụ huynh đối với người chưa thành niên
- **Bằng chứng:** `Lab21/risk_register_v2.md` R1 đã flag:
  > *"GradeAI thu thập và xử lý bài làm học sinh (tên, trường, nội dung) mà chưa có: (a) consent form từ nhà trường/phụ huynh, (b) Data Processing Agreement ký với trường."*

  Mitigation đề xuất chưa được implement.
- **Pattern khớp với:** **CIC** — thu thập dữ liệu 52 triệu khách hàng từ ngân hàng nhưng không kiểm soát chain of consent.
- **Hành động sửa:**
  1. Draft 1-trang DPA (Data Processing Agreement) ký với 3 trường pilot trước thứ Sáu tuần này
  2. Thêm consent checkbox bắt buộc khi GV onboarding: "Trường đã được phụ huynh đồng ý xử lý bài làm bằng AI"
  3. Onboarding flow hiển thị 1 màn hình rõ ràng: "Dữ liệu được gửi đến Anthropic (USA) + Google (USA) để xử lý — GV xác nhận đã có consent từ trường/phụ huynh"
- **Deadline:** **1 tuần** (trước onboarding GV mới tiếp theo)

---

## VI PHẠM 8 — Chưa tự phân loại tầng rủi ro AI + chưa thông báo Bộ KH&CN

- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15 (hiệu lực 01/03/2026)
- **Điều:** **Điều 9** (phân loại 3 tầng + nghĩa vụ thông báo)
- **Bằng chứng:** Theo `territorial_scope.md` § Câu 3 → GradeAI thuộc **Tầng CAO** (giáo dục + đối tượng chưa thành niên). Đến 11/05/2026 (>2 tháng sau ngày Luật AI hiệu lực), founder **chưa nộp thông báo Bộ KH&CN qua cổng AI quốc gia**.
- **Pattern khớp với:** Chưa có precedent cụ thể vì Luật AI vừa hiệu lực — nhưng pattern Kera "biết rõ là không biết" áp dụng: founder biết Luật hiệu lực + không biết cách phân loại = vẫn deploy → tăng nặng nếu sau này có incident.
- **Hành động sửa:**
  1. Tự phân loại Cao bằng `territorial_scope.md` (file này) → ký + lưu
  2. Theo dõi cổng AI quốc gia của Bộ KH&CN — nộp ngay khi cổng mở
  3. Build các nghĩa vụ tầng Cao: Conformity Assessment, lưu log đầy đủ, báo cáo sự cố template
- **Deadline:** **Trong tháng 5/2026** (giai đoạn ân hạn 18 tháng cho edu → 01/09/2027 deadline cứng)

---

## VI PHẠM 9 — Không có monitoring abuse → có thể bị áp Điều 324 nếu B2B customer dùng AI cho mục đích sai

- **Luật áp dụng:** BLHS Việt Nam
- **Điều:** **Điều 324 Khoản 1-3** (Rửa tiền / Đồng phạm)
- **Bằng chứng:** Theo Lab 21 `risk_register_v2.md`, GradeAI chưa có abuse monitoring. Khi launch B2B M18 cho trường tư thục, scenario rủi ro: 1 trường mua subscription → dùng AI để **tự động pump grades cho con cháu lãnh đạo** → kiểm tra sau bằng AI grading "khách quan" để có alibi. Nếu có report mà GradeAI tiếp tục process → **Pattern Shark Bình**.
- **Pattern khớp với:** **Mr Pips/Shark Bình 2/2026**. Cáo trạng: *"biết rõ các sàn... có dấu hiệu phạm tội... nhưng để hưởng lợi từ phí giao dịch... vẫn chỉ đạo tiếp tục vận hành."*
- **Hành động sửa:**
  1. Định nghĩa "abuse signal" rõ ràng (xem `document_trail.md` quick win #3): 1 GV chấm >200 bài/ngày, edit rate <5%, instruction injection, etc.
  2. Build abuse monitoring dashboard (Helicone filter) — review hằng tuần Friday 17:00
  3. Process chính thức: khi detect abuse → ngay lập tức block account + thông báo trường + log để có chứng cứ "đã thẩm định"
- **Deadline:** **Trước launch B2B (M18 → 11/2026)**

---

## VI PHẠM 10 — Vendor Anthropic & Google Cloud có thể chưa có đại diện pháp lý VN

- **Luật áp dụng:** Luật AI VN 134/2025/QH15
- **Điều:** **Điều 9** (vendor AI nước ngoài thuộc tầng Cao/Trung bình phải có đại diện pháp lý tại VN)
- **Bằng chứng:** GradeAI dùng Anthropic Claude Sonnet + Google Cloud Vision (cả 2 USA). Founder **chưa verify** 2 vendor này có đại diện pháp lý chính thức tại VN theo định nghĩa Luật AI VN. Nếu không có, founder phải:
  - Hoặc (a) chuyển sang vendor có đại diện VN (FPT.AI, Viettel AI, Zalo AI)
  - Hoặc (b) chấp nhận rủi ro tự bear toàn bộ trách nhiệm
- **Pattern khớp với:** **Pips pattern** — vendor risk. Khi có incident, "Anthropic làm sai" không phải lý do biện hộ — founder chịu trách nhiệm cuối.
- **Hành động sửa:**
  1. Email Anthropic Sales + Google Cloud VN — yêu cầu xác nhận đại diện pháp lý VN bằng văn bản
  2. Nếu không có → document rủi ro vào DPIA, signal cho user + investor
  3. Spike test 1 vendor VN làm backup OCR (đã có trong Risk Register V3 Lab 21 mitigation)
- **Deadline:** **2 tuần**

---

## TOP 5 vi phạm nghiêm trọng nhất — 3 hành động sửa mỗi cái

### 🔴 TOP 1 — Vi phạm 1: Testimonial persona giả

| Action | Chi tiết | Owner | Cost |
|--------|----------|-------|------|
| A1 | Audit + remove "Cô Lan/Thầy Minh/Cô Hương" khỏi mọi public materials trong 48h | Founder | $0 (2h) |
| A2 | Soạn `consent-form-testimonial.md` template — tên + trường + nội dung + chữ ký | Founder | $0 (1h) |
| A3 | Tìm 3 GV pilot thật + xin consent ký văn bản trước khi paste tên lên public | Founder | $0 (1 tuần outreach) |

### 🔴 TOP 2 — Vi phạm 3: LTV/CAC 4.17 không có paying customer

| Action | Chi tiết | Owner | Cost |
|--------|----------|-------|------|
| A1 | Thêm "Projected base scenario" disclaimer trên mọi tài liệu investor | Founder | $0 (1h) |
| A2 | Bảng Projected vs Validated với cột Validated để trống — fill khi paying | Founder | $0 (30 phút) |
| A3 | Trong pitch nói rõ "pilot 50 GV đang dùng free; LTV/CAC sẽ validate khi >100 paying" | Founder | $0 (script update) |

### 🔴 TOP 3 — Vi phạm 6: Chưa nộp DPIA (đang quá hạn 70 ngày)

| Action | Chi tiết | Owner | Cost |
|--------|----------|-------|------|
| A1 | Soạn DPIA draft theo template PDPL Điều 30 + highlight nhóm nhạy cảm chưa thành niên | Founder | $0 (4h) |
| A2 | Email luật sư PDPA VN review trong tuần | Founder | ~500K-1M VND |
| A3 | Submit qua cổng Bộ Công an + lưu copy + email confirm | Founder | $0 |

### 🔴 TOP 4 — Vi phạm 5: Chuyển dữ liệu ra USA không có CTIA

| Action | Chi tiết | Owner | Cost |
|--------|----------|-------|------|
| A1 | Implement data minimization: PII-strip bài làm trước khi gửi Claude API | CTO | 1-2 ngày dev |
| A2 | Soạn CTIA mô tả data flow + bảo đảm bảo vệ (Anthropic Teams SOC 2 Type II) | Founder | $0 (3h) |
| A3 | Submit CTIA cùng DPIA + email luật sư review | Founder | Cùng cost #3 |

### 🔴 TOP 5 — Vi phạm 7: Chưa có consent của trường/phụ huynh

| Action | Chi tiết | Owner | Cost |
|--------|----------|-------|------|
| A1 | Draft DPA 1-trang ký với 3 trường pilot trong tuần này | Founder | $0 (2h) |
| A2 | Add consent checkbox bắt buộc trong onboarding flow GV | CTO | 4h dev |
| A3 | Privacy screen rõ ràng: "Data → Anthropic USA + Google USA; GV xác nhận consent từ trường" | CTO + Founder | 2h |

---

## Tiêu chí đạt (theo handbook §7.4)

- [x] ✓ Có **≥7 vi phạm** (đủ 4 loại) → **10 vi phạm**, đủ Marketing(4)/Data(3)/AI tier(1)/Vendor(2)
- [x] ✓ Mỗi vi phạm có **Điều luật cụ thể** (không generic) → 198 K1/K2, 324 K1-3, PDPL Đ8/Đ17/Đ30, Luật AI Đ9
- [x] ✓ Mỗi vi phạm có **trích nguyên văn bằng chứng** từ tài liệu thực của GradeAI
- [x] ✓ Mỗi vi phạm có **vụ Việt Nam khớp pattern** (Kera/Pips/CIC)
- [x] ✓ **Top 5** có **3 hành động sửa** mỗi cái
- [x] ✓ Toàn bộ output **tiếng Việt** — sẵn sàng email luật sư đọc trực tiếp

---

## Đối chiếu với output Workshop 1/2/3

| Loại vi phạm | Workshop tìm | Audit này tìm | Bonus AI tìm thấy |
|--------------|--------------|---------------|---------------------|
| Marketing thổi phồng | WS1 tìm 6 claim Mức C | Audit cover 4 vi phạm chính | "Domain-data flywheel" claim cạnh tranh — WS1 đã flag #12, audit đẩy thành VP4 |
| Tầng rủi ro AI | WS2 phân Cao | VP8 confirm + add nghĩa vụ thông báo | Vendor đại diện VN — WS2 flag, audit đẩy thành VP10 |
| Vendor/payment | WS3 TOP 1 = Marketing Approval | VP9 (abuse monitoring) + VP10 (vendor) | WS3 chưa explicit VP10, audit add |
| Dữ liệu cá nhân | WS2 flag PDPL Đ30 | VP5/6/7 chi tiết hơn | VP7 (consent phụ huynh) — chỉ có trong Risk Register R1, WS2 không nêu rõ |

→ Audit AI tìm thấy **2 vi phạm bonus** không có trong 3 Workshop manual: VP9 (abuse monitoring → Pattern Pips) + VP10 (vendor đại diện VN → Luật AI Đ9).

---

## Câu hỏi mở cần luật sư xác nhận

1. Pilot dùng free có cấu thành "hoạt động bán hàng/dịch vụ" theo Điều 198 không, hay chỉ khi có paying customer? (Quan trọng để định ngày bắt đầu rủi ro tích lũy)
2. DPIA quá hạn 70 ngày có miễn truy cứu nếu nộp tự nguyện trước khi bị thanh tra không? Có cơ chế self-disclosure không?
3. "Đại diện pháp lý VN" của Anthropic định nghĩa thế nào — Anthropic Singapore office với rep cover VN có đủ không?
4. Học sinh THPT (15-18 tuổi) trong PDPL: tuổi "chưa thành niên" theo Luật Dân sự VN là <18 — vậy consent phụ huynh áp dụng cho **mọi** HS THPT, hay chỉ HS <16?
