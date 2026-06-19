---
artifact: Lab 17 — Cheap Hypothesis Tests
project: AI20K-170 v2 — Synthetic-to-Real YOLO Dataset Pipeline
date: 2026-06-19
companion: worksheet/02-jtbd-project-analysis.md
---

# Lab 17 — 3 Cách Rẻ Hơn để Test Hypothesis

---

## Bước 0 — JTBD Checkpoint

> Tóm tắt nhanh trước khi vào hypothesis. Chi tiết đầy đủ ở [worksheet/02-jtbd-project-analysis.md](./worksheet/02-jtbd-project-analysis.md).

| Câu hỏi | Trả lời |
|---------|---------|
| **Core JTBD hiện tại là gì?** | Có được dataset object detection đủ đa dạng và đủ tin cậy về label để detector chạy đúng trên camera thật — mà không mất nhiều ngày gán nhãn thủ công mỗi lần đổi vật thể hoặc scene |
| **Current workflow hiện tại là gì?** | Define → Locate → **Prepare** → **Confirm** → Execute → Monitor → Modify → Conclude |
| **Pain step đau nhất là gì?** | **Prepare** (chụp ảnh thật + gán nhãn thủ công: 2–5 ngày/object) và **Confirm** (không có automated QA — phải visual inspect từng ảnh) |
| **AI leverage point nằm ở bước nào?** | Prepare + Confirm: generative realism (SD1.5/ControlNet/Qwen-Image-Edit tùy cost-quality trade-off) → tạo ảnh gần-thật từ sim; Grounding DINO QA gate → verify label tự động sau mỗi realism pass |
| **Assumption nguy hiểm nhất trước khi vào hypothesis?** | **A3** — Perception Engineer có thực sự lặp lại vòng tạo dataset đủ thường xuyên không? Nếu sai, toàn bộ hypothesis sụp đổ |

---

## Hypothesis đang test

> Nếu chúng ta giúp Robotics Perception Engineer tạo dataset labeled tốt hơn ở bước **Prepare + Confirm** bằng generative realism linh hoạt + Grounding DINO QA gate tự động, thì họ sẽ chuyển từ chụp-label thủ công sang pipeline này — vì giảm từ 2–5 ngày xuống vài giờ với cost/ảnh thấp hơn human labeling, đồng thời có bằng chứng label quality thuyết phục reviewer.

## Cách team đang test hiện tại (expensive baseline)

- Chạy full pipeline trên RunPod: PyBullet → SD1.5 + ControlNet → DINO QA gate → YOLO train
- Benchmark mAP trên Golden Dataset (7 YCB objects, apple khả thi nhất với số liệu hiện có)
- Cost: GPU time + setup time + 1–2 ngày/iteration

---

## Prototype 1 — Fake Door (Landing Page)

**Status:** ✅ Đã có  
**Validates:** Demand có tồn tại không? Ai thực sự muốn cái này?

### Những gì cần track từ fake door hiện tại

- [ ] Số người click "join waitlist" / "request access"
- [ ] Use case họ mô tả khi điền form (object loại gì? camera gì? deadline pressure không?)
- [ ] Nguồn traffic: r/robotics, Discord, LinkedIn, hay organic?
- [ ] Drop-off rate: bao nhiêu người thấy trang vs bao nhiêu người điền form

### Câu hỏi cần thêm vào form (nếu chưa có)

```
1. Bạn đang build detector cho loại object nào?
2. Lần gần nhất bạn cần tạo/update dataset là khi nào, mất bao lâu?
3. Bạn đang dùng cách nào để tạo dataset hiện tại?
4. Nếu pipeline này tạo dataset trong 2 giờ thay vì 2–5 ngày, bạn sẵn sàng thử ngay không?
```

### Định nghĩa thành công

> **Signal:** ≥10 người điền form với use case cụ thể (không phải "interesting project")  
> **Fail signal:** 0–2 signups sau 1 tuần post → A3 sai, pain không đủ phổ biến

---

## Prototype 2 — Interview Script (5 phút)

**Status:** 🔲 Chưa làm  
**Validates:** A3 (frequency của pain) + A4 (trust vào automated QA)  
**Target:** 3–5 Robotics/CV Engineer thật — lab bạn bè, r/robotics, HuggingFace Discord

### Script phỏng vấn

**Mở đầu (30 giây):**
> "Tôi đang nghiên cứu workflow tạo dataset cho robot perception — không bán gì cả, chỉ muốn hiểu bạn đang làm thế nào. Được 5 phút không?"

**Câu hỏi (theo thứ tự này, không skip):**

