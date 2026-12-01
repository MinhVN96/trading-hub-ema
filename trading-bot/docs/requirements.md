# Yêu cầu hệ thống — GĐ 0

Tài liệu yêu cầu của GĐ 0 theo [ROADMAP.md](ROADMAP.md). Các quyết định được chốt từ 26/11 đến 01/12/2026. Thuật ngữ (lot, spread, swap, ký quỹ…) và số liệu từng cặp: [thuat-ngu-cfd.md](thuat-ngu-cfd.md).

Trạng thái: **chờ duyệt**.

## 1. Mục đích

Bot tự giao dịch crypto CFD trên MT5 theo chiến lược **Trading Hub 3, module OF Entry** (chỉ báo Pine `Trading_Hub_3_v1.11_LuxAlgo.pine`). Bot tính tín hiệu bằng Python trên chính nến của broker. Bot tự đặt lệnh, tự quản lý lệnh và tự ghi lịch sử, không cần người bấm duyệt.

Giai đoạn hiện tại chỉ chạy **tài khoản demo**. Mục tiêu là trả lời bằng số liệu: chiến lược có đạt thước đo thành công ở mục 6 không. Chuyển sang tiền thật là quyết định riêng của chủ tài khoản, chỉ xét khi đã đạt mục 6.

## 2. Ngoài phạm vi

- Forex, vàng/kim loại, chỉ số.
- LNKUSD (spread ~1,1% giá) và DOTUSD (spread ~7,8% giá).
- Chạy tài khoản live trước khi đạt thước đo ở mục 6.
- AI xét tín hiệu: tạm hoãn (GĐ 8), bot vào lệnh đúng theo chỉ báo qua bộ lọc cứng và bộ quản lý rủi ro.
- Nhiều cặp trong một tài khoản MT5.

## 3. Broker và tài khoản

| Mục | Giá trị |
|---|---|
| Broker | IC Markets (công ty `Raw Trading Ltd`) |
| Server demo | `ICMarketsSC-Demo` |
| Chế độ vị thế | **Hedging**: mỗi lệnh là một vị thế riêng, có SL/TP riêng |
| Tiền tài khoản | USD |
| Đòn bẩy tài khoản | 1:20. **Crypto không dùng con số này**: MT5 tính ký quỹ crypto theo tỉ lệ riêng của từng cặp (BTCUSD, ETHUSD 1:500; SOLUSD 1:200), đo ngày 28/11/2026 |
| Stop out | Mức ký quỹ 50% |
| Loại tài khoản | Chưa rõ Standard hay Raw Spread; kiểm qua phí của lệnh demo đầu tiên (GĐ 6) |
| Terminal | Mỗi tài khoản MT5 một terminal riêng và một worker Python riêng ([ROADMAP.md](ROADMAP.md) mục 2) |

Số tài khoản, mật khẩu không ghi vào repo.

## 4. Tài khoản demo chạy thử

Mỗi tài khoản MT5 giao dịch **đúng một cặp**. Ba tài khoản chạy thử đầu tiên:

| Tài khoản | Vốn ban đầu | Lot mỗi lệnh | Trạng thái |
|---|---|---|---|
| BTCUSD | 1.000 USD | 0,01 BTC | Đã có (tài khoản demo đang dùng để kiểm kết nối) |
| ETHUSD | 500 USD | 0,1 ETH | Cần tạo |
| SOLUSD | 500 USD | 3 SOL | Cần tạo |

Ba cặp còn lại trong danh sách (BNBUSD, AVXUSD, XRPUSD) chưa chạy. Mở thêm tài khoản khi có vốn, mỗi tài khoản dự kiến 300–500 USD. Vốn demo đặt bằng vốn live dự định.

## 5. Quản lý rủi ro

Các luật dưới đây áp dụng **riêng cho từng tài khoản**. Không có giới hạn chung giữa các tài khoản.

### 5.1 Lot cố định

Mỗi lệnh dùng đúng lot ở mục 4. Không tính lot theo khoảng cách SL, không giới hạn giá trị lệnh.

### 5.2 Rủi ro tối đa mỗi lệnh: 3%

Trước khi đặt lệnh, bot tính số tiền mất nếu dính SL:

```
lỗ khi dính SL = lot × contract size × |Entry − SL|
```

Nếu số này **vượt 3% vốn** thì bỏ lệnh. Đây là luật bỏ lệnh duy nhất của bộ quản lý rủi ro. Các bộ lọc tín hiệu (né tin, spread trần…) thuộc `strategy-spec.md` ở GĐ 1.

