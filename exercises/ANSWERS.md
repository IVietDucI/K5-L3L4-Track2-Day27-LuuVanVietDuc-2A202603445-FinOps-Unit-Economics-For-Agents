# Bài làm Ngày 27 · FinOps

Họ tên: Lưu Văn Việt Đức
Mã sinh viên: 2A202603445

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Chạy `cost_calculator.py` (request RAG Sonnet 5.5 không cache = `$0.0214`): cấu hình **B (Haiku 5.5)** tốn `$0.0005/call` vs **A (Sonnet 5.5)** `$0.0100/call`, tức B **rẻ hơn 20 lần per call**, nhưng tốn `$0.6486/resolved ticket` vs A `$0.1652/resolved ticket`, tức B **đắt hơn 3.93 lần per resolved ticket**. Term chiếm phần lớn nhất trong chi phí của B là **chi phí human escalation**: `$45.00 / $45.40 = 99.1%` tổng chi phí (30/100 ticket thất bại phải chuyển người xử lý với `$1.50/ticket`).
2. Giữ nguyên bộ tham số kịch bản `build_scenario` của `cost_calculator.py` (`n=100`: A có 92 resolved, 8 escalate, LLM + tool = `$3.00 + $0.20 = $3.20`; B có 70 resolved, 30 escalate, LLM + tool = `$0.20 + $0.20 = $0.40`) và chỉ thay `human_cost_usd` (`$1.50` ở câu 1) bằng ẩn $h$: tổng cost/resolved ticket của A là $(3.20 + 8h)/92$ và của B là $(0.40 + 30h)/70$. Giải $(3.20 + 8h)/92 = (0.40 + 30h)/70$ cho kết quả **$h \approx \$0.08509$/ticket** (`$0.0851`, khi đó cả hai cùng ở mức `$0.0422/resolved ticket`). Với mọi mức chi phí nhân sự thực tế cao hơn `$0.085/ticket`, A đều kinh tế hơn B.
3. Đo theo "requests served" hay "$/token" bỏ qua số vòng lặp (retry/tool call) của agent và đặc biệt là tỉ lệ giải quyết thành công cùng chi phí chuyển người xử lý. Dùng model rẻ per token có thể làm tụt resolution rate và tăng mạnh tổng chi phí thật trên mỗi nghiệp vụ hoàn thành.

## Bài 2 · Visibility & attribution

1. Theo `exercises/showback.md` (chỉ tính `prod`, tổng `$0.3237`, đã loại noise `dev`/`staging`): tenant đứng đầu là **`acme` (`$0.1320`, chiếm `40.8%`)**, sau đó là `lawfirm` (`$0.1160`, `35.8%`) và `startup_x` (`$0.0487`, `15.1%`). Nhóm `(untagged)` ở bảng tenant là **`$0.0270` (`8.3%`, từ `req-012`)** và tổng spend prod thiếu ít nhất 1 trong 3 tag bắt buộc là **`5.8%`** (`req-007` thiếu `user_id`, `req-008` thiếu `feature`). Phần `(untagged)` `$0.0270` thậm chí đủ lớn để đảo thứ hạng top 1 nếu toàn bộ thuộc về `lawfirm` (`$0.1160 + $0.0270 = $0.1430 > $0.1320`), làm giảm độ tin cậy khi trình CFO.
2. Luật ở gateway để đưa `untagged_share` về 0 mà không chặn nhầm request hợp lệ: **tự động enrich** `user_id`, `tenant`, `env` từ ngữ cảnh xác thực (API key/JWT/service account) và suy diễn `feature` từ route/endpoint tại gateway thay vì phụ thuộc client truyền tay; triển khai 2 giai đoạn **audit/warn -> enforce** (cảnh báo trước trên staging/canary rồi mới chặn `400` trên prod với request không có mapping hợp lệ).
3. Nên bắt đầu bằng **showback** vì hiện vẫn còn `8.3%` spend tenant `(untagged)` và `5.8%` thiếu tag bắt buộc — nếu chargeback ngay sẽ gây tranh cãi dữ liệu với các đội/khách hàng. Rủi ro của showback là thiếu áp lực ngân sách trực tiếp khiến các đội dễ xem xong rồi bỏ qua nếu không đi kèm ngưỡng cảnh báo và trách nhiệm tối ưu từ quản lý.

