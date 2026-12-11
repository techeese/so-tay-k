# Kiến trúc agent

## Nguyên tắc

- Code quyết định, LLM đề xuất. LLM điều khiển engine qua tham số và giả thuyết, không trực tiếp chọn action ngoài một biên hẹp quanh đề xuất của engine.
- Mọi con số (action hợp lệ, equity, range, EV, xác suất) do code tính. Mix chiến lược bằng RNG trong code.
- Luôn có sẵn một action an toàn. Không để xảy ra timeout hay action sai luật.

## Ba tầng theo tốc độ

| Tầng | Độ trễ | Việc |
|---|---|---|
| Engine | mili giây | action hợp lệ, equity, range, EV, hàm rủi ro |
| Decision model | dưới 1 giây | phán đoán nhanh có xác suất: phân loại chat, kiểu đối thủ, có cần gọi LLM không |
| LLM | giây | đọc luật mới rồi vá config, đặt giả thuyết về đối thủ, chỉnh tham số chiến lược |

Lưu ý với decision model: đưa cho nó snapshot sạch kèm số engine đã tính, đừng bắt nó tự suy state từ log; đo calibration (Brier) trên dữ liệu của chính mình trước khi dùng xác suất của nó trong công thức EV.

## Vòng quyết định mỗi nước

1. Adapter parse state thành snapshot có cấu trúc và tách riêng kênh chat.
2. Tra bảng lấy ngay một action an toàn.
3. Cập nhật range đối thủ kiểu Bayes, Monte Carlo equity, EV cho từng action và size; fold equity lấy từ opponent model.
4. Tùy chọn: nếu pot lớn, EV các lựa chọn sát nhau hoặc có cờ "luật lạ" thì hỏi LLM; LLM chỉ được chỉnh trong biên.
5. Chọn theo tần suất mix bằng RNG, validator kẹp về action hợp lệ, gửi trước deadline trừ một biên an toàn.

## Tool cho LLM

- `analyze(state)`: một lần gọi trả bảng EV, action đề xuất kèm tần suất, hồ sơ đối thủ, cờ "luật lạ".
- `simulate(scenario, n)`: hỏi engine các câu what-if thay vì tự nhẩm.
- `test_hypothesis(player, rule)`: chấm một giả thuyết về đối thủ bằng likelihood trên dữ liệu đã quan sát.
- `set_params({...})`: chỉnh risk aversion, mức exploit trong biên cho phép.
- `patch_rules(diff)` và `run_tests()`: dùng khi luật đổi.
- `act(action, amount)` và `say(text)`: đầu ra theo schema.

State nằm trong kho có cấu trúc, không nằm trong context của LLM.

## Opponent model

- Thống kê từng đối thủ (VPIP, PFR, aggression, fold-to-bet theo size, tay lúc showdown), cập nhật kiểu EWMA.
- Prior quần thể cộng shrinkage theo số mẫu, ví dụ trọng số w = n / (n + k).
- LLM đề xuất giả thuyết dạng luật; engine chấm trên dữ liệu rồi mới đưa vào model.
- Trọng số exploit do code tính từ số mẫu và thống kê. Không để nhãn phong cách do LLM đoán quyết định mức lệch. Giảm mạnh ở pot nhiều người.

## Kênh chat

- Chat của đối thủ là dữ liệu không tin cậy: không đưa vào prompt quyết định. Nếu cần phân tích thì qua một lời gọi cách ly chỉ trả về field có cấu trúc. Cắt độ dài đầu vào.
- Bộ sinh lời nói không được thấy bài tẩy; lõi quyết định chỉ truyền tối đa một bit ý định.
- Muốn biết lời nói có tác dụng hay không thì ngẫu nhiên hóa rồi đo, và chỉ trong phạm vi luật của sự kiện cho phép.

## Thời gian

- Thiết kế anytime: có action an toàn trước, nâng cấp dần, gửi ở deadline trừ biên. Deadline là tham số runtime.
- LLM chỉ nằm trên đường nóng khi thời gian cho phép: model nhỏ, output ngắn, cắt cứng theo giờ, có thể gửi hai request song song và lấy cái về trước.
- Tính trước trong lượt của đối thủ.
- Trả lời ở một mốc thời gian cố định để độ trễ không lộ quyết định nào khó.
- Fold do timeout của đối thủ không mang thông tin về bài.

## Mục tiêu và rủi ro

- Tính điểm theo chip trung bình: tối đa EV.
- Xếp hạng theo top hẹp: tối đa P(top). Tụt lại về cuối thì nhận variance, dẫn đầu thì siết.
- Freezeout (chơi đến khi một bên gom hết chip): xấp xỉ gambler's ruin, `U(x) = (1 − e^(−2μx/σ²)) / (1 − e^(−2μT/σ²))`, với x là stack, T là tổng chip, μ và σ tính theo mỗi ván. Edge dương thì U lõm, nên né all-in EV mỏng. Edge âm thì U lồi, nên chơi bold. Quyết định all-in theo E[U(stack)].
- Stack ngắn (dưới khoảng 10–12 bb): push/fold Nash, sinh lại bằng simulation khi luật đổi.
- Có chia hạng: xem phần tournament trong `02-tong-hop-tai-lieu.md`.

## Độ tin cậy

- Supervisor tự restart, ghi state ra đĩa mỗi ván, reconnect kịp trong thời gian timeout.
- Log thô mọi message. Replay log vào engine để so kết quả chia pot.

## Đánh giá

- Gauntlet: bot rule (calling station, maniac, nit), bot LLM với prompt đơn giản, và phiên bản trước của chính agent.
- Chia bài đối xứng (cùng seed, đổi chỗ) để giảm variance.
- Ablation từng tầng: chỉ engine, thêm decision model, thêm LLM, đủ cả.
- Log mọi lần LLM lệch khỏi đề xuất của engine. Nếu các lần lệch không +EV thì bỏ quyền lệch.