| Tài khoản | 3% vốn | SL tối đa cách Entry |
|---|---|---|
| BTCUSD 0,01 | 30 USD | 3.000 USD |
| ETHUSD 0,1 | 15 USD | 150 USD |
| SOLUSD 3 | 15 USD | 5 USD |

Ví dụ: tín hiệu BTCUSD Buy 60.000, SL 56.500. Lỗ khi dính SL = 0,01 × 3.500 = 35 USD > 30 USD → bỏ lệnh.

"Vốn" ở đây là **số lớn hơn giữa vốn ban đầu và số dư hiện tại** (balance lúc có tín hiệu):

```
mức tối đa = 3% × max(vốn ban đầu, số dư hiện tại)
```

- Đang thua (số dư thấp hơn vốn ban đầu): dùng vốn ban đầu, mức tối đa giữ nguyên như bảng trên.
- Đang thắng (số dư cao hơn vốn ban đầu): dùng số dư hiện tại, mức tối đa tăng theo.

Ví dụ tài khoản BTCUSD, lot 0,01:

| Số dư lúc có tín hiệu | Mức tối đa | SL tối đa cách Entry |
|---|---|---|
| 700 USD | 3% × 1.000 = 30 USD | 3.000 USD |
| 1.000 USD | 30 USD | 3.000 USD |
| 1.300 USD | 3% × 1.300 = 39 USD | 3.900 USD |

Luật này không bao giờ siết lại khi đang thua. Khi thua, các giới hạn bảo vệ là giới hạn lỗ ngày/tuần (mục 5.3) và drawdown 50% (mục 5.5).

### 5.3 Giới hạn lỗ ngày 7%, tuần 15%

```
lỗ trong ngày = số dư lúc 00:00 giờ máy chủ MT5 − vốn hiện tại (equity)
lỗ trong tuần = số dư lúc 00:00 thứ Hai giờ máy chủ MT5 − vốn hiện tại (equity)
```

Tức là tính cả lệnh đã đóng lẫn lỗ đang chạy của lệnh đang mở.

| Tài khoản | Ngày 7% | Tuần 15% |
|---|---|---|
| BTCUSD 1.000 USD | 70 USD | 150 USD |
| ETHUSD 500 USD | 35 USD | 75 USD |
| SOLUSD 500 USD | 35 USD | 75 USD |

% tính trên số dư đầu ngày/đầu tuần. Khi chạm giới hạn:

- ngừng mở lệnh mới tới hết ngày (hoặc hết tuần);
- **huỷ các lệnh chờ chưa khớp**, vì để chúng khớp cũng là mở lệnh mới (quyết định của Claude, xem mục 9);
- lệnh đang mở giữ nguyên SL/TP, không đóng.

Giờ máy chủ IC Markets là GMT+2 (mùa đông) hoặc GMT+3 (mùa hè), nên 00:00 giờ máy chủ là 5:00 hoặc 4:00 sáng giờ Việt Nam.

### 5.4 Tối đa 2 lệnh cùng lúc

Mỗi tài khoản có tối đa **2 lệnh cùng lúc, tính cả lệnh chờ khớp**. Lý do: 2 × 3% = 6%, vẫn dưới giới hạn ngày 7%. Tín hiệu thứ ba đến khi đã đủ 2 lệnh thì bỏ.

BTC, ETH, SOL thường chạy cùng chiều. Chấp nhận trường hợp xấu nhất cả 3 tài khoản cùng thua: 6 lệnh cùng dính SL ≈ 120 USD, tức 6% tổng vốn 2.000 USD.

### 5.5 Drawdown 50% thì dừng tài khoản

```
drawdown = (đỉnh equity cao nhất từ khi bắt đầu − equity hiện tại) ÷ đỉnh equity cao nhất
```

Equity = số dư + lãi/lỗ của lệnh đang mở.

Chạm **50%** thì bot dừng tài khoản đó: ngừng mở lệnh mới, huỷ lệnh chờ, giữ SL/TP của lệnh đang mở. Tài khoản chỉ chạy lại khi chủ tài khoản bật lại. Đây là mức drawdown của chiến lược, khác với stop out của broker (mục 3).

### 5.6 Luật luôn áp dụng

- Lệnh nào cũng có **SL và TP gửi kèm** lúc đặt lệnh, nằm trên máy chủ broker. Bot tắt thì lệnh vẫn được bảo vệ.
- Lot, contract size, lot nhỏ nhất, bước lot, point đọc từ MT5 (`symbol_info`) trước mỗi lệnh, không ghi cứng. Lot ở mục 4 không hợp lệ với thông số MT5 (ví dụ broker đổi lot nhỏ nhất) thì bỏ lệnh và báo.

