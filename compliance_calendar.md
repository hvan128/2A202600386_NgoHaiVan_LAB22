# Compliance Calendar — GradeAI

**Startup:** GradeAI — AI Agent chấm bài tự luận Ngữ Văn THPT
**Founder:** Ngô Hải Văn — 2A202600386
**Date:** 11/05/2026
**Format:** Markdown calendar — sẵn sàng paste vào Notion / convert sang .xlsx

> Lưu ý: Handbook §9 ghi `compliance_calendar.xlsx` là "(Cấp sẵn)". File này build phiên bản markdown của founder note với 4 mốc deadline + checklist 30 ngày sau Day 22, sẵn sàng để import sang Notion calendar hoặc convert XLSX khi cần.

---

## 1. 4 mốc deadline bắt buộc — luật áp dụng GradeAI

| # | Ngày | Luật / Sự kiện | Status | Trách nhiệm GradeAI |
|---|------|----------------|--------|---------------------|
| 1 | **01/01/2026** | PDPL 91/2025/QH15 hiệu lực | ✓ Đã qua | Nộp DPIA + CTIA + consent flow — **đang quá hạn 70 ngày** |
| 2 | **01/03/2026** | Luật AI VN 134/2025/QH15 hiệu lực | ✓ Đã qua | Tự phân loại tầng (đã làm trong `territorial_scope.md` = Cao) + chờ cổng AI quốc gia mở |
| 3 | **02/08/2026** | EU AI Act high-risk hiệu lực đầy đủ | ⏳ ~3 tháng nữa | N/A (không có user EU); re-check khi onboard trường quốc tế |
| 4 | **01/09/2027** | Hết ân hạn 18 tháng cho lĩnh vực giáo dục (PDPL + Luật AI) | ⏳ ~16 tháng nữa | Mọi nghĩa vụ tầng Cao phải done; DPO designated (hoặc DPO-as-a-Service) |

### Mốc phụ (theo dõi)

| Ngày | Sự kiện | Action |
|------|---------|--------|
| 11/06/2026 | Deadline nội bộ — nộp DPIA + CTIA (cho phép 30 ngày từ hôm nay) | Founder owner |
| 18/05/2026 | Deadline nội bộ — fix testimonial persona + LTV/CAC disclaimer | Founder owner (TOP 1, 2 của audit) |
| 01/03/2027 | Hết ân hạn 12 tháng cho non-health/edu/finance | N/A (GradeAI là edu) |

---

## 2. Lịch tháng 5 — 6 / 2026 (visual)

```
   MAY 2026                          JUN 2026
   Mo Tu We Th Fr Sa Su              Mo Tu We Th Fr Sa Su
                1  2  3              1  2  3  4  5  6  7
    4  5  6  7  8  9 10              8  9 10[11]12 13 14
   [11]12 13 14[15]16 17             15 16 17 18 19 20 21
   18 19 20 21[22]23 24              22 23 24 25 26 27 28
   25 26 27 28 29 30 31              29 30
                          ⤴
                  Hôm nay (11/05)

   Key dates:
   - 11/05 [TUẦN 1]: Audit fix — testimonial + claim 3x + LTV/CAC disclaimer
   - 15/05 (Fri): Friday 30' Risk Review (Lab 21 Ritual 1) — đầu tiên sau Day 22
   - 22/05 (Fri): Marketing Approval Log template done
   - 11/06: Deadline DPIA + CTIA submit
```

---

## 3. Checklist 30 ngày sau Day 22

### Tuần 1 (11/05 – 17/05/2026)

- [ ] **11/05** — Hoàn thành 5 file Day 22 + nộp lên hệ thống ✓ (DONE — 4 file md + calendar này)
- [ ] **11/05** — Note 4 mốc deadline vào Notion + Calendar cá nhân
- [ ] **12/05** — Chia sẻ `marketing_claims_audit.md` với copywriter (nếu có) + CTO
- [ ] **12/05** — 🔴 **Fix testimonial persona** Cô Lan/Thầy Minh/Cô Hương khỏi mọi public-facing
- [ ] **13/05** — 🔴 Sửa "nhanh 3×" → "2-3× nhanh hơn (15-20 phút → 5-7 phút) — pilot 50 GV"
- [ ] **13/05** — 🔴 Thêm "Projected base scenario" disclaimer cho LTV/CAC, Payback, IRR
- [ ] **15/05** (Fri 17:00) — Friday 30' Risk Review đầu tiên sau Day 22
- [ ] **17/05** — Email luật sư PDPA VN xin quote review DPIA + CTIA

### Tuần 2 (18/05 – 24/05/2026)

- [ ] **18/05** — Build template `marketing-approval-log.md` (theo `document_trail.md` TOP 1)
- [ ] **19/05** — Draft DPA 1-trang ký với 3 trường pilot
- [ ] **20/05** — Audit vendor: Email Anthropic + Google Cloud verify đại diện pháp lý VN
- [ ] **21/05** — Implement data minimization spike: PII-strip bài làm trước Claude API
- [ ] **22/05** — Update Privacy Policy theo PDPL (consent rõ ràng + thông tin đầy đủ)
- [ ] **22/05** (Fri) — Friday Risk Review + Customer Friday call 1 GV pilot

### Tuần 3 (25/05 – 31/05/2026)

