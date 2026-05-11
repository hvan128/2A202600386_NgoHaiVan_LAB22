# Marketing Claims Audit — GradeAI

**Startup:** GradeAI — AI Agent chấm bài tự luận Ngữ Văn THPT
**Founder:** Ngô Hải Văn — 2A202600386
**Ngày rà soát:** 11/05/2026
**Người rà soát:** Ngô Hải Văn (Founder/CPO)
**Nguồn tài liệu rà soát:**
- `Lab19/pitch-memo.md` (Investor One-Pager)
- `Lab19/twitter-pitch.md` (Twitter pitch + 60s elevator)
- `Lab19/early-adopter-strategy.md` (Champion-led narrative cho GV)
- `Lab17/prd.md` (PRD chính thức)

---

## 1. Pattern Kera ánh xạ vào GradeAI

| Pattern Kera | Pattern GradeAI tương ứng |
|--------------|---------------------------|
| "1 viên kẹo = 1 đĩa rau" (claim không evidence) | "Nhanh hơn 3×" (claim chưa A/B test 200 GV) |
| 28% chất xơ → thực tế 0.935% | "80% retention" → sample chỉ 50 GV pilot, có thể chưa qua 6-8 tuần |
| KOL livestream lặp lại claim | Pitch deck + Twitter + landing page lặp lại "12h tiết kiệm" |
| 56,385 KH bị lừa, 12.4 tỷ lợi nhuận | Nếu launch 2,393 GV @ 200K/tháng = ~478M/tháng → **vượt ngưỡng 50 triệu Khoản 2 Điều 198** |

---

## 2. Bảng claim audit chi tiết