## 6. Thước đo thành công

Áp dụng cho từng tài khoản demo.

| Thước đo | Ngưỡng |
|---|---|
| Thời gian và số lệnh | Kết luận sau **3 tháng và ít nhất 100 lệnh**. Hết 3 tháng chưa đủ 100 lệnh thì chạy tiếp tới khi đủ |
| Profit factor (tổng lãi ÷ tổng lỗ) | **≥ 1,3** |
| Tỉ lệ thắng | **≥ 40%** |
| Drawdown tối đa | **≤ 50%**. Chạm 50% thì dừng (mục 5.5) và coi là không đạt |

"Lệnh" là lệnh đã khớp và đã đóng; lệnh chờ bị huỷ không tính. Lãi/lỗ tính sau spread và swap, đúng như số dư tài khoản ghi nhận.

Ví dụ: 100 lệnh, R:R 2, thắng 43 lệnh → tỉ lệ thắng 43%, profit factor = 86 ÷ 57 ≈ 1,5 → đạt, nếu drawdown chưa từng chạm 50%.

100 lệnh trong 3 tháng ≈ 1 lệnh mỗi ngày mỗi tài khoản. Chiến lược có ra đủ tín hiệu không sẽ biết khi backtest (GĐ 5).

## 7. Ràng buộc từ số liệu thật

Đo trên tài khoản demo 22/11–01/12/2026. Chi tiết: [thuat-ngu-cfd.md](thuat-ngu-cfd.md).

| Cặp | Lot nhỏ nhất / bước | Spread thường | Ký quỹ | Swap Mua / Bán |
|---|---|---|---|---|
| BTCUSD | 0,01 / 0,01 | 5,00 USD (0,008%) | 1:500 | −20%/năm / 0 |
| ETHUSD | 0,01 / 0,01 | 2,90–2,96 USD (0,18%) | 1:500 | −20%/năm / 0 |
| SOLUSD | 1 / 1 | 0,102 USD (0,14%) | 1:200 | −20%/năm / 0 |

Hệ quả cho thiết kế:

- **Spread giật:** BTCUSD bình thường 5 USD nhưng cuối tuần có lúc tới 100 USD. Lệnh Bán dính SL theo Ask, lệnh Mua theo Bid, nên spread giật có thể quét SL dù biểu đồ (Bid) chưa chạm.
- **Swap lệnh Mua** khoảng 0,055% giá trị lệnh mỗi đêm; lệnh Bán không mất swap.
- Lệnh với lot ở mục 4 có giá trị nhỏ (BTC ~600 USD, ETH ~165 USD, SOL ~210 USD) và ký quỹ chỉ 0,3–1,2 USD, nên ký quỹ không phải ràng buộc. Ràng buộc thật là mục 5.2.
- Số liệu này là của demo. Đo lại trên tài khoản live.

## 8. Để giai đoạn sau quyết

| Việc | Ở đâu |
|---|---|
| Cách xác định Entry, SL, TP; lọc trend 4H; R:R tối thiểu | `strategy-spec.md`, GĐ 1 |
| Lệnh limit chưa khớp thì huỷ khi nào | GĐ 1 |
| Dời SL hoà vốn, chốt từng phần, trailing | GĐ 1 |
| Né tin Mỹ (CPI, NFP, FED) | GĐ 1, kiểm lại bằng backtest GĐ 5 |
| Spread trần cho từng cặp | GĐ 1 và GĐ 6 |
| Mô hình chi phí trong backtest | GĐ 5 |
| `/kill` có đóng lệnh không; bot lỗi lúc không ai theo dõi thì làm gì | GĐ 6, GĐ 7 |
| Chuyển sang live: vốn, lot, giới hạn | GĐ 10, chủ tài khoản quyết |

## 9. Quyết định của Claude cần kiểm lại

Chủ tài khoản chưa nói rõ những điểm dưới đây; Claude chọn theo hướng an toàn hơn:

- Lỗ ngày/tuần tính cả lỗ đang chạy (equity), không chỉ lệnh đã đóng.
- Ngày bắt đầu 00:00 giờ máy chủ MT5, tuần bắt đầu thứ Hai.
- Chạm giới hạn ngày/tuần hoặc drawdown 50% thì huỷ lệnh chờ chưa khớp.
- Drawdown 50% thì giữ lệnh đang mở với SL/TP, không đóng ngay.
- Hết 3 tháng chưa đủ 100 lệnh thì chạy tiếp.
- "Lệnh" khi đếm 100 lệnh là lệnh đã khớp và đã đóng.