- [ ] **25/05** — Build abuse monitoring dashboard (Helicone filter định nghĩa "bất thường")
- [ ] **26/05** — Phân loại tầng AI Cao (đã làm) + chuẩn bị submit khi cổng AI quốc gia mở
- [ ] **27/05** — Build template `ai-claim-testing-log.md` cho TOP 1 alternative (Nhật ký kiểm thử AI)
- [ ] **28/05** — Chạy lại AI Compliance Officer audit sau khi sửa Top 5 — verify đã giảm vi phạm
- [ ] **29/05** (Fri) — Risk Review + Customer Friday

### Tuần 4 (01/06 – 11/06/2026)

- [ ] **01/06** — Review toàn bộ với mentor + 1 advisor có background pháp lý
- [ ] **03/06** — Submit DPIA + CTIA draft cho luật sư review (sau khi quote OK)
- [ ] **05/06** (Fri) — Risk Review + sprint planning
- [ ] **08/06** — Lên kế hoạch xử lý 5 vi phạm còn lại (TOP 6-10 của audit)
- [ ] **10/06** — Đặt lịch Quarterly Compliance Review (Q3/2026 = tháng 8)
- [ ] **11/06** 🔴 — **HARD DEADLINE**: DPIA + CTIA submit cho Bộ Công an

---

## 4. Recurring rituals (lặp lại sau 30 ngày)

| Tần suất | Việc | Thời gian | Owner |
|----------|------|-----------|-------|
| Hằng tuần (Fri 17:00) | Friday 30' Risk Review (Lab 21 Ritual 1) — gồm review compliance dashboard | 30 phút | Founder |
| Hằng tuần (Fri) | Customer Friday call 1 GV pilot — hỏi pattern AI sai (Lab 21 Ritual 2) | 10 phút | Founder |
| Trước mỗi launch | Marketing Approval Log — founder ký từng claim (mới từ Day 22) | 30 phút | Founder |
| Mỗi quý | Quarterly Compliance Review — full audit 10 vi phạm | 4 giờ | Founder + advisor |
| Mỗi prompt change | Pre-launch review — test 5 bài mẫu (Lab 21 Ritual 3) | 1 giờ | Founder |
| Hằng quý | Re-test claim Mức B (12h tiết kiệm, 22% edit rate, 80% retention) | 2 giờ | Founder |

---

## 5. Quarterly checkpoints (12 tháng tới)

| Quý | Mốc | Focus | Output |
|-----|-----|-------|--------|
| Q2/2026 (5-7) | Build foundation | DPIA, CTIA, Marketing Log, Vendor audit | 5 file compliance live |
| Q3/2026 (8-10) | Watchpoint EU AI Act | 02/08 EU high-risk → re-check B2B trường quốc tế | EU scope confirm |
| Q4/2026 (11-1/27) | Pre-B2B launch (M18 = 11/2026) | Abuse monitoring, B2B DPA template | Sẵn sàng cho trường tư |
| Q1/2027 (2-4) | Mid-grace audit | 50% qua ân hạn — gap analysis | Roadmap còn 6 tháng |
| **Q3/2027 (8-9)** | 🔴 **Hard deadline 01/09/2027** | Hết ân hạn — mọi nghĩa vụ tầng Cao | Đăng ký xong cổng AI |

---

## 6. Hồ sơ tuân thủ toàn diện — 9 file (Day 21 + Day 22)

Khi gọi vốn 3-6 tháng tới, kẹp toàn bộ 9 file vào hồ sơ nhà đầu tư:

### Từ Day 21 (Phanh nội bộ)
1. `Lab21/risk_register_v2.md` — 12 risks merged manual + AI
2. `Lab21/rules_rails_ritual.md` — Rules/Rails/Ritual stack
3. `Lab21/incident_playbook.md` — Incident response playbook
4. `Lab21/Day21-AI-Product-Handbook.md` — Reference

### Từ Day 22 (Phanh ngoài — pháp luật) ⭐
5. `marketing_claims_audit.md` — 15 claim rà soát + 3 priority sửa 48h
6. `territorial_scope.md` — PDPL áp dụng + Luật AI VN tầng Cao + 4 deadlines
7. `document_trail.md` — 5 loại hồ sơ + TOP 1 Marketing Approval Log
8. `compliance_audit_v2.md` — 10 vi phạm + Top 5 với 3 hành động sửa mỗi cái
9. `compliance_calendar.md` — File này

→ Đây là tín hiệu raise quality cực mạnh — 95% startup VC gặp KHÔNG có bộ này.

---

## 7. Câu chốt cần nhớ

> *Quang Linh, Hằng Du Mục, Thùy Tiên, Shark Bình — không phải tội phạm chuyên nghiệp.*
> *Họ là founder/KOL Việt Nam đang ngồi tù hoặc bị truy tố.*
> *Khác biệt giữa họ và mình = 5 file vừa làm hôm nay.*

> *Phanh giữ bạn không đâm vào gốc cây. Giấy phép giữ bạn không vào đồn.*

---

## Câu hỏi mở (cần xác nhận sau)

1. Khi cổng AI quốc gia Bộ KH&CN chính thức mở — link / cơ chế nộp tầng Cao sẽ như thế nào? (đang theo dõi tin Bộ)
2. Quarterly Compliance Review có cần audit từ bên thứ ba (external) không, hay self-audit + advisor review đủ ở giai đoạn seed?
3. Nếu pivot M18 launch B2B trường tư thục → có nâng tầng phân loại lên "tầng Cao+" (giáo dục + B2B + decision support cho hiệu trưởng) không?