## Bài 3 · Routing & cascade theo Pareto

1. Chạy `cascade.py` trên 1.000 ticket giả lập (`human_cost_usd=0.0`, gate `90%`): baseline 100% Sonnet 5.5 đạt resolution `98.3%`, `$0.00819/resolved` (tổng `$8.0470`). Ngưỡng tối ưu được chọn là **`threshold = 0.6`** (escalate `17.4%`, resolution `90.5%`, `$0.00199/resolved`, tổng `$1.8048`), **tiết kiệm `75.6%` cost per resolved ticket** (và `77.6%` tổng LLM cost) so với gọi thẳng Sonnet 5.5.
2. Khi chạy lại với `human_cost_usd=1.5`: baseline 100% Sonnet 5.5 (`large_only`) tốn `$0.03413/resolved` (`98.3%`), còn cascade ở `0.6` nhảy lên `$0.15945/resolved`, `0.8` là `$0.04868`, `0.9` là `$0.03681`, `1.0` là `$0.03454`. Trong dải sweep, điểm rẻ nhất dịch lên **`threshold = 1.0`**, nhưng ở mức này **`escalation_rate = 100%`** — tức mọi ticket đều đẩy lên Sonnet 5.5 và thực chất bỏ qua tầng Haiku 5.5 (chỉ tốn thêm chi phí gọi thử Haiku ban đầu nên `$0.03454 > $0.03413`). Vì chi phí escalation `$1.50` lớn gấp ~180 lần 1 lần gọi Sonnet 5.5 (`~$0.008`), mỗi ticket Haiku trả lời sai gây thiệt hại nhân sự lớn hơn rất nhiều khoản tiết kiệm token, nên phương án tối ưu thực tế là **bỏ hẳn cascade và gọi thẳng Sonnet 5.5 (`large_only`, `$0.03413/resolved`)**.
3. Ở **`threshold = 1.0`** (`escalation_rate = 100%`), cascade tốn `$8.4493` (`$0.00860/resolved`), đắt hơn gọi thẳng Sonnet 5.5 `$8.0470` (`$0.00819/resolved`) đúng `+5.0%` (`$0.4023`). Nguyên nhân là cơ chế cascade luôn gọi Haiku 5.5 trước, rồi khi escalate phải gọi thêm Sonnet 5.5 nên mọi ticket bị escalate đều phải trả **cả hai lần call**.
4. Trước khi đưa ngưỡng vào production cần kiểm thêm: (a) đánh giá trên tập eval dữ liệu thật của production thay vì giả lập, (b) kiểm định **calibration** của điểm confidence để tránh vùng Haiku "tự tin sai", (c) đo **p95 latency & p95 TTFT** do ticket escalate chạy tuần tự 2 model, và (d) đưa qua **cut-validation gate** + rollout canary có cơ chế rollback.

## Bài 4 · Prompt caching

1. Chạy `caching.py` trên Sonnet 5.5 (`$0.02140/req` -> `$64,200/tháng` không cache; `$0.01004/req` -> `$30,120/tháng` ở hit rate `80%`): hit rate hoà vốn là **`20.8%` với TTL 5 phút** (`0.25 / 1.20`) và **`51.3%` với TTL 1 giờ** (`1.00 / 1.95`). Chỉ nên trả thêm cho TTL 1 giờ (write premium `2.0x` thay vì `1.25x`) khi khoảng cách giữa các request thường dài hơn 5 phút (làm TTL 5 phút liên tục hết hạn và hit rate thấp hơn `20.8%`), nhưng vẫn đủ đều trong cửa sổ 1 giờ để đạt hit rate vượt xa `51.3%` và tổng chi phí kỳ vọng thấp hơn TTL 5 phút.
2. Prefix cache chỉ khớp chuỗi token giống hệt nhau tính từ đầu prompt (`shared_prefix_tokens = 0` ngay khi segment đầu khác nhau). Đặt `order_id` biến thiên lên đầu làm mô phỏng tụt từ **9 hit / 1 miss (`90%`)** xuống **2 hit / 8 miss (`20%`, dưới mức hoà vốn `20.8%`)**: hầu như mỗi đơn mới đều miss, không được hưởng giá đọc rẻ (`0.05x`) mà còn phải trả thêm phí ghi cache `1.25x` trên toàn bộ prefix.
3. Sau khi cache ở mức hit `80%`, chi phí output (`500 × $10 / 1M = $0.00500`) chiếm **`49.8%`** (`$0.00500 / $0.01004`, gần một nửa) chi phí mỗi request. Đòn bẩy tiếp theo là tối ưu phía output và tầng model: rút gọn độ dài trả lời (structured output, giới hạn `max_tokens`, prompt ngắn gọn), dùng model cascade/routing sang model nhỏ cho câu dễ, hoặc dùng Batch API (`-50%`) cho tác vụ không đồng bộ.
4. (tuỳ chọn) Bỏ qua theo phạm vi 100% offline (không thực hiện thí nghiệm trên `llama.cpp`).