| # | Câu gốc | Vị trí | Mức | Evidence hiện có | Honest version | Action |
|---|---------|--------|-----|------------------|----------------|--------|
| 1 | "chấm 60–120 bài tự luận **nhanh 3×**" | pitch-memo.md TLDR + Twitter pitch | **C** | Pilot 50 GV nhưng không A/B test có control group; không đo cùng bài 2 nhóm | "Trong pilot 50 GV (3 trường tư), trung bình mỗi bài giảm từ 15-20 phút xuống 5-7 phút khi GV chấp nhận ≥75% gợi ý AI. Cá nhân GV có thể nhanh hơn hoặc chậm hơn tùy độ phức tạp bài." | **Fix tuần này** — sửa landing hero + pitch |
| 2 | "Pilot 50 GV đạt 80% retention" | pitch-memo Traction + Twitter pitch | **B** | Đúng số liệu 50 GV nhưng "đợt tiếp theo" chưa rõ định nghĩa cohort + thời gian quan sát có thể < 6-8 tuần Lab 17 đề ra | "Pilot 50 GV (3 trường THPT tư thục, Q1/2026): 40/50 GV (80%) đăng nhập trở lại ít nhất 1 lần trong vòng 4 tuần sau đợt kiểm tra đầu. Retention đợt kiểm tra tiếp theo (chu kỳ 6-8 tuần) đang đo lường." | **Fix tuần này** — thêm footnote định nghĩa |
| 3 | "Pilot 50 GV: tiết kiệm 12h/đợt" | Twitter pitch + pitch-memo | **B** | 12h là trung bình self-report của GV pilot — chưa có time-tracking objective | "12 giờ/đợt là số trung bình GV tự báo cáo trong khảo sát sau pilot (n=42 trả lời). Chưa có time-tracking client-side để verify objective." | Sửa trong 2 tuần — thêm methodology footnote |
| 4 | "**LTV/CAC 4.17** — VC gold standard" | pitch-memo Unit Economics + Twitter | **B** | Đúng theo financial model Day 18 nhưng dựa trên ARPU giả định 200K không đến từ paying customer mà từ pilot free | "Mô hình tài chính ước tính LTV/CAC 4.17 với ARPU mục tiêu 200K VND/tháng. **Hiện chưa có customer trả phí** — pilot 50 GV đang dùng free. Số 4.17 là projection, không phải actual." | **Fix ngay** — thêm "projected" disclaimer |
| 5 | "Payback 2.4 tháng" | pitch-memo + Twitter | **B** | Cùng vấn đề như #4: projected, chưa có paying customer | "Projected payback 2.4 tháng dựa trên CAC giả định 300K. Sẽ validate khi có ≥100 GV trả phí." | Fix cùng claim #4 |
| 6 | "IRR 48% \| NPV +246M" | pitch-memo Unit Economics | **A** | Financial model Day 18 có công thức rõ + 3 scenario | OK với điều kiện kẹp file Excel + state là "projected base scenario" | Giữ — clarify "Base scenario projection" |
| 7 | "Cô Lan — GV Văn 15 năm THPT Lê Hồng Phong — dùng GradeAI 3 tháng. Chỉ chỉnh sửa 20% nhận xét AI" | early-adopter-strategy Archetype 1 | **C** 🔴 | **Cô Lan không có thật trong list 50 GV pilot.** Đây là persona ví dụ trong narrative tham khảo — nhưng đã viết như testimonial thật. Nếu paste vào landing page = pattern Kera "kịch bản giới thiệu" | Hoặc (a) xóa khỏi mọi materials chia sẻ ngoài + chỉ giữ trong internal narrative doc với label "PERSONA-EXAMPLE", hoặc (b) tìm GV thật ký consent + ghi rõ tên trường nếu họ đồng ý | **Fix NGAY** — Đây là claim nguy hiểm nhất, hammer của Điều 198 |
| 8 | "Thầy Minh — THPT Chu Văn An — trước đây mất 28 giờ. Sau 1 tháng còn 16 giờ. Thứ Sáu đó thầy ngủ đủ giấc lần đầu tiên" | early-adopter-strategy Archetype 2 | **C** 🔴 | Cùng vấn đề như #7 — persona ví dụ, chưa verify | Cùng action #7 | **Fix NGAY** |
| 9 | "Cô Hương — GV Văn 8 năm — sau 6 tháng dùng GradeAI, được BGH giao thêm phụ trách tổ bộ môn" | early-adopter-strategy Archetype 3 | **C** 🔴 | Persona — và GradeAI chưa hoạt động đủ 6 tháng để có testimonial này | Cùng action #7 | **Fix NGAY** |
| 10 | "GV chỉ chỉnh sửa < 25% nhận xét AI gợi ý" | pitch-memo Traction | **B** | Có log Helicone đo edit rate nhưng cần verify methodology: edit là gì? <25% character diff? <25% câu thay đổi? | "Trong pilot, trung bình GV chỉnh sửa ~22% nội dung gợi ý AI tính theo character diff (mẫu 1,247 bài đã chấm, Q1/2026)." | Sửa trong 2 tuần — thêm methodology |
| 11 | ">40% trả lời 'rất thất vọng' nếu GradeAI biến mất" (Sean Ellis) | pitch-memo Traction | **B** | Đúng nếu khảo sát đã chạy. Cần lưu raw response. | "Khảo sát Sean Ellis sau pilot Q1/2026 (n=__ trả lời/50): __% trả lời 'rất thất vọng'." (Điền số thật) | Verify đúng n và % thực tế |
| 12 | "Domain-data flywheel: OpenAI **không thể copy trong 6–12 tháng**" | Twitter pitch Lý do 2 | **C** | Claim cạnh tranh — không có evidence. OpenAI có thể partner với một trường VN bất kỳ lúc nào. | "Để build moat dữ liệu rubric VN tương đương, đối thủ cần partnership với mạng lưới trường THPT VN và thời gian thu thập feedback từ GV. Khoảng thời gian này chưa được kiểm chứng cụ thể là 6 hay 12 tháng." | Sửa tuần này — claim cạnh tranh thường được VC ignore nhưng nếu landing page có thì rủi ro |
| 13 | "AI hỗ trợ, không thay thế" | pitch-memo Solution | **A** | Đúng theo MVP Boundary Lab 17 + Rules/Rails/Ritual Lab 21 | OK — giữ nguyên | Giữ |
| 14 | "AI hiểu được 75% câu hỏi tiếng Việt phổ thông" (giả định nếu có dùng) | Chưa thấy claim này — preempt check | **C** nếu xuất hiện | Không có benchmark chính thức nào đo "% câu hỏi phổ thông" | Tránh dùng kiểu phần trăm chung chung | Đảm bảo không xuất hiện trong copy mới |
| 15 | "TAM ~8B VND/năm (Base)" | pitch-memo Market | **B** | Tính từ 40K GV × 200K × 12 — đúng phép tính nhưng giả định 100% TAM = SAM | "TAM theoretical: 40,000 GV Ngữ Văn THPT × 200K VND/tháng = 8B/năm. Đây là ceiling lý thuyết, **không phải SAM** — SAM thực tế phụ thuộc rate adoption AI trong GV VN (chưa đo)." | Sửa label TAM vs SAM rõ ràng |

