# Loss và warm-start

## Loss theo từng dòng model

- CFR dạng bảng (Pluribus, Libratus): không có loss. Mỗi vòng cộng dồn regret rồi chọn action tỉ lệ với regret dương.
- Deep CFR: mạng advantage dùng MSE với target là regret tức thời lấy mẫu từ các vòng trước; mạng policy học vector chiến lược, mẫu của vòng t có trọng số t; mạng value được khởi tạo lại từ đầu sau mỗi lượt traversal ([Brown et al. 2019](https://doi.org/10.48550/arXiv.1811.00164)).
- DeepStack: Huber loss trên counterfactual value tính theo phần pot; tính zero-sum được ép bằng cách trừ đi nửa tổng lệch ([Moravčík et al. 2017](https://doi.org/10.1126/science.aam6960)).
- ReBeL: hồi quy value của infostate trên public belief state; policy net học theo policy của search ([Brown et al. 2020](https://doi.org/10.48550/arXiv.2007.13544)).
- NFSP: mạng Q dùng bình phương sai số TD có target network; mạng policy trung bình dùng −log likelihood trên action đã đánh ([Heinrich & Silver 2016](https://doi.org/10.48550/arXiv.1603.01121)).
- AlphaHoldem: PPO có thêm các mức clip cho cả phần policy lẫn phần value ([Zhao et al. 2022](https://doi.org/10.1609/aaai.v36i4.20394)) (chưa đọc toàn văn).
- LLM làm policy: ToolPoker đi từ behavior cloning sang PPO với reward ghép độ đúng đáp án, format và việc gọi tool ([Lin et al. 2026](https://doi.org/10.48550/arXiv.2602.00528)); SpinGPT dùng supervised fine-tuning rồi một bước RL theo solver ([Maugin & Cazenave 2025](https://doi.org/10.48550/arXiv.2509.22387)).
- Decision model: reward lấy từ proper scoring rule, mục tiêu là xác suất calibrate.

## Gợi ý khi tự train

- Value hoặc EV: Huber trên EV chuẩn hóa theo pot.
- Policy: cross-entropy hoặc KL tới chiến lược mix của engine.
- Opponent model: log loss, kiểm lại bằng Brier.

## Warm-start khi luật đổi

- Luật đổi payoff, cây giữ nguyên: regret cũ dùng lại được nếu discount. Trong thí nghiệm Leduc đổi bet size từ ⟨2, 4⟩ sang ⟨2,1, 4,1⟩ sau 1 triệu vòng, warm start có discount (w = 0,125) lợi tương đương khoảng 125.000 vòng; chuyển nguyên regret không discount thì lợi lúc đầu nhưng về sau tệ hơn chạy lại từ đầu ([Brown & Sandholm 2014](https://doi.org/10.1609/aaai.v28i1.8832)).
- Luật đổi cả cấu trúc: một chiến lược cho mỗi người chơi đủ để khởi động lại CFR với giá một lần duyệt cây. Chỉ khởi tạo chiến lược mà không khởi tạo regret thì vọt lố, không hơn gì chạy từ đầu ([Brown & Sandholm 2016](https://doi.org/10.1609/aaai.v30i1.10056)). Với thay đổi bộ bài, phải tự map chiến lược cũ sang infoset mới, ví dụ theo percentile độ mạnh tay; phần map này là đề xuất, chưa thấy bài nào đo.
- Mặc định dùng DCFR với α = 3/2, β = 0, γ = 2. Trong ví dụ của bài, một action cực tệ khiến CFR thường mất 471.407 vòng mới dứt hẳn, bản có discount mất 970 ([Brown & Sandholm 2019](https://doi.org/10.1609/aaai.v33i01.33011829)).
- Mạng nơ-ron: fine-tune không phải mặc định an toàn. Đề xuất: đưa tham số luật vào input và train trên cả một họ luật; khi luật đổi trong họ chỉ cần đổi vector luật, ra ngoài họ mới fine-tune.
- Thứ đáng warm-start nhất là opponent model: prior có sẵn, cập nhật dần trong trận.

Coverage: Các paper được đọc qua bản tóm tắt tự động của toàn văn hoặc qua bản text trích từ PDF, nên cần đối chiếu con số với paper gốc trước khi dùng lại. Trang Deep CFR bị cắt, nên chưa xác nhận được bài có so sánh fine-tune với train từ đầu hay không.