## Bài 5 · Semantic-cache trap

1. Chạy `trap.py` trên 16 cặp `data/near_miss.jsonl` ở ngưỡng **`0.85`**: có **8 hits nhưng tới 7 false hits -> false-hit rate = `88%`** (`7/8`), trong khi bật `entity_guard` giảm về **1 hit, 0 false hits**. Một false hit trả nhầm trạng thái đơn hàng, thông tin hoàn tiền hoặc mã giảm giá của khách/đơn khác -> sai nghiệp vụ trực tiếp, rò rỉ dữ liệu riêng tư và tăng khiếu nại.
2. Tăng ngưỡng lên **`0.95`** đưa false hits về `0`, nhưng đồng thời làm tổng số hits tụt về **`0/16` (`hit_rate = 0%`)** — mọi cặp paraphrase hợp lệ (cao nhất là `0.924`) đều miss. Khi đó cache không còn tiết kiệm được chi phí LLM mà vẫn tốn chi phí tạo embedding và tra cứu.
3. `entity_guard` hiện chỉ bắt token chứa chữ số (`#?\w*\d[\w-]*`), nên sẽ bỏ sót các khác biệt quan trọng không chứa số: từ phủ định (`"có"` vs `"không"`, `"đã"` vs `"chưa"`), tên sản phẩm/gói cước/địa danh bằng chữ (`"Hà Nội"` vs `"TP.HCM"`, `"Free"` vs `"Pro"`), thời gian viết bằng chữ (`"hôm nay"` vs `"chủ nhật"`), và ngữ cảnh tài khoản riêng theo từng người dùng.
4. (tuỳ chọn) Bỏ qua bước đo với Gemini API theo phạm vi 100% offline. Về bản chất, embedding ngữ nghĩa thật tăng điểm cho paraphrase nhưng đồng thời cũng cho điểm tương đồng rất cao với các cặp near-miss (cùng cấu trúc và ý định, chỉ khác mã số/entity), nên không tự triệt tiêu bẫy near-miss mà vẫn cần entity/scope guard hoặc chỉ áp semantic cache cho FAQ tĩnh.

## Bài 6 · Log sampling

1. Chạy `sampler.py` trên 5.000 trace giả lập (`50,000` log): giữ lại **`8,538` log (giảm `5.9x`)**, giữ **`98/98` log `ERROR` (`100%`)**, giảm chi phí từ **`$2.10/ngày` xuống `$0.36/ngày`** (mốc 1M log/ngày, 4 KB/log). Mức giảm `5.9x` thấp hơn "10–100×" trên slide vì tập dữ liệu giả lập có tỉ lệ trace ngoại lệ khá dày (~3% chậm >10s, ~1% cost >$1, ~5% WARN, ~2% ERROR -> ~10.6% trace bị giữ 100% cả 10 log, cộng thêm 10% INFO trên phần còn lại); trong production ổn định có tỉ lệ lỗi thấp hơn và tỉ lệ DEBUG lớn hơn, mức giảm mới đạt 10–100×.
2. Dùng chung một `bucket(trace_id)` đảm bảo **trace-consistent sampling**: mọi log của cùng một trace cùng được giữ hoặc cùng bị bỏ, giúp bảo toàn đủ ngữ cảnh chuỗi bước loop/tool call khi điều tra sự cố thay vì giữ các mảnh log rời rạc khi tung đồng xu riêng từng dòng.
3. Head sampling phải quyết định ngay đầu request khi chưa biết kết quả cuối, nên sẽ bỏ sót khoảng 90–99% các trace ban đầu bình thường nhưng về sau vượt `10s` (do tool chậm/nhiều vòng lặp), vượt `$1` (do retry/context phình to), hoặc chỉ phát sinh `ERROR` ở các bước cuối.
4. Để đội debug vẫn thấy pattern của request bình thường mà không vỡ ngân sách: (a) luôn giữ **metrics/counters có cấu trúc 100%** (latency, token, cost, tool count — rẻ hơn raw log nhiều lần), (b) dùng **stratified/quota sampling** giữ một lượng mẫu cố định mỗi giờ cho từng feature/model, và (c) hỗ trợ **dynamic sampling** tăng tạm tỉ lệ INFO/DEBUG theo `feature`/`user_id` trong cửa sổ thời gian giới hạn khi cần điều tra.

