# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Nguyễn Đình Nam · **MSSV:** 2A202603797 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-4o`, `MODEL_FAST=gpt-4o-mini`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
   - Trong `llm.py`, mọi hệ thống trong benchmark đều gọi chung hàm `chat()`, nên dùng chung client, chung model theo tier (`MODEL_STRONG` / `MODEL_FAST`) và chung `max_tokens`; chỉ phần *context* đưa vào LLM thay đổi (khi cache hit, hệ thống cũng cộng lại đúng số token và `sec` đã ghi nhận lần đầu để so sánh công bằng).
   - Mỗi thread dùng bộ đếm riêng `threading.local()` (`_local.usage`). Trong `imap()`, mỗi worker gọi `reset_usage()` trước khi chạy `fn(item)`, và trong khối `finally` lấy `child = reset_usage()` rồi cộng dồn vào bộ đếm `parent` của thread gọi thông qua `_merge(parent, child)` dưới `_lock`.
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
   - Header của mỗi file `data/raw/<slug>.md` gồm: `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (khi đọc lại bằng `read_page()` sẽ có thêm `slug`).
   - `prev` / `next` lưu slug trang trước/sau; trong đó `next` và `links` (các trang docs khác được liên kết từ `<main>`) được dùng ở **Part 3** (`tool_follow_links` trong `agentic_rag.py`) để lần theo các trang lân cận 1 hop.
   - `symbols` (danh sách API anchor dạng `Chart.expand`) là các entity mention xác định sẵn, được dùng ở **Part 5** để tạo các cạnh trong knowledge graph.
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?
   - Gồm 25 câu hỏi chia thành 6 loại: `single_hop` (13 câu: `q01`–`q05`, `q08`, `q12`, `q13`, `q15`, `q16`, `q19`, `q20`, `q22`), `multi_hop` (4 câu: `q06`, `q17`, `q18`, `q23`), `cross_component` (3 câu: `q09`, `q10`, `q14`), `aggregation` (2 câu: `q07`, `q21`), `unanswerable` (2 câu: `q24`, `q25`) và `conflict` (1 câu: `q11`).
   - Dự đoán flat RAG sẽ thua ở `multi_hop`, `cross_component` và `conflict` (vì cần gom đủ bằng chứng từ 2–3 trang khác nhau thay vì một lần top-k), cũng như `unanswerable` (`q24`, `q25`) nếu thiếu bước kiểm tra đủ ngữ cảnh để từ chối trả lời.

## 1. Khám phá corpus

Tổng số trang: **110**

| Section | Số trang |
|---|---|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41.246 ký tự) / `examples-teammessages` (105 ký tự) · Số cặp gần trùng (khác section, Jaccard ≥ 0.5): **15 cặp** (chủ yếu `timeline-js` ↔ `timeline-react`) · Top symbol: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.setProperties` (6), `Graph.neighbours` (6).

Nhận xét (2–4 câu): đặc điểm nào làm chunk-level retrieval khó?
Có 15 cặp trang gần trùng giữa `timeline-js` và `timeline-react` khiến top-k của bộ truy xuất dễ bị nhiễu bởi các chunk gần giống hệt nhau hoặc nhầm sang framework còn lại (như bài toán ở `q14`). Độ dài trang chênh lệch rất lớn — từ `examples-teammessages` (105 ký tự) đến `graph-nexus-timeline-js-api` (41.246 ký tự) — làm chunk cố định mất ngữ cảnh trên các trang API dài và vượt ngưỡng cắt khi đọc nguyên trang. Ngoài ra, các symbol cốt lõi như `Chart.load` (12 trang) hay `Chart.layout` (10 trang) xuất hiện rải rác ở nhiều trang khác nhau, khiến việc chỉ lấy vài chunk rời rạc dễ bỏ sót phần điều kiện hoặc mâu thuẫn nằm ở trang khác.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` | `graph-nexus-integrations-webgl` | True (1/1) | True (1/1) |
| `q02` | `graph-nexus-integrations-webgl` | True (1/1) | True (1/1) |
| `q03` | `graph-nexus-basics-layout-basics` | True (1/1) | True (1/1) |
| `q04` | `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | True (2/2) | True (2/2) |
| `q05` | `graph-nexus-features-self-links` | True (1/1) | True (1/1) |
| `q06` | `graph-nexus-features-self-links`, `graph-nexus-features-graph-centrality` | True (2/2) | True (2/2) |
| `q07` | `graph-nexus-features-graph-centrality` | True (1/1) | True (1/1) |
| `q08` | `graph-nexus-basics-map-mode` | True (1/1) | True (1/1) |
| `q09` | `graph-nexus-basics-map-mode`, `graph-nexus-basics-combos` | False (1/2) | False (1/2) |
| `q10` | `graph-nexus-features-3d-view`, `graph-nexus-basics-map-mode` | False (1/2) | False (1/2) |