---

## 3. Thống kê

- **Tổng số claim rà soát:** 15
- **Mức A (chứng minh được):** 2 (claim #6 IRR/NPV, #13 "AI hỗ trợ không thay thế")
- **Mức B (cần thêm methodology/footnote):** 7 (#2, #3, #4, #5, #10, #11, #15)
- **Mức C (thổi phồng — vùng Điều 198):** 6 (#1, #7, #8, #9, #12, và #14 preempt)
- **🔴 Critical (persona fake → có thể bị xếp pattern Kera):** 3 (#7, #8, #9)

---

## 4. TOP 3 priority sửa ngay (trong 48h)

### 🔴 Priority 1 — Xóa/Thay thế 3 testimonial persona (Cô Lan, Thầy Minh, Cô Hương)

**Vì sao nguy hiểm nhất:** Pattern khớp 100% với cáo trạng Kera. Cụm "biết rõ là không biết" áp dụng:
- "Biết rõ" = founder biết Cô Lan/Thầy Minh/Cô Hương là persona ví dụ, không phải GV thật
- "Là không biết" = nếu viết như testimonial thật mà không kiểm tra ai trong 50 pilot là người tên Lan/Minh/Hương ở đúng trường
- → Đủ cấu thành Điều 198 nếu paste lên landing page và có 1 GV mua dựa vào đó

**Action 48h:**
1. Audit toàn bộ `early-adopter-strategy.md` — đổi tên thành "PERSONA EXAMPLES (internal use only — DO NOT publish)"
2. Mọi materials public-facing (landing, pitch deck, Twitter thread) phải xóa hoặc thay bằng GV pilot thật ĐÃ KÝ CONSENT bằng văn bản
3. Build template `consent_testimonial.md` cho GV pilot: tên + trường + nội dung họ đồng ý cho dùng + chữ ký + ngày

### 🔴 Priority 2 — Sửa "nhanh 3×" trên landing page + pitch hero

**Vì sao:** Đây là claim quantitative gốc, được lặp lại 5+ lần trong tất cả materials (Twitter pitch, pitch-memo TLDR, slide 1, hook 60s). Một con số sai = một claim sai nhân lên 5 lần.

**Action 48h:**
- Mọi nơi "nhanh 3×" → đổi thành "trung bình 2-3× nhanh hơn theo pilot 50 GV (mỗi bài từ 15-20 phút xuống 5-7 phút)" + footnote `[1]` link đến methodology

### 🔴 Priority 3 — Thêm "projected" disclaimer cho LTV/CAC 4.17, Payback 2.4, IRR 48%

**Vì sao:** Đây là 3 số "VC gold standard" đẹp được nhấn mạnh trong investor pitch. Nếu một VC vào, ký term sheet, sau đó phát hiện 3 số này dựa trên 0 paying customer → có rủi ro tranh chấp + danh tiếng (chưa nói tới hình sự).

**Action 48h:**
- Thêm header: "**Projected base scenario** — model assumes 200K ARPU; current 50 GV pilot dùng free. Numbers will be validated when 100+ GV trả phí."
- Áp dụng cho mọi tài liệu investor

---

## 5. Câu kết Workshop 1

Sau khi sửa Mức C, **landing page có còn convert không?**

> Có. Vì "trung bình 2-3× nhanh hơn, GV pilot tiết kiệm 12h/đợt" vẫn là proposition value mạnh — và đáng tin hơn "3×" thổi phồng. GV Việt Nam đa nghi với marketing hype; honest version thực ra **tăng** trust với target user.

> Vấn đề không phải honest version — vấn đề là **kỷ luật founder không cho phép copywriter tạo claim không có evidence**. Đây là sự khác biệt giữa GradeAI và CER Group tháng 11/2024.

---

## 6. Câu hỏi mở (cần luật sư xác nhận)

1. Persona "Cô Lan/Thầy Minh/Cô Hương" trong **internal narrative doc** (không paste lên materials public) có cấu thành tội Điều 198 không, hay phải đợi tới khi paste lên landing/livestream?
2. "Projected base scenario" disclaimer có đủ để miễn trừ trách nhiệm Điều 198 khi pitch VC không, hay cần explicit waiver trong term sheet?
3. Khi pilot 50 GV chuyển sang paid, retention 80% có cần re-measure trên paying cohort không trước khi publish lại?