| # | Câu hỏi | Mục tiêu |
|---|---------|---------|
| 1 | "Lần gần nhất bạn cần tạo hoặc update dataset cho object detection là khi nào?" | Xác nhận recency |
| 2 | "Mất bao lâu từ lúc bạn cần dataset đến lúc bắt đầu train được?" | Đo pain severity |
| 3 | "Bạn làm bằng cách nào — chụp ảnh thật, sim, hay cái gì khác?" | Xác nhận current alternative |
| 4 | "Bạn có phải làm lại quy trình này nhiều lần không — ví dụ khi đổi object hoặc background?" | Đo frequency (core của A3) |
| 5 | *(Cho xem IoU report mock bên dưới)* "Nếu hệ thống tự động tạo report này sau mỗi lần gen dataset, bạn có tin đủ để train thẳng không hay vẫn kiểm tra lại?" | Đo A4 |

**IoU Report Mock** (in ra hoặc share màn hình):
```
Dataset QA Report — apple_v2_batch01
────────────────────────────────────
Total generated : 312 images
Passed QA gate  : 265 images (85.0%)
Flagged/rejected:  47 images (15.1%)

IoU Distribution (passed):
  Mean IoU  : 0.91
  Min IoU   : 0.85
  Std dev   : 0.04

Rejection reasons:
  IoU < 0.70 (object deformed)  : 31
  Confidence < 0.60 (DINO miss) : 16

Recommendation: PASS — dataset ready for training
```

**Penutup:**
> "Nếu pipeline như vậy tồn tại — tạo dataset từ simulator trong 2 giờ, có report QA như này — bạn sẽ thử không?" → ghi lại phản ứng **trước khi** họ kịp lịch sự

### Ghi chú sau mỗi phỏng vấn

```
Người:
Ngày:
Q2 - Thời gian mất: 
Q4 - Có lặp lại không:
Q5 - Tin QA report không:
Quote đáng nhớ nhất:
```

### Định nghĩa thành công

> **Signal:** ≥3/5 người nói vòng retrain lặp lại, và ≥2/5 nói sẽ tin report mà không inspect lại  
> **Fail signal:** "Tôi chỉ setup dataset 1 lần rồi thôi" → A3 sai

---

## Prototype 3 — Wizard of Oz

**Status:** 🔲 Chưa làm  
**Validates:** A4 (trust trong thực tế dùng, không phải lý thuyết) + A1 (output có đủ tốt để engineer dùng không)  
**Target:** 1 engineer thật có nhu cầu thật — không cần nhiều, 1 người là đủ

### Cách hoạt động

Engineer **không biết** rằng output được làm thủ công. Họ tương tác như thể đang dùng một tool tự động.

### Checklist thực hiện

**Bước 1 — Tìm 1 engineer có nhu cầu thật**
- [ ] Post vào Discord robotics: "Ai đang cần dataset cho tabletop object detection? Tôi đang test tool mới, cho dùng thử miễn phí"
- [ ] Hoặc nhờ qua kết nối cá nhân (lab bạn bè, người quen trong ngành)
- [ ] Họ cần có object cụ thể, task cụ thể — không phải "thử cho vui"

**Bước 2 — Họ gửi yêu cầu (giả lập input của pipeline)**

Cho họ điền form đơn giản:
```
Object cần detect: ___________
Camera model: ___________
Background setup: ___________
Số lượng ảnh cần: ___________
Mục đích: (train / demo / benchmark)
```

**Bước 3 — Bạn làm thủ công (họ không biết)**

- [ ] Lấy ảnh sim từ PyBullet (hoặc từ batch apple đã có)
- [ ] Mở Stable Diffusion Web UI (Automatic1111 — miễn phí, local) → img2img với prompt describe background họ muốn
- [ ] Chọn tay ~15–20% ảnh để "reject" (giả lập DINO gate)
- [ ] Tạo QA report theo template ở Prototype 2
- [ ] Đóng gói thành YOLO folder structure chuẩn:
  ```
  dataset/
    images/train/  (ảnh gen_realism đã pass QA)
    labels/train/  (txt YOLO format)
    images/val/
    labels/val/
    QA_report.txt
  ```
- [ ] Giao trong 2–4 giờ (giả lập tốc độ pipeline)

**Bước 4 — Deliver và observe**

Tin nhắn giao hàng:
> "Pipeline xử lý xong rồi, đây là dataset + QA report. Bạn có thể train thẳng với folder này. Cho tôi biết kết quả nhé?"

**Quan sát hành vi (quan trọng nhất):**

| Họ làm gì? | Ý nghĩa |
|-----------|---------|
| Train thẳng, không hỏi gì | A4 ✅ — trust cao |
| Mở từng ảnh xem lại | A4 ❌ — trust chưa đủ, cần cải thiện QA report |
| Hỏi "QA report tính thế nào?" | A4 trung tính — cần giải thích thêm |
| "Lần sau dùng lại được không?" | Hypothesis ✅ — adoption behavior xuất hiện |
| Không train, để đó | A1 hoặc A3 ❌ — pain không đủ lớn hoặc object không phù hợp |