Tổng đủ gold (top-6 trên `q01`–`q10`): `fixed` = **8/10**, `heading` = **8/10** (cả hai đều thiếu 1/2 trang gold ở 2 câu `cross_component` là `q09` và `q10`).

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?
- **Breadcrumb** (`"Page title > H2 > H3"` gắn ở đầu mỗi chunk trong `heading_chunks`): giúp từng chunk vẫn giữ ngữ cảnh về trang và mục cha khi tách rời khỏi toàn trang, đồng thời đưa các từ khóa ở tiêu đề/mục lục vào văn bản để BM25 khớp chính xác hơn khi thân section ngắn hoặc không lặp lại tên tính năng.
- **Tokenizer tách dấu `.` và `camelCase`** (trong `retriever.py`): vừa giữ nguyên token đầy đủ (như `graphnexus.webglsupport`), vừa tách thành từng phần (`graphnexus`, `webglsupport`) và tách tiếp theo `camelCase` (`graph`, `nexus`, `web`, `gl`, `support`), giúp BM25 khớp được cả truy vấn gọi đúng tên symbol API lẫn truy vấn mô tả bằng từ tự nhiên.

## 3. Agentic loop

| Câu | Số bước (`steps`) | Chuỗi `action(arg)` | Dừng vì |
|---|---|---|---|
| `"How do I check WebGL support?"` (`q01`, dừng ngay bước 1) | 1 | `answer()` | `sufficient=True` ngay ở bước 1 |
| `"Can I use the 3D view together with map mode?"` (`q10`) | 1 | `search(3D view and map mode compatibility)` | Hành động không thêm chunk mới (agent bị kẹt), `sufficient=False` |
| `"Are the Timeline 2.0 migration changes for the React component different from the plain JavaScript ones?"` (`q14`) | 2 | `search(Nexus Timeline 2.0 migration changes for React vs JavaScript)` → `answer()` | `sufficient=True` ở bước 2 |
| `"How much does a commercial Nexus license cost per developer seat?"` (`q24`, unanswerable) | 2 | `search(commercial Nexus license cost)` → `search(commercial Nexus license pricing)` | Hành động không thêm chunk mới (agent bị kẹt), `sufficient=False` nên từ chối trả lời |

