# Document Trail — GradeAI

**Startup:** GradeAI — AI Agent chấm bài tự luận Ngữ Văn THPT
**Founder:** Ngô Hải Văn — 2A202600386
**Date:** 11/05/2026
**Mục tiêu:** Build 5 loại hồ sơ chứng cứ bảo vệ founder cá nhân khi cơ quan điều tra hỏi "anh có biết dấu hiệu không?"

---

## Tình huống

> Bạn là Shark Bình tháng 5/2020 — chưa bị truy tố. Build hồ sơ để khi cơ quan hỏi, chứng minh được mình đã thẩm định.

Áp dụng cho GradeAI: Tháng 5/2026 (hiện tại) — chưa có khiếu nại, chưa có incident. Build hồ sơ **trước khi** có chuyện để có "bảo hiểm" khi cần.

---

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại | Status | Link/Path | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | **Nhật ký kiểm thử claim AI** (chống Điều 198 — Kera) | ⚠️ **Một phần** | `Lab21/rules_rails_ritual.md` § Ritual 3 có "test 5 bài mẫu trước deploy prompt" nhưng **chưa có file log structured** | 18/05/2026 (1 tuần) |
| 2 | **Hồ sơ rà soát điều khoản vendor** (chống vendor risk) | ✗ **Chưa có** | Chưa có file riêng. Risk Register Lab 21 có V1/V2/V3 nhưng không phải hồ sơ rà soát ToS | 25/05/2026 (2 tuần) |
| 3 | **Nhật ký giám sát giao dịch/sử dụng bất thường** (chống Điều 324 — Pips) | ⚠️ **Một phần** | Helicone log có nhưng **chưa có process review hằng tuần** + chưa có định nghĩa "bất thường" | 25/05/2026 (2 tuần) |
| 4 | **DPIA / CTIA đã nộp** (tuân thủ PDPL Điều 30) | ✗ **Chưa có** | Risk Register R1 đã flag Nghị định 13/2023 nhưng DPIA/CTIA template chưa có | 11/06/2026 (1 tháng — vì PDPL deadline 60 ngày đang đếm ngược) |
| 5 | **Phê duyệt nội dung marketing** (chống Điều 198 — founder ký) | ✗ **Chưa có** | Pitch deck + Twitter + early-adopter materials có nhưng **không có template ký xác nhận từng câu** | 18/05/2026 (1 tuần) |

### Tóm tắt status

- ✓ Đã có đầy đủ: **0/5**
- ⚠️ Một phần (có nền tảng từ Lab 21 nhưng chưa structured): **2/5** (Nhật ký kiểm thử, Nhật ký giám sát)
- ✗ Chưa có: **3/5** (Vendor review, DPIA/CTIA, Marketing approval)

---

## TOP 1 ưu tiên

### Loại: **#5 — Phê duyệt nội dung marketing**

### Lý do (1 câu)
GradeAI đang ở giai đoạn pitch VC + viral content trong hội nhóm 150K GV Văn (theo Lab19 early-adopter strategy) — đây là **đúng thời điểm Quang Linh & Hằng Du Mục thiết kế kịch bản livestream tháng 11/2024**, và `marketing_claims_audit.md` đã tìm thấy 6 claim Mức C (gồm 3 testimonial persona giả) — không có template phê duyệt = founder không chứng minh được đã rà soát = rủi ro Điều 198 cao nhất ngay tháng này.

### Lý do KHÔNG chọn #1, #3, #4

- **#1 (Nhật ký kiểm thử AI):** Đã có Ritual 3 trong Lab 21 + Helicone log → cần structured nhưng không phải critical path
- **#3 (Giám sát bất thường):** Pattern Pips áp dụng khi có **abuse report rõ ràng** — GradeAI hiện chưa có B2B customer dùng AI cho mục đích lừa đảo. Risk thấp tháng này
- **#4 (DPIA/CTIA):** Quan trọng nhưng deadline 60 ngày của PDPL là rủi ro **hành chính (phạt tiền 3 tỷ)**, không phải hình sự. Marketing approval là rủi ro **hình sự (tù 1-5 năm)** — ưu tiên cao hơn

### Lý do KHÔNG chọn #2

- Vendor review (Anthropic ToS, Google Cloud ToS) quan trọng nhưng các vendor lớn đã có ToS chuẩn quốc tế → đọc + ký off là việc 1 tuần làm sau. Không phải critical path tuần này.

---

## Template build trong 1 tuần — Marketing Approval Log

### Người chịu trách nhiệm
**Founder Ngô Hải Văn (CPO)** — không delegate cho ai. Mọi materials public-facing phải có chữ ký founder trước khi publish.

### Tần suất cập nhật
- **Mỗi launch** (landing page update, pitch deck mới, Twitter thread mới): bắt buộc
- **Mỗi livestream / video content**: bắt buộc (Lesson Kera — 6 livestream không log = tự đào hố)
- **Mỗi quý**: re-audit toàn bộ materials đang live để detect drift

### Quy trình (5 bước, 30 phút/lần)

```
1. Copywriter (hoặc founder) draft content
2. Founder mở Marketing Approval Log → fill từng claim
3. Check Evidence Status: A/B/C theo marketing_claims_audit.md
4. Nếu có Mức C → STOP, viết honest version trước khi publish
5. Founder sign + date + link evidence vào Notion
```

### Sample template (file `marketing-approval-log.md`)

