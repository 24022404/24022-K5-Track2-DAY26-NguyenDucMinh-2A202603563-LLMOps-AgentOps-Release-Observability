# Báo cáo cá nhân · Day26 Release gate — Nguyen Duc Minh-2A202603563

> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Nguyễn Đức Minh
- MSSV (trùng `student.yaml`): 2A202603563
- Email: 26ai.minhnd3@vinuni.edu.vn
- Link repository: https://github.com/ducminhnwork/K5-Track2-DAY26-NguyenDucMinh-2A202603563-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): ds-bc37f6b296
- Hệ điều hành / Python: Windows, Python 3.12

## 2. CP1 — Trace agent ADK

- Example 1 (span tool `say_hello`): trace `invocation [hello_app]` — ảnh `submission/evidence/cp1/trace-example1-tool-span.png`
- Example 2 (tên/tag/metadata `hello-agent-request`, tag `google-adk`/`cookbook`, metadata `example=named-trace`): ảnh `submission/evidence/cp1/trace-hello-agent-request-tags.png`
- Example 3 (span từng agent `researcher`/`writer`, có token/cost riêng): trace `research-pipeline` — ảnh `submission/evidence/cp1/trace-research-pipeline.png`
- Example 4 (score `user-feedback=1.00`): trace `adk-request`, trace_id `86ebc612d4d2f830b1262968f18a176b` — ảnh `submission/evidence/cp1/trace-adk-request-score.png`
- Vì sao Example 2 phải dùng `run_async()`: `run()` chạy đồng bộ và không giữ context OpenTelemetry giữa các bước của agent, nên các attribute đặt qua `propagate_attributes(...)` (trace_name, tags, metadata) không được gắn vào span thực thi. `run_async()` chạy trong cùng async context với `propagate_attributes`, nên context (và do đó các attribute) được truyền đúng vào toàn bộ span con của lượt chạy.

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:c21148b181b2c0b4`
- Trường nào nằm trong digest, trường nào không, vì sao: Digest chỉ tính trên các trường "hành vi" (pinned fields: prompt, tools, model, params như max_tokens...) — những gì quyết định output thực tế của LLM. Các trường mô tả/ghi chú (description, commit_message) không nằm trong digest vì chỉ là metadata, đổi nội dung đó không làm thay đổi hành vi hệ thống, nên không cần tạo version mới.
- Metric baseline v1: score 66.7% (category 90.0%, priority 55.0%, escalate 55.0%), json_valid_rate 100%, tool_error_rate 0%, p95 latency 1043.1 ms, cost/item $0.000065 (n=20, judge_coverage 100%)
- Field yếu nhất: priority và escalate đồng mức 55% (category 90% tốt hơn hẳn). 2 trace minh họa:
  - T003 — trace_id `d553695c4dedbfa229d4ffff265ea994`: ticket "trễ 5 ngày, khách VIP, chưa liên hệ được shipper" nhưng model trả `priority: P3` (quá nhẹ so với mức độ nghiêm trọng thực tế) — ảnh `submission/evidence/cp2/trace-T003-priority-wrong.png`
  - T001 — trace_id `15eea71f6c0dc89d4bc1001ac39fcabe`: category/priority đúng nhưng `escalate` sai (model không escalate dù ticket đủ điều kiện) — ảnh `submission/evidence/cp2/trace-T001-priority-wrong.png` (tên file gây nhầm — nội dung thực tế minh họa lỗi escalate, không phải priority)
- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng: digest được tính lại từ nội dung file, nên sửa `v1.yaml` sẽ làm digest không còn khớp với digest đã lưu trong `release/registry.json` cho version 1 — hệ thống sẽ không còn nhận diện đúng "cái gì đang chạy production", phá vỡ tính bất biến (immutability) của một version đã phát hành. Đây là cơ chế cố ý: version đã đăng ký phải bất biến, muốn thay đổi hành vi phải tạo version mới (v2), không được sửa ngầm version cũ.

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: candidate chỉ có n=10 mẫu trong khi `min_samples=15` của policy → gate trả `INCONCLUSIVE`, lý do: `"candidate n=10 < min_samples=15"`. Đây là trường hợp "chưa đủ bằng chứng để kết luận", không phải "có bằng chứng candidate tệ hơn".
- Lần thử với bundle `scratch/`: gate trả `FAIL`. Trong 5 check: `json_valid_rate` (1.0 >= 0.95 OK), `tool_error_rate` (0.0 <= 0.05 OK), **`score_drop` (0.05 > ngưỡng 0.02 → FAIL)**, `p95_latency_ratio` (1.0 <= 1.3 OK), `cost_ratio` (1.0 <= 2.0 OK). Gate chặn vì candidate tụt điểm 5% so với baseline, vượt ngưỡng cho phép 2%.
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS: INCONCLUSIVE nghĩa là dữ liệu/điều kiện đánh giá không đủ tin cậy (mẫu quá ít, judge coverage thấp, baseline thiếu số liệu...) — gate không có đủ cơ sở để khẳng định candidate tốt hay xấu. FAIL nghĩa là có đủ bằng chứng và candidate thực sự vi phạm ngưỡng. Nếu coi INCONCLUSIVE như PASS thì một bản chưa được đánh giá đầy đủ có thể lọt lên production chỉ vì "không bắt được lỗi" — rất nguy hiểm, nên hệ thống tách riêng 3 trạng thái để xử lý khác nhau (promote / block / pause).
- Vì sao `score_drop` so với baseline: vì điểm tuyệt đối của candidate không có ý nghĩa nếu không đặt cạnh baseline cùng thời điểm, cùng tập dữ liệu — đo độ **tụt** so với bản đang chạy production mới phản ánh đúng rủi ro khi thay production bằng candidate, tránh trường hợp dataset dễ/khó khác nhau giữa các lần chạy làm sai lệch kết luận.

## 5. CP4 — Candidate và phát hành

- Sửa trong `v2.yaml`: thêm định nghĩa rõ ràng từng mức `priority` (P1/P2/P3) và điều kiện `escalate` cụ thể kèm 1 ví dụ minh họa trong prompt — nhắm thẳng vào 2 điểm yếu `priority_acc` và `escalate_acc` phát hiện ở CP2 (đều 55%).

| Metric | v1 | v2 |
|---|---|---|
| score | 66.7% | 90.0% |
| category / priority / escalate | 90.0% / 55.0% / 55.0% | 95.0% / 85.0% / 90.0% |
| p95 latency | 1043.1 ms | p95_latency_ratio = 1.0652 (so với baseline) |
| cost / item | $0.000065 | cost_ratio = 1.3846 (so với baseline) |

- Đánh đổi cost/latency so với giới hạn trong policy: `p95_latency_ratio = 1.0652 <= 1.3` (đạt, còn biên độ) và `cost_ratio = 1.3846 <= 2.0` (đạt, còn biên độ) — v2 chậm hơn và đắt hơn v1 (do prompt dài hơn) nhưng vẫn trong ngưỡng cho phép của policy, đánh đổi hợp lý để đổi lấy độ chính xác tăng mạnh.
- Release `paused` (judge-timeout ngắn 0.3s khiến `judge_coverage=0.6 < 0.9`): `release rel-261f90c582`, evidence `submission/reports/rel-261f90c582-*.json`
- Release `promoted` (PASS, không giới hạn judge-timeout): `release rel-fe9a0fe36b`, evidence `submission/reports/rel-fe9a0fe36b-*.json`, production chuyển từ v1 → v2
- Link PR có check `eval-gate` xanh: PR #2 (`chore/trigger-eval-gate-check`) — ảnh `submission/evidence/cp4/cp4-eval-gate-pr-check-green.png`
- So sánh trace v1 và v2 trên cùng ticket T003: v1 (baseline) trả `priority: P3` sai — ảnh `submission/evidence/cp4/trace-T003-baseline-P3.png`; v2 (candidate) trả `priority: P1` đúng — ảnh `submission/evidence/cp4/trace-T003-candidate-P1.png`

## 6. CP5 — Báo cáo sự cố hotfix

> *(Chưa thực hiện tại thời điểm viết báo cáo này — sẽ cập nhật ngay sau khi chạy xong `make-fault` → PR → `release` → override → `rollback` trên máy, không điền số liệu giả định.)*

- **Timeline:** TODO
- **Thay đổi trong hotfix (`diff` với v2):** TODO
- **Nguyên nhân gốc và chuỗi bằng chứng:** TODO
- **Nếu policy chỉ có ngưỡng tuyệt đối, lỗi này có bị bắt không?:** TODO
- **Override:** reason, ticket: TODO
- **Rollback:** lệnh, thời gian, vì sao nhanh hơn rollback code: TODO
- **Phòng ngừa:** TODO
- Link PR có check `eval-gate` đỏ: TODO

## 7. Bonus (bỏ trống nếu không làm)

- Không thực hiện B1/B2 trong phạm vi nộp bài này.

## 8. Khó khăn và cách xử lý

- Langfuse trả 403 Forbidden dù key đúng: nguyên nhân là biến môi trường `LANGFUSE_PUBLIC_KEY`/`LANGFUSE_SECRET_KEY` cũ còn tồn tại trong phiên Git Bash đang mở, `python-dotenv` không ghi đè biến môi trường đã có sẵn. Khắc phục bằng cách mở cửa sổ Git Bash mới.
- GitHub Actions không chạy trên PR đầu tiên: do Actions bị tắt mặc định trên fork — bật lại ở Settings → Actions → General → "Allow all actions and reusable workflows".
- Tìm sai trace trong Langfuse UI: ô "Search filters" chỉ lọc loại filter chứ không tìm theo nội dung trace; dùng cách đọc trực tiếp `ticket_id` từ report JSON rồi tìm theo cột Trace Name/thời gian chạy để xác định đúng trace.

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus): *(điền sau khi đối chiếu RUBRIC.md và hoàn tất CP5)*
- Điều bạn học được nhiều nhất: Phân biệt rõ 3 trạng thái PASS/FAIL/INCONCLUSIVE của một gate release giúp tránh 2 loại rủi ro đối lập: promote nhầm bản chưa đủ bằng chứng, và block oan bản thực ra ổn — đây là điểm khác biệt quan trọng so với gate chỉ so ngưỡng tuyệt đối.

## 10. Tài liệu tham khảo

- README.md, RULES.md, CHECKPOINTS.md của bài lab; Langfuse Cookbook "Observability for Google ADK".
- Công cụ AI đã dùng: Claude — hỗ trợ đọc hiểu spec lab, viết code cho `bundle.py`/`gate.py`/`release.py`/`part1_adk_tracing.py` theo đúng docstring/TODO có sẵn, và tổng hợp số liệu vào báo cáo.