*(Ghi chú: trên các câu đã chạy thử, model controller đều ưu tiên `search(...)` thay vì `follow_links(...)`.)*

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?
- Flat RAG chỉ gọi **1** lần LLM (`generate` với model `strong`).
- Agentic RAG gọi **1 + `steps`** lần LLM: mỗi bước lặp gọi thêm **1** lần `judge()` (model `fast`, `max_tokens=200`), sau đó mới gọi **1** lần `generate()` (model `strong`). Trung bình trên toàn bộ 25 câu trong benchmark (Mục 7): `agentic` gọi **2,3** lần LLM/câu (`1.917 / 92` tokens) so với `1,0` lần của `flat` (`1.005 / 60` tokens).

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn từ `data/wiki/_lint.md`):
  > `CONFLICT: "PDF export needs no dependency" [graph-nexus-features-pdf-export] vs "PDF export uses PDFKit and can also use SVG-to-PDFKit" [graph-nexus-integrations-third-party-libraries].`
  - Kết quả kiểm tra trên trang gốc: đúng với nội dung thực tế (trang `graph-nexus-features-pdf-export` ghi không có dependency, trong khi `graph-nexus-integrations-third-party-libraries` và `graph-nexus-about-security` ghi PDF export dùng `PDFKit` / `SVG-to-PDFKit`). Tổng cộng bước lint ghi nhận **12** dòng `CONFLICT` trên **22** chủ đề và **16** trang gần trùng.
- Chi phí index wiki (`out/index_costs.json`): **22** lời gọi, **70.330** token vào / **11.724** token ra (`98,4s`, `0,2579 USD` cho bước compile 22 bài wiki; lần chạy đầu tiên trước đó có enrich thêm 100 trang chưa cache là `122` lời gọi, `193.972` token vào / `31.930` token ra, `0,281 USD`).

## 5. Knowledge graph

Tổng đồ thị đầy đủ (110 trang, `1.032` triple lớp `llm` được lưu trong `out/triples.jsonl`): **1.121** node, **4.828** cạnh.

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Node: `Symbol` / `Page` / `Section` / `Object` | 266 / 110 / 11 / 11 | `deterministic` |
| Node: `Option` / `Feature` / `Value` / `Method` / `Component` / `Library` / `Mode` / `Event` | 203 / 173 / 97 / 93 / 56 / 54 / 27 / 20 | `llm` |
| Quan hệ: `MENTIONS` / `MEMBER_OF` / `LINKS_TO` / `IN_SECTION` / `NEXT` | 434 / 415 / 347 / 110 / 95 | `deterministic` |
| Quan hệ: `CONFIGURED_BY` / `PART_OF` / `REQUIRES` / `DEFAULT_IS` / `ALTERNATIVE_TO` / `INCOMPATIBLE_WITH` / `IGNORES` / `REPLACED_BY` | 354 / 335 / 123 / 102 / 51 / 37 / 16 / 14 | `llm` |
| Quan hệ: `MENTIONED_IN` / `RELATED` | 1.291 / 1.104 | `derived` |

- Tỉ lệ triple bị loại (đo trên 20 trang đầu gồm `136` triple thô, giữ lại `133`): sai ontology **1,5%** (2 triple), sai evidence **0,7%** (1 triple).
- 3 triple hữu ích nhất (từ `out/triples.jsonl`):
  1. `Custom shaped nodes -[CONFIGURED_BY]-> borderRadius` (`examples-advancednodestyles`: *"round one or more corners with borderRadius"*)
  2. `Multiple styled labels -[CONFIGURED_BY]-> t array` (`examples-advancednodestyles`: *"the t array adds several text and font icon labels"*)
  3. `Images -[CONFIGURED_BY]-> glyphs` (`examples-advancednodestyles`: *"add them as glyphs."*)
- 1 triple sai lọt qua bộ lọc, và vì sao lọt:
  - `Node source -[PART_OF]-> Advanced node styles` (`examples-advancednodestyles`, evidence: `"## Node source"`). Lọt qua vì `evidence_ok()` chỉ kiểm tra đoạn trích dài ≥ 8 ký tự có xuất hiện nguyên văn (hoặc trùng ≥ 70% từ) trong trang hay không, chứ không kiểm tra ngữ nghĩa xem `"## Node source"` có phải là một tính năng thực sự hay chỉ là tiêu đề mục code minh họa trên trang example.

## 6. GraphRAG