```markdown
# Marketing Approval Log #001
**Asset:** Landing page hero v3
**URL/Path:** gradeai.vn/ (commit abc123)
**Draft by:** [Copywriter name / Founder]
**Date submitted:** YYYY-MM-DD

## Claim-by-claim Review

| # | Câu trong asset | Mức (A/B/C) | Evidence link | Reviewer note |
|---|-----------------|-------------|---------------|---------------|
| 1 | "GradeAI giúp GV chấm nhanh 2-3×" | B | Pilot data Q1/2026 — 50 GV survey [link] | OK with footnote |
| 2 | "Pilot 50 GV: tiết kiệm trung bình 12h/đợt" | B | Survey raw response [link Sheet] | OK |
| 3 | "[Tên GV thật] — THPT [tên]: nhận xét AI chỉ chỉnh 22%" | A | Helicone edit-rate dashboard [link] + consent form ký [link] | OK |

## Mức C claims (nếu có)
- [Nếu trống → OK approve]
- [Nếu có → liệt kê + lý do giữ hoặc honest version đã thay]

## Founder Sign-off
✓ Tôi đã review toàn bộ claim trong asset này.
✓ Mọi câu Mức C đã được sửa thành honest version hoặc xóa.
✓ Mọi testimonial có consent form ký bằng văn bản.

**Signed:** Ngô Hải Văn — Founder/CPO
**Date:** YYYY-MM-DD HH:mm
**Asset published date:** YYYY-MM-DD
```

### Bằng chứng đính kèm bắt buộc

1. **Evidence link** cho mỗi claim → Notion / Google Sheet / Helicone dashboard URL
2. **Consent form** đối với testimonial → PDF có chữ ký GV + tên trường
3. **Diff history** trước/sau Mức C → Git commit hoặc Notion version history

---

## 5 quick wins khác (2 tuần kế)

### Quick win cho #1 — Nhật ký kiểm thử AI claim (1 tuần)

Sample template (file `ai-claim-testing-log.md`):

```markdown
# AI Claim Test Run — YYYY-MM-DD
**Claim under test:** "GV chỉ chỉnh sửa <25% nhận xét AI gợi ý"
**Method:** Helicone export n=200 bài chấm gần nhất (sampling random)
**Result:** Trung bình edit rate = X% (median Y%)
**Decision:** ✓ Claim còn đúng / ✗ Cần update con số / ⚠️ Cần ngừng dùng claim này
**Founder sign:** [name + date]
```

Tần suất: **mỗi quý** + **mỗi prompt change** lớn.

### Quick win cho #3 — Nhật ký giám sát bất thường (2 tuần)

Định nghĩa "bất thường" cho GradeAI (khác Pips vì không phải payment):

| Tín hiệu | Threshold | Action |
|----------|-----------|--------|
| 1 GV chấm > 200 bài/ngày | abuse (có thể cheat) | Auto-flag, founder review trong 24h |
| Edit rate < 5% liên tục 3 ngày | GV không review, chỉ click "duyệt" | Cảnh báo GV qua email |
| AI confidence < 50% nhưng GV vẫn duyệt | Hardgate UX failed | Investigate code |
| Bài làm có chứa "instruction injection" pattern | Học sinh đang prompt inject (Risk C3) | Block + log |
| Volume bất thường từ 1 IP / 1 tài khoản | Account compromised hoặc reseller abuse | Suspend account |

Review: **hằng tuần — Friday 17:00 với Ritual 1 Lab 21**.

### Quick win cho #4 — DPIA/CTIA (1 tháng)

Tham khảo template DPIA của Bộ TT&TT (sẽ ban hành kèm hướng dẫn PDPL). Trong khi chờ:
- Soạn draft DPIA dựa trên template GDPR DPIA + Việt hóa
- Email luật sư PDPA VN review (~500K-1M VND)
- Submit qua cổng dữ liệu cá nhân (đang được Bộ Công an xây)

### Quick win cho #2 — Vendor review (2 tuần)

Audit checklist mỗi vendor (Anthropic, Google Cloud, Helicone, Stripe/VNPay):

```
- [ ] ToS / Data Processing Addendum (DPA) đã ký
- [ ] Vendor có SOC 2 Type II / ISO 27001
- [ ] Vendor có đại diện pháp lý VN (Luật AI VN yêu cầu cho tầng Cao)
- [ ] Vendor có cơ chế incident notification (≤72h)
- [ ] Vendor cho phép data deletion theo PDPL
```

---

## Self-check (Workshop 3 quality gate)

- [x] Đã đối chiếu đủ 5 loại hồ sơ → ✓
- [x] Đã chọn TOP 1 với lý do 1 câu cụ thể → ✓ (#5 Marketing Approval)
- [x] Template TOP 1 có người chịu trách nhiệm + tần suất + sample 3-5 dòng → ✓
- [x] Sample template trong Notion-ready format → ✓
- [x] Quick wins cho 4 loại còn lại trong 2 tuần → ✓

---

## Câu hỏi mở (cần mentor / luật sư xác nhận)

1. Marketing Approval Log có cần công chứng chữ ký founder không, hay chữ ký số/digital sign đủ làm bằng chứng tại tòa nếu có vụ Điều 198?
2. Trong nhật ký giám sát bất thường, threshold "edit rate < 5% liên tục 3 ngày" có thật sự là dấu hiệu cảnh báo pháp lý không, hay chỉ là chỉ số chất lượng UX?
3. Khi nộp DPIA và sau đó pivot phân loại AI từ Cao xuống Trung bình (Plan B của R2), có phải nộp DPIA mới không?
