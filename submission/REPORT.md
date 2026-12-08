# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: Ptuancuong · Máy: AMD Ryzen 7 5700X (8 nhân, 16 luồng), RAM 16 GB, GPU AMD Radeon RX 6700 XT 12 GB, Windows 11 · Engine + phiên bản: llama.cpp b12977 (commit 1579b0254), bản Windows Vulkan
Model: Qwen3-1.7B (nhỏ hơn Qwen3-8B của đề) · Ngày đo: 08/12/2026

## Dự đoán và SLO (ghi ngày 08/12/2026, trước lần đo đầu tiên)

- SLO: TTFT p95 ≤ 2 s, ITL ≤ 100 ms.
- Thứ tự prompt: B chậm hơn A trên 10 lần; `--cache-reuse 256` không cứu được B (ý này không đoán mù: README của lab đã nói trước).
- Số slot: `-np 4` cho knee cao nhất; `-np 8` chỉ làm ITL tăng.

## Khuyến nghị

Dùng llama-server (llama.cpp b12977, Vulkan) với **Qwen3-1.7B-Q8_0**, `-np 4`, `-c 16384`, khối system + tool cố định đặt ở đầu prompt. Dưới SLO, knee là **2,832 req/s** (p95 TTFT 1,87 s, ITL p50 26 ms, goodput 2,56 req/s). Q8_0 qua cả cửa 1 và cửa 3; Q4_K_M decode nhanh hơn 29 % nhưng **trượt** cửa 1 nên không dùng.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-1.7B-Q8_0 (qua gate) | `results/quant.json` |
| Số slot (-np) | 4 | `results/sweep.json` |
| Knee dưới SLO (req/s) | 2,832 | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | |

p95 ở knee chỉ cách SLO 0,13 s. Khi vận hành nên giữ tải thấp hơn knee, quanh 2,265 req/s (p95 TTFT 1,10 s).

## 1 · KV calculator

bytes/token = 2 (K và V) × layers × kv_heads × head_dim × byte mỗi phần tử. Với f16 (2 byte):

| Config | layers × kv_heads × head_dim | bytes/token | MiB ở 4.096 token |
|---|---|---|---|
| Qwen3-0.6B, 1.7B | 28 × 8 × 128 | 114.688 | 448 |
| Qwen3-4B, 8B | 36 × 8 × 128 | 147.456 | 576 |
| Qwen3-14B | 40 × 8 × 128 | 163.840 | 640 |

Đối chiếu với llama-server (Qwen3-1.7B-Q4_K_M, `-c 4096 -np 1 -v`): f16 tính 448,00 MiB, server cấp 448,00 MiB; KV q8_0 (`-ctk q8_0 -ctv q8_0 -fa on`) tính 238,00, server cấp 238,00. Lệch 0 %. Qwen3 dùng attention chuẩn (GQA), không có sliding window hay layer lai, nên công thức đúng nguyên.

## 2 · Thứ tự prompt

Qwen3-1.7B-Q4_K_M, `-np 1`, `-c 8192`, 20 lượt mỗi biến thể (`results/prompt_order.json`).

| Biến thể | TTFT trung vị | prompt_n trung vị | cache_n trung vị |
|---|---|---|---|
| A, reuse 0 (khối cố định ở đầu) | 178 ms | 42,5 | 2.990 |
| B, reuse 0 (giờ ở đầu) | 4.795 ms | 3.018,5 | 14 |
| B, reuse 256 | 4.799 ms | 3.018,5 | 14 |

B chậm hơn A khoảng 27 lần, và `--cache-reuse 256` không cứu được B: đúng cả hai dự đoán. `cache_n` cho thấy lý do: B chỉ lấy lại được 14 token trước chỗ giờ thay đổi, phần còn lại phải prefill lại.