- `q11` (`"Does PDF export in Nexus require any third-party library?"`):
  - Subgraph của `graph_rag` có **243 node / 602 cạnh**; 6 trang lọt vào context là: `graph-nexus-features-pdf-export`, `graph-nexus-about-accessibility`, `site`, `graph-nexus-installing-using-graph-nexus-with-plain-javascript`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries`.
  - So với top-6 của `flat` (`graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-basics-architecture`, `graph-nexus`, `graph-nexus-features-chart-export`, `graph-nexus-features-pdf-export`): cả hai đều lấy được đủ 3 trang gold (`pdf-export`, `about-security`, `third-party-libraries`), nhưng `graph` vẫn chỉ khẳng định một phía (`PDFKit` và `SVG-to-PDFKit`) nên đạt `0.5` điểm.
- Bỏ hub cut-off (`HUB_DEGREE = 10**9`):
  - Subgraph phình to từ **243 node / 602 cạnh** lên **556 node / 2.029 cạnh** (tăng >2,2 lần số node và >3,3 lần số cạnh), nhưng danh sách 6 trang được chọn và câu trả lời cho `q11` vẫn giữ nguyên (không cải thiện chất lượng câu trả lời mà chỉ làm đồ thị lan quá rộng qua các node hub).

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md` (25 câu, generator = `gpt-4o`, judge = `gpt-4o`, giá ghi nhận: `strong 2 / 10`, `fast 0.1 / 0.5` USD / 1M tokens):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 30% | 0% | 1.42 | 1.0 | 52 / 82 | 0.0009 | 0 |
| flat | 92% | 93% | 1.25 | 1.0 | 1005 / 60 | 0.0026 | 0 |
| agentic | 94% | 92% | 2.80 | 2.3 | 1917 / 92 | 0.0022 | 0 |
| wiki | 50% | 86% | 1.04 | 1.0 | 1008 / 29 | 0.0023 | 0 |
| graph | 84% | 72% | 1.22 | 1.0 | 2589 / 49 | 0.0057 | 0 |
| hybrid | 90% | 98% | 1.32 | 1.0 | 2802 / 61 | 0.0062 | 0 |

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng):
   - **`agentic` thắng tổng thể (94%)** và dẫn đầu ở `multi_hop` (**100%**), `aggregation` (**100%**), `unanswerable` (**100%**): ví dụ ở `q07` (`aggregation`) và `q17` (`multi_hop`), `flat` chỉ đạt 0.5 nhưng `agentic` đạt 1.0 nhờ vòng lặp `judge` phát hiện phần còn thiếu và tìm bổ sung.
   - **`hybrid` thắng ở `single_hop` (100%)** (cũng đạt 100% ở `multi_hop` và `unanswerable`), nhờ kết hợp triple đồ thị và top-4 chunk BM25 giúp nâng `gold-page recall` lên cao nhất (**98%**), sửa được lỗi `0.5` của `flat` ở `q02` và `q17`.
   - **`flat` thắng ở `cross_component` (100%)** (`q09`, `q10`, `q14`), nơi `graph` và `hybrid` bị tụt điểm ở `q14` (`0.0`) hoặc `q09` (`hybrid` chỉ đạt `0.5`).
   - **`wiki` thắng duy nhất ở `conflict` (100%, `q11`)**, trong khi cả `flat`, `agentic`, `graph`, `hybrid` đều chỉ đạt `0.5` — nhờ bước compile đã đối chiếu chéo các trang và ghi nhận sẵn xung đột.
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai:
   - Recall có tương quan nhưng không giải thích hết accuracy. `wiki` có recall cao (**86%**) nhưng accuracy chỉ đạt **50%** (nhiều câu `recall=1.0` nhưng `score=0.0` như `q07`, `q08`, `q12`, `q14`, `q17`, `q19`, `q20`, `q21`) do quá trình tóm tắt làm rơi mất chi tiết cụ thể (tên hàm, ngoại lệ, tham số). Ngược lại, `graph` có recall thấp hơn (**72%**) nhưng accuracy đạt **84%** (như `q13`, `q20` đạt `1.0` dù `recall=0.0`) nhờ các triple súc tích chứa sẵn câu trả lời. Ngoài ra, `flat` ở `q11`, `q02`, `q07`, `q17` hay `hybrid` ở `q14` (`score=0.0`) đều đạt `recall=1.0` nhưng vẫn sai/thiếu do đoạn trích chưa trúng ý hoặc bị nhiễu trong context dài.
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả):
   - Lấy `flat` làm chuẩn (`0,0026 USD/câu`):
     - **`wiki`**: chi phí index `0,2579 USD` (bước compile), tiết kiệm mỗi câu `0,0026 - 0,0023 = 0,0003 USD/câu` $\Rightarrow$ điểm hoà vốn = `0,2579 / 0,0003` $\approx$ **860 câu hỏi** (chưa tính chi phí enrich ban đầu, và đánh đổi accuracy giảm từ 92% xuống 50%).
     - **`graph` và `hybrid`**: **không hoà vốn** vì ngoài chi phí index ban đầu (`0,8442 USD`), chi phí mỗi câu của `graph` (`0,0057 USD/câu`) và `hybrid` (`0,0062 USD/câu`) đều đắt hơn `flat` (`0,0026 USD/câu`) do context đầu vào lớn gấp ~2,6–2,8 lần (`2.589` và `2.802` tokens).