## Bài 7 · Cut-validation gate

Kết quả chạy `gate.py` trên 4 ứng viên (so với baseline 100% Sonnet 5.5: `eval=0.920`, `cost=$0.00819/resolved`; SLO: `min_eval=0.90`, `max_eval_drop=0.02`, `p95_latency<=4000ms`, `p95_ttft<=800ms`):

| Ứng viên | Eval | p95 Latency | p95 TTFT | Cost thay đổi | Kết quả (`exit`) | Lý do FAIL |
|---|---:|---:|---:|---:|---|---|
| `cut_cascade_th06.json` | 0.905 | 3900 ms | 700 ms | -76% | **PASS (`0`)** | — |
| `cut_haiku_only.json` | 0.818 | 1900 ms | 300 ms | -94% | **FAIL (`1`)** | `eval_below_min`, `eval_regression` |
| `cut_prefix_order_id_first.json` | 0.920 | 3350 ms | 560 ms | +11% | **FAIL (`1`)** | `no_savings` |
| `cut_scale_to_zero.json` | 0.920 | 9400 ms | 8900 ms | -17% | **FAIL (`1`)** | `latency_p95`, `ttft_p95` |

1. Ứng viên rẻ nhất là **`cut_haiku_only.json` (100% Haiku 5.5, giảm `-94%` cost)**, nhưng bị loại vì vi phạm đồng thời 2 tiêu chí chất lượng: **`eval_below_min`** (`0.818 < 0.90`) và **`eval_regression`** (giảm `0.102 > 0.02` so với baseline `0.920`).
2. `cut_scale_to_zero.json` giữ nguyên chất lượng (`eval=0.920`) nhưng dính cold start ở đuôi (`p95 latency = 9400 ms > 4000 ms`, `p95 TTFT = 8900 ms > 800 ms`). Để giữ phần lớn khoản tiết kiệm mà vẫn qua SLO TTFT: dùng **hybrid fallback** (scale-to-zero cluster self-hosted khi rảnh nhưng tự động route các request đầu tiên trong lúc đang warm-up sang API hosted, chỉ chuyển lại self-hosted khi replica đã sẵn sàng) hoặc kết hợp **scheduled pre-warming** trước khung giờ có traffic.
3. Gate bắt buộc phải fail khi cost không giảm (`cut_prefix_order_id_first.json` làm cost tăng **`+11%`**, `$0.0091` vs `$0.00819` do cache miss + write premium) vì thay đổi đó vừa tăng độ phức tạp và rủi ro vận hành vừa tốn tiền hơn baseline — đi ngược hoàn toàn mục tiêu FinOps.
4. Nên gắn `gate.py` làm **blocking step trong CI/CD** trước mọi thay đổi cấu hình router, model, prompt layout hoặc chính sách cache/scaling (và chạy lại ở cổng promote staging/canary -> production dựa trên exit code `0`/`1`). Quyền **override** chỉ nên cấp cho **Tech Lead / Engineering Manager kèm phê duyệt của Product hoặc FinOps Owner** trong tình huống khẩn cấp, bắt buộc ghi rõ lý do, có thời hạn tự hết hiệu lực và ticket khắc phục đi kèm.