Thí nghiệm `--trim-demo` (bỏ một đoạn ở đầu thay vì đổi token): reuse 0 vẫn mất 4.762 ms (prompt_n 3.000), reuse 256 còn 127 ms (prompt_n 1, cache_n 3.002). Vậy cache-reuse có ích khi cắt bớt lịch sử, không có ích khi một token ở đầu bị đổi.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` trước khi đo): mean KLD ≤ 0,05; trùng token đầu ≥ 90 %; tụt điểm tiếng Việt ≤ 7 điểm % so với BF16. Lý do: trợ lý gọi tool cần bám sát bản 16 bit, và chỉ chấp nhận mất tối đa 2/30 câu.

llama-bench pp512 / tg128, 5 lần lặp; KLD trên 16 chunk × 512 token, base logits tự tính từ bản BF16.

| Bản | GiB | tg t/s | pp t/s | mean KLD | top-1 % | VN /30 | Gate |
|---|---|---|---|---|---|---|---|
| Qwen3-1.7B-Q4_K_M | 1,03 | 181,5 ± 0,9 | 2.791 ± 18 | 0,0169 | 89,90 | 21 | **trượt** (cửa 1) |
| Qwen3-1.7B-Q8_0 | 1,71 | 140,4 ± 0,4 | 2.950 ± 11 | 0,0010 | 96,62 | 22 | qua |
| Qwen3-1.7B-BF16 | 3,21 | 80,6 ± 0,2 | 1.680 ± 2 | 0,0000 | 100,00 | 21 | qua (mốc) |

- **Q4_K_M trượt sát nút:** top-1 89,90 % so với ngưỡng 90 %, trong khi KLD và điểm tiếng Việt đều đạt. Chúng tôi giữ ngưỡng đã viết trước. Nếu muốn dùng Q4_K_M thì cần đo lại trên tập văn bản lớn hơn, không phải hạ ngưỡng sau khi thấy số.
- **Decode:** quant làm nhanh rõ (80,6 → 140,4 → 181,5 t/s).
- **Prefill:** Q4_K_M không nhanh hơn Q8_0 (2.791 so với 2.950). BF16 chậm hơn hẳn (1.680); chúng tôi đoán do GPU này không hỗ trợ bf16 trong shader Vulkan (log thiết bị ghi `bf16: 0`), nhưng chưa kiểm chứng.
- **Tiếng Việt:** 22 so với 21 câu là chênh 1 câu, 30 câu không đủ để nói Q8_0 tốt hơn BF16.

![Quant ladder](../results/quant.svg)

## 4 · Knee

Qwen3-1.7B-Q8_0, open-loop Poisson, 60 request mỗi mức, cùng seed 22, prefix chung đã warm-up ở mọi slot, output cố định 32 token, `-c` = 4.096 × `-np` (`results/sweep.json`).

p95 TTFT (s) theo rate (req/s). "–" là mức không chạy vì script dừng khi đã vượt xa SLO.

| -np | 1,133 | 1,699 | 2,265 | 2,832 | 3,398 | 4,530 | Knee | Goodput tại knee | ITL p50 tại knee |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0,82 | 1,30 | 3,31 | 6,47 | – | – | 1,699 | 1,68 | 9 ms |
| 2 | 0,63 | 0,75 | 1,69 | 2,98 | 4,68 | 8,04 | 2,265 | 2,16 | 16 ms |
| 4 | 0,44 | 0,52 | 1,10 | 1,87 | 3,70 | 7,20 | **2,832** | 2,56 | 26 ms |
| 8 | 0,47 | 0,70 | 0,78 | 1,96 | 3,18 | 7,47 | 2,832 | 2,51 | 56 ms |

- Từ `-np 1` đến `-np 4`, thêm slot đẩy knee từ 1,699 lên 2,832; giá phải trả là ITL tăng từ 9 lên 26 ms, vẫn xa ngưỡng 100 ms.
- `-np 8` không thêm được gì so với `-np 4`: cùng knee, goodput thấp hơn một chút, ITL hơn gấp đôi. Chọn `-np 4`. Dự đoán đúng, theo nghĩa `-np 4` đạt knee cao nhất cùng với `-np 8`.

**Lượt đo đầu với 20 request mỗi mức** (`results/sweep_n20.json`) cho knee cao hơn hẳn: 2,265 / 3,398 / 4,530 / 5,663 cho `-np` 1 / 2 / 4 / 8, tức `-np 8` thắng. Chúng tôi chạy lại với 60 request, cùng các mức rate, vì chênh lệch giữa `-np 4` và `-np 8` quá sát để kết luận. Đợt ngắn kết thúc trước khi hàng chờ kịp dài ra nên báo knee quá lạc quan. Khuyến nghị dùng số của lượt 60.

![Knee](../results/sweep.svg)

## Giới hạn

- **Model nhỏ hơn đề:** Qwen3-1.7B, không phải 8B. Không có base logits 8B nên chúng tôi dùng model có thể tự tính. Knee, tốc độ và kết quả gate không suy ra được cho 8B.
- **Prefill giảm mạnh với prompt dài trên máy này:** llama-bench đạt 2.793 t/s ở 512 token nhưng chỉ 644 t/s ở 3.072 token (`results/pp_long_prompt.txt`). Số pp512 trong bảng quant không dùng để ước lượng TTFT của prompt 3k. Chúng tôi chưa tìm ra nguyên nhân.
- **Knee thô và chỉ đo một lượt:** các mức rate cách nhau xa (knee thật nằm đâu đó từ 2,832 đến dưới 3,398), mỗi mức một lần chạy 60 request, và hai lượt sweep đã cho thấy số nhạy với độ dài đợt đo. Đợt dài hơn 60 request có thể cho knee thấp hơn nữa.
- **Tải đơn giản hơn thực tế:** output cố định 32 token, mọi request chung một prefix. Câu trả lời dài hơn hoặc prefix khác nhau sẽ làm knee thấp hơn.
- **Gate chưa đủ để ship:** KLD đo ở context 512 trên văn bản LogiX tự sinh, chỉ 30 task tiếng Việt, cửa 2 (context dài) chưa đo.
- **Môi trường:** máy Windows dùng hằng ngày, không cô lập app nền; backend Vulkan (chưa thử ROCm). `servekit/server.py` được sửa một chỗ để tắt server được trên Windows (`terminate()` thay cho SIGINT), không ảnh hưởng phép đo.
