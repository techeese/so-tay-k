# Brief dựng hệ thống

Dành cho coding agent. Làm theo thứ tự; mỗi bước xong khi tiêu chí nghiệm thu đạt. Chi tiết thiết kế ở `01-kien-truc.md` và `03-engine.md`.

## Ràng buộc chung

- Python 3.11 trở lên. Phần chạy nóng dùng numpy hoặc Numba.
- Không có lời gọi mạng nào trên đường quyết định mặc định. LLM và decision model là tùy chọn, bật bằng config.
- Mọi quyết định đi qua validator. Mọi lỗi đều rơi về action an toàn (check nếu được, không thì fold).
- Deadline, blind, payout và mọi tham số luật đọc từ config lúc chạy.

## Bước 1: adapter, validator, fallback

- Parse message của game server thành snapshot có cấu trúc; tách kênh chat thành trường riêng.
- Validator kẹp action về tập hợp lệ.
- Watchdog: quá deadline trừ biên thì gửi action an toàn.
- Nghiệm thu: 10.000 state ngẫu nhiên, kể cả state hỏng, không sinh action sai luật và không quá giờ.

## Bước 2: `rules`

- Spec dạng data và state machine bốn hàm `legal_actions`, `apply`, `is_terminal`, `returns`.
- Test tính chất: bảo toàn chip, action hợp lệ, tổng payoff đúng.
- Nghiệm thu: kiểm chéo 100.000 ván ngẫu nhiên với engine tham chiếu trên luật gốc, kết quả chia pot trùng hoàn toàn.

## Bước 3: `eval`

- Chấm tay theo spec; equity Monte Carlo trước một range có trọng số.
- Nghiệm thu: equity lệch dưới 1 điểm phần trăm so với phép liệt kê đầy đủ trên bộ test nhỏ; đo số lượt chấm mỗi giây.

## Bước 4: `policy`

- Bảng tra cho action an toàn; EV realtime cho fold, call và vài bet size; mix bằng RNG; hàm rủi ro theo mục tiêu thi đấu.
- Chế độ push/fold cho stack ngắn.
- Nghiệm thu: thắng rõ các bot rule (luôn call, luôn fold, random) qua đấu chia bài đối xứng.

## Bước 5: `opponent`

- Thống kê từng đối thủ, prior quần thể, shrinkage theo số mẫu.
- Trọng số exploit tính bằng code; giảm ở pot nhiều người.
- Nghiệm thu: trước bot calling station và bot hay fold, bản có opponent model thắng nhiều hơn bản không có.

## Bước 6: `pipeline`

- Lệnh `retrain --tier N`; artifact gắn hash của spec và phiên bản code; thiếu artifact thì policy dùng EV online.
- Golden test từ log thật.
- Nghiệm thu: đổi một tham số luật, chạy `retrain --tier 1`, chỉ các artifact phụ thuộc được build lại.

## Bước 7: gauntlet

- Bot rule, bot LLM prompt đơn giản, phiên bản trước của agent.
- Chia bài đối xứng; báo cáo kèm khoảng tin cậy.
- Nghiệm thu: một lệnh chạy được toàn bộ và in bảng so sánh các phiên bản.

## Bước 8: tầng LLM (tùy chọn)

- Tool `analyze`, `simulate`, `test_hypothesis`, `set_params`, `patch_rules`, `run_tests`, `act`, `say`.
- LLM chỉ được lệch khỏi đề xuất trong biên; log mọi lần lệch.
- Bộ sinh lời nói không nhận bài tẩy. Chat đầu vào được coi là dữ liệu không tin cậy.
- Nghiệm thu: ablation trong gauntlet cho biết tầng LLM có tăng kết quả hay không.

## Quy trình khi luật đổi

1. Đọc luật mới, sửa spec và nếu cần thì sửa `rules` hoặc `eval`.
2. Chạy toàn bộ test.
3. `retrain --tier 1`, rồi tier 2 nếu còn thời gian.
4. Đấu thử nhanh với bot baseline dưới luật mới.
5. Chỉ triển khai khi các bước trên đạt. Nếu không kịp, chơi bằng EV online của tầng 0.
