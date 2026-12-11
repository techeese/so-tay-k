# Engine theo module

Mục tiêu: khi luật đổi, một coding agent sửa được trong vài phút và mọi thứ suy ra từ luật tự build lại.

## Thư viện có sẵn

- PokerKit: luật và chấm tay cho nhiều biến thể, cho phép tự định nghĩa game mới. Viết thuần Python, hợp làm engine tham chiếu để kiểm chéo hơn là chạy hàng triệu rollout.
- OpenSpiel: có CFR, MCCFR, tính exploitability. Chạy chậm với game lớn, hợp để kiểm tra trên game nhỏ. API của nó là định dạng mà LLM viết game trong hướng Code World Models.
- Repo PokerSkill: mã công khai nhưng kèm phần biên dịch sẵn và gắn với heads-up hold'em. Chỉ tham khảo cách tổ chức skill.

## Các module

1. `rules`: spec dạng data (bộ bài, xếp hạng tay, số lá tẩy và cách dùng, vòng cược, blind, payout, hành động đặc biệt) cộng state machine bốn hàm: `legal_actions`, `apply`, `is_terminal`, `returns`.
2. `eval`: chấm tay và equity Monte Carlo. Bản nhanh viết bằng numpy hoặc Numba, kiểm chéo với engine tham chiếu.
3. `solve`: push/fold Nash, MCCFR, rollout EV. Chỉ nhìn thấy interface của `rules`.
4. `policy` và `opponent`: bảng tra, EV realtime, RNG, thống kê đối thủ.
5. `tests` và `pipeline`: test, và một lệnh `retrain` duy nhất.

Coding agent chỉ được sửa `rules`, `eval` và file spec. Các module còn lại khóa.

## Artifact gắn hash

Mọi thứ suy ra từ luật (bảng equity, bảng push/fold, bucket, blueprint) là artifact gắn hash của spec và phiên bản code. Đổi luật thì chỉ build lại phần phụ thuộc. Nếu chưa có artifact đúng hash, policy tự rơi về Monte Carlo EV online. Không bao giờ dùng bảng của luật cũ.

## Test

- Test tính chất: bảo toàn chip, mọi action trả về đều hợp lệ, tổng payoff ở trạng thái kết thúc đúng, thứ tự xếp hạng tay nhất quán.
- Golden test: replay log thật qua engine, so kết quả chia pot. Lệch thì sửa engine trước khi train.
- Kiểm chéo với engine tham chiếu cho các luật mà nó diễn đạt được.
- Test xanh chưa chắc chơi tốt: luôn đấu thử nhanh với bot baseline trước khi dùng artifact mới.

## Retrain theo tầng

| Tầng | Thời gian | Nội dung |
|---|---|---|
| 0 | giây | không train; Monte Carlo EV chạy ngay trên luật mới |
| 1 | phút | bảng equity tay khởi đầu, push/fold Nash |
| 2 | chục phút đến vài giờ | MCCFR trên game đã abstraction, đấu thử chia bài đối xứng |
| 3 | qua đêm | policy hoặc value net, chỉ khi luật đã cố định |

Mỗi tầng cho ra một artifact dùng được ngay; agent luôn chơi bằng tầng tốt nhất đang có.

Nên diễn tập trước với 2–3 thay đổi luật giả và bấm giờ từng tầng, tính từ lúc đọc luật đến lúc test xanh.

## Các lớp thay đổi luật nên chuẩn bị

- Bộ bài rút gọn hoặc có wild card
- Thêm lá tẩy, quy tắc dùng lá tẩy
- Xếp hạng tay đảo (lowball) hoặc chia đôi pot
- Cấu trúc cược: pot-limit, fixed-limit, ante
- Payout: bounty, thưởng theo hạng
- Điều kiện lệch giữa các bên: stack, thời gian, thông tin, quyền dùng một lần. Quyền dùng một lần định giá bằng simulator: dùng ở pot mà chênh lệch EV có và không có quyền là lớn nhất.

## CPU hay GPU

- Rollout, chấm tay, CFR dạng bảng và self-play song song theo core. Một pod vài chục core cho lợi gần tuyến tính; RAM vài chục GB đủ cho abstraction thô.
- GPU chỉ có ích khi train mạng hoặc viết lại CFR cho GPU.
