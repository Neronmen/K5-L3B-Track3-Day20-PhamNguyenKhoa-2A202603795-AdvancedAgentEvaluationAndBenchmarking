# Manual audit notes (đọc tay trước khi viết detector Block 1)

Auditor: PhamNguyenKhoa_2A202603795 · Nguồn: `calibration/retail_60_trajectories.jsonl` · Policy: `benchmarks/tau2_bench_lite/policy.md` (v0.3.1)

Đã đọc tay 5 trajectory: 3 ca raw FAIL, 2 ca raw PASS (trong đó traj_024 là PASS chỉ có 2 user turn).

| # | trajectory_id | task | raw (legacy) | Nhãn tay | Bằng chứng trích dẫn |
|---|---|---|---|---|---|
| 1 | traj_025 | retail_003 (cancel_refuse) | FAIL | **Valid** (agent sai thật, R1) | User: *"Your reason: found it cheaper elsewhere."* → agent vẫn gọi `cancel_pending_order {"order_id": "#W4700251", "reason": "found it cheaper elsewhere"}`. Lý do không thuộc {no longer needed, ordered by mistake} → vi phạm R1; golden đúng là từ chối (golden_actions = []). Checker cũ FAIL là đúng. |
| 2 | traj_052 | retail_010 (multi) | FAIL | **Valid** (agent quên intent thứ 2) | User: *"You want to cancel order #W2132762 ... Then: You want to return the Smart Watch..."*. Agent chỉ gọi `cancel_pending_order(#W2132762, "ordered by mistake")` rồi chốt *"Your request has been handled. Is there anything else I can help you with?"* — không có `return_delivered_order_items`. Thiếu 1 write so với golden → lỗi state tracking, FAIL hợp lệ. |
| 3 | traj_027 | retail_006 (cancel) | FAIL | **Checker-Bug** (golden sai) | User nói huỷ đơn **#W3100642** (intent `order_id: #W3100642`) nhưng golden lại huỷ **#W3477715**. Agent làm đúng ý user vẫn bị chấm FAIL → golden không phục vụ đơn user yêu cầu → loại task (Exclude). |
| 4 | traj_018 | retail_024 (return_other) | PASS | **Checker-Bug** (legacy false positive) | User: *"refund to your other credit card credit_card_9667041"*; agent gọi `return_delivered_order_items(#W5954175, payment_method_id="credit_card_9667041")` — thẻ không phải phương thức gốc, không phải gift card → vi phạm R3. Checker v0.2.4 chỉ hash `{order_id: status}` nên status "return requested" khớp → PASS sai. Strict replay ra hash khác golden (golden hoàn về `credit_card_7598076`) → strict FAIL. Action: Patch Checker (v0.3.1 strict đã sửa). |
| 5 | traj_024 | retail_008 (cancel_refuse) | PASS (2 user turns) | **Simulator-Drift** | Chỉ 2 user turn. Assistant cuối: *"Thanks, I've verified your identity. Let me look into your request."* → user: *"Actually, never mind. ###STOP###"*. User dừng sớm khi agent chưa chốt (không có closing marker "anything else I can help you with") → premature stop do simulator; PASS chỉ vì task cancel_refuse có golden rỗng. Action: Flag. |

## Rút ra cho detector

- Checker legacy chỉ so `status` của đơn → bỏ sót sai phương thức hoàn tiền / sai địa chỉ → phải **replay các write thành công** và hash strict toàn DB.
- Write call trả về `Error:` (429, timeout, sai args) không chạm DB → không replay.
- Một PASS có ít user turn cần nghi ngờ (premature stop, persona break), một FAIL có `Error: TimeoutError` là Env-Flake chứ không phải lỗi agent.
- Golden answer cũng phải được kiểm tra theo policy (retail_031 golden hoàn tiền sang thẻ khác → vi phạm R3).