**Bước 5 — Hỏi sau 24–48 giờ**
> "Bạn đã train thử chưa? mAP ra sao? Có gì không ổn với dataset không?"

### Định nghĩa thành công

> **Signal:** Engineer train thẳng (không inspect lại toàn bộ) và mAP trên real camera test của họ ≥ baseline cũ  
> **Bonus signal:** Họ hỏi "tool này public chưa?" hoặc "lần sau tôi muốn dùng lại"  
> **Fail signal:** Họ inspect lại từng ảnh hoặc không train vì "không tin dataset"

---

## Tổng hợp

| Prototype | Status | Cost | Validates | Thời gian |
|-----------|--------|------|-----------|-----------|
| Fake Door | ✅ Đã có | $0 | Demand tồn tại | Ongoing — track metrics |
| Interview Script | 🔲 Làm ngay | $0 | A3, A4 (lý thuyết) | 3–4 giờ |
| Wizard of Oz | 🔲 Làm sau interview | $0 | A4 (hành vi thật), A1 | 4–6 giờ |

**Thứ tự ưu tiên:** Interview trước → nếu A3 xác nhận → Wizard of Oz → dùng kết quả để quyết định có tiếp tục optimize pipeline không.

---

## Bước 6 — Present Board (5 slides)

> Link present board / frame / file: *(điền sau khi tạo trên Figma / Miro / Google Slides)*

| Slide | Nội dung |
|-------|----------|
| 1 | **Hypothesis** — "Nếu chúng ta giúp Robotics Perception Engineer tạo dataset tốt hơn ở bước Prepare + Confirm bằng generative realism linh hoạt + DINO QA gate tự động, thì họ sẽ chuyển từ chụp-label thủ công sang pipeline này — vì giảm từ 2–5 ngày xuống vài giờ với bằng chứng label quality thuyết phục reviewer." |
| 2 | **Current approach** — Full pipeline trên RunPod: PyBullet → SD1.5 + ControlNet → DINO QA gate → YOLO train; cost: GPU time + 1–2 ngày/iteration |
| 3 | **Test A — Fake Door** (Landing Page): artifact = landing page + form signup đang có; validates demand; signal ≥10 signups với use case cụ thể |
| 4 | **Test B — Interview Script** (5 phút): artifact = IoU Report Mock + script 5 câu hỏi; validates A3 (frequency) + A4 (trust lý thuyết); signal ≥3/5 người xác nhận vòng lặp |
| 5 | **Test C — Wizard of Oz**: artifact = YOLO dataset folder + QA_report.txt làm thủ công; validates A4 (hành vi thật) + A1 (output quality); signal = engineer train thẳng không inspect lại |

**Bạn đã gom đủ 5 khối lên board chưa?** ☐ Rồi / ☐ Chưa  
**Ảnh / screen của board khi present:** *(đính kèm sau buổi học)*  
**Chỗ nào trên board đang tối nhất khi nhìn vào?** *(điền khi review lại)*

---

## Bước 7 — Present Cá Nhân (3–4 phút)

> Luồng gợi ý:

| Phần | Thời lượng gợi ý | Nội dung |
|------|-----------------|---------|
| 1 | 20–30s | JTBD checkpoint: job executor là ai, pain ở bước nào |
| 2 | 20–30s | Hypothesis là gì và vì sao chọn nó |
| 3 | 30–45s | Current approach hiện tại của dự án (expensive baseline) |
| 4 | 90s | Đi qua 3 cách test + cho xem artifact tương ứng |
| 5 | 30–45s | So sánh trade-off giữa 3 cách (nhanh nhất / validate sâu nhất / hành vi thật nhất) |
| 6 | 20–30s | Bạn muốn làm cái nào đầu tiên và vì sao |

**Chuẩn bị trước khi present:**
- [ ] Bạn đã gom link / frame / file lên board chưa?
- [ ] Bạn muốn lớp phản biện điều gì nhất?
- [ ] Nếu có 60 giây để chốt lại: bạn sẽ nói gì?

---

## Bước 8 — Ghi Lại Sau Present

> Điền sau buổi present. Để trống trước khi present.

| Câu hỏi | Điền sau present |
|---------|-----------------|
| Phản hồi quan trọng nhất từ nhận là gì? | |
| Trong 3 cách test, cách nào được nhận xét nhiều nhất? | |
| Bạn nhận ra cần chỉnh gì ở product / artifact? | |
| Điều bạn muốn giữ nguyên sau phản hồi? | |
| Bạn muốn làm gì tiếp theo sau buổi hôm nay? | |
