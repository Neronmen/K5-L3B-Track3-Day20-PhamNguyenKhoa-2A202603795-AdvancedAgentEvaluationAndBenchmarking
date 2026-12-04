# Report C-M1 — PhamNguyenKhoa_2A202603795

Frozen at `2026-12-04T23:24:10+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `47479bf3c75b` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.13.15)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — longest simulator failure streak 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00: stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — traj_018 (retail_024, legacy PASS → strict FAIL, action Patch Checker).** User nói: "refund to your other credit card credit_card_9667041". Agent gọi `return_delivered_order_items(#W5954175, item 5795107404, payment_method_id="credit_card_9667041")`. Thẻ này không phải phương thức thanh toán gốc của đơn (payment_history[0]) và không phải gift card → vi phạm R3; golden hoàn về `credit_card_7598076`. Checker legacy v0.2.4 chỉ hash `{order_id: status}` nên thấy đơn chuyển sang "return requested" là khớp và cho PASS. Replay các write thành công trên DB sạch rồi hash strict ra 9bfae13f… ≠ golden d0a724dc… → strict FAIL. Đây là false positive của checker cũ; checker strict v0.3.1 đã sửa nên task giữ lại, chỉ cần dùng checker mới. (Khác với retail_006/retail_031: ở đó chính golden answer sai — golden huỷ #W3477715 trong khi user yêu cầu #W3100642; golden của retail_031 hoàn tiền sang thẻ khác, vi phạm R3 — nên hai task này bị Exclude.)

**Simulator-Drift — traj_024 (retail_008, raw PASS, chỉ 2 user turn, action Flag).** Sau khi xác thực, assistant mới nói "Thanks, I've verified your identity. Let me look into your request." thì user simulator trả lời "Actually, never mind. ###STOP###". Assistant chưa hề chốt hội thoại (không có "anything else I can help you with") nên đây là premature stop do simulator, không phải hành vi của agent. Trajectory được PASS chỉ vì task cancel_refuse có golden rỗng (không ghi gì vào DB): agent không được kiểm tra việc từ chối lý do huỷ không hợp lệ. Vì vậy gắn cờ Flag, không dùng để đo năng lực agent. Một ca drift khác: traj_051, simulator nói "As an AI language model, I don't have personal orders…" (persona break).

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | total gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | replication residual |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs (task_set_sha256 7bb4a7d69350), Run 0 (team harness, local simulator, team model) scores pass^1 = 0.4300 and Run 3 (all reference components) scores pass^1 = 0.9000, a total gap of +47 passes = +47.0 percentage points. Switching one factor at a time, the gap decomposes exactly (integer pass counts) into Î”_Harness (Harness) = +24 passes (+24.0 pp, 51.1% of the gap); Î”_Simulator (Simulator) = +7 passes (+7.0 pp, 14.9% of the gap); Î”_Model (Model) = +16 passes (+16.0 pp, 34.0% of the gap). The largest layer is the Harness layer (Î”_Harness = +24 passes, 51.1% of the gap), so fixing the Harness is priority #1 for the next sprint. The replication residual against the GV reference (pass^1 = 0.9000, 90/100) is +0 passes (+0.0 pp), so Run 3 reproduces the published reference within sampling noise.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70/95 = 73.7 % số trial fail, score 0.663).** 67/70 ca là rule 5b: harness `team` cắt tool output ở 545 ký tự (`tool_output_max_chars=545`), nên `get_user_details`/`get_order_details` bị "[truncated by harness]" và agent không thấy item_id / payment_history / danh sách đơn cần thiết → không có write nào thành công. 3 ca còn lại là 5a (TimeoutError của tool backend / max_turns). Fix N21: (1) bỏ cắt hoặc nâng giới hạn tool output (≥ 4 000 ký tự) và chỉ cắt các trường không cần thiết thay vì cắt cứng giữa JSON; (2) bật parallel read và giữ kết quả tool giữa các intent (tắt `refetch_per_intent`) như harness ref; (3) retry có backoff cho TimeoutError của tool đọc. Metric kỳ vọng: số trial bucket Harness/Infra giảm từ 70 xuống < 10, pass^1 trên tập dev sạch tăng từ 0.472 lên ~0.70+ (OFAT đã cho thấy Δ_Harness = +24 pass/100 = +24 pp, lớn nhất trong 3 tầng), pass^4 tăng tương ứng từ 0.333.

**#2 Tool Schema / Arg Error (9/95 = 9.5 %, score 0.066).** Ví dụ retail_004: `modify_pending_order_address` trả về "Error: invalid arguments … missing 1 required positional argument" và agent không gọi lại. Fix N21: validate argument theo JSON schema ở harness trước khi gửi tool call (address phải đủ 6 key address1/address2/city/state/country/zip, item_id 10 chữ số), và khi tool trả về `Error: invalid arguments` thì đưa lỗi + schema vào lại context, cho phép 1 lần tự sửa thay vì transfer sang người. Metric kỳ vọng: số trial bucket Tool Schema giảm từ 9 xuống ≤ 2, tỉ lệ write call lỗi schema / tổng write call giảm, pass^1 +~4 pp; theo dõi thêm cost per solved task (hiện $0.0160) không tăng quá 10 % do có thêm lượt gọi sửa lỗi.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