4. Kiểm tra tay 5 câu: đồng ý với judge **5/5** (đối chiếu từ `out/bench_results.jsonl`: `flat q02` = `0.5` vì thêm ý sai WebGL tự tắt; `agentic q09` = `0.5` vì thiếu ý combo không mở được trong map mode; `wiki q11` = `1.0` vì chỉ ra rõ mâu thuẫn; `graph q14` = `0.0` vì từ chối sai dù docs có nêu; `hybrid q17` = `1.0` vì đủ ý beta và rủi ro breaking changes). Thiên lệch có thể có khi judge cùng model (`gpt-4o`) với generator:
   - Dùng chung `gpt-4o` cho cả generator và judge có thể tạo thiên lệch tự ưu ái (*self-enhancement bias*) về cách diễn đạt, hoặc cùng bỏ sót một lỗi suy luận tinh vi nếu cả hai hiểu sai giống nhau. Tuy vậy ở câu `conflict` (`q11`), judge vẫn chấm chặt (`0.5`) khi hệ thống chỉ trả lời một phía.

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder):
- Cỡ mẫu nhỏ (**25 câu**, riêng `conflict` chỉ có `n=1`, `aggregation` `n=2`, `cross_component` `n=3`) và mỗi câu chỉ chạy **1 lần**, nên tỉ lệ phần trăm dễ biến động mạnh bởi 1 câu đơn lẻ. Giá token (`strong 2 / 10`, `fast 0.1 / 0.5`) lấy từ `PRICE_*` trong `.env` (cần xác nhận là giá thật hay placeholder), và chi phí của judge không được cộng vào bảng.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **`agentic`** (kèm heading chunking + BM25) vì đạt độ chính xác cao nhất (**94%** tổng thể và **100%** ở các câu `multi_hop`, `aggregation`, `unanswerable`), không tốn chi phí dựng chỉ mục trả trước như `wiki` (`0,2579 USD`) hay `graph` (`0,8442 USD`), thậm chí chi phí vận hành mỗi câu (`0,0022 USD`) còn thấp hơn cả `flat` (`0,0026 USD`) nhờ dùng model `fast` cho bước `judge`. Nhược điểm duy nhất là độ trễ cao hơn (`2,80s` so với `1,25s`), nên nếu hệ thống cần phản hồi thật nhanh cho câu hỏi đơn giản có thể dùng `flat` (`92%`, `1,25s`), và chỉ chạy thêm bước kiểm tra `wiki` định kỳ để phát hiện các trang tài liệu mâu thuẫn nhau như ở `q11`."*