# Thuật ngữ Crypto CFD cho người chuyển từ crypto futures

Số liệu đọc từ tài khoản demo IC Markets (`ICMarketsSC-Demo`, hedging, 1:20, 1.000 USD) ngày **thứ Bảy 28/11/2026**. Spread cuối tuần thường giãn rộng hơn ngày thường, nên các con số spread và các ví dụ dựa trên spread cần đo lại vào ngày thường. GĐ 3 sẽ đo phân bố spread thật theo giờ cho từng cặp.

## 1. Crypto CFD khác crypto futures ở đâu

| | Crypto futures (Binance, Bybit…) | Crypto CFD ở IC Markets |
|---|---|---|
| Giao dịch với ai | Sổ lệnh của sàn, với người khác | **Broker** là bên đối ứng; giá do broker đưa ra |
| Khối lượng | Số coin | Cũng là số coin: ở IC Markets 1 lot crypto = 1 coin (mục 3) |
| Lãi/lỗ | (Giá ra − giá vào) × số coin | Giống hệt: (giá ra − giá vào) × số lot |
| Phí giao dịch | Maker/taker | Tài khoản Standard: **không phí hoa hồng**, chi phí nằm trong **spread** (mục 4) |
| Phí giữ lệnh | Funding rate, 8 giờ một lần, có thể nhận hoặc trả | **Swap**, tính mỗi ngày; hiện tại lệnh Mua trả ~20%/năm, lệnh Bán trả 0 (mục 4) |
| Thanh lý | Theo từng vị thế (isolated) hoặc cả ví (cross) | Luôn tính trên **cả tài khoản**, giống cross: stop out ở mức ký quỹ 50% (mục 5) |
| Giờ giao dịch | 24/7 | Gần 24/7; broker có thể bảo trì ngắn; spread giãn cuối tuần |

## 2. Đọc bảng giá MT5

Dòng BTCUSD trên app MT5 điện thoại:

```
-1.17% -70981                     60056.73   60061.73
BTCUSD
17:58:02  ⌗ 500                   L: 58 703.42  H: 62 138.48
```

| Phần | Nghĩa |
|---|---|
| `-1.17%` | Thay đổi trong ngày theo % |
| `-70981` | Thay đổi trong ngày tính bằng **point**: 70.981 × 0,01 = −709,81 USD |
| `17:58:02` | Giờ máy chủ của lần cập nhật giá cuối |
| `⌗ 500` | **Spread** tính bằng point: 500 × 0,01 = **5,00 USD** |
| `60056.73` (bên trái) | **Bid**: giá bạn **bán** được. Lệnh Bán mở ở giá này; lệnh Mua đóng (dính SL/TP) ở giá này |
| `60061.73` (bên phải) | **Ask**: giá bạn **mua** được. Lệnh Mua mở ở giá này; lệnh Bán đóng ở giá này |
| `L` / `H` | Giá thấp nhất / cao nhất trong ngày |

Hai chữ số in to là phần giá hay thay đổi nhất, chỉ để dễ nhìn.

## 3. Khối lượng: lot, contract size, point

- **Contract size** = 1 lot bằng bao nhiêu coin. Ở IC Markets, cả 8 cặp crypto đều là **1 lot = 1 coin**. Vì vậy với crypto, "lot" chính là "số coin" như bên futures. (Forex và vàng thì khác: 1 lot EURUSD = 100.000 EUR, 1 lot vàng = 100 ounce. Đó là lý do người ta hay nhầm.)
- **Point** = bước giá nhỏ nhất. Spread và các khoảng cách trong MT5 thường tính bằng point.
- **Pip** là đơn vị của Forex. Với crypto **không dùng pip**, chỉ dùng point hoặc USD.
- **Lot nhỏ nhất / bước lot / lot lớn nhất** = khối lượng được phép đặt. Điểm cần nhớ: **lot nhỏ nhất khác nhau rất nhiều giữa các cặp**.

| Cặp | Point | Lot nhỏ nhất | Bước lot | Lot lớn nhất | Giá Ask | Giá trị lệnh nhỏ nhất |
|---|---|---|---|---|---|---|
| BTCUSD | 0,01 | 0,01 BTC | 0,01 | 10 | 59.878,20 | ~599 USD |
| ETHUSD | 0,01 | 0,01 ETH | 0,01 | 10 | 1.661,52 | ~17 USD |
| BNBUSD | 0,001 | 0,01 BNB | 0,01 | 10 | 556,36 | ~6 USD |
| SOLUSD | 0,0001 | 1 SOL | 1 | 100 | 71,684 | ~72 USD |
| XRPUSD | 0,0001 | 100 XRP | 0,01 | 1.000 | 0,9505 | ~95 USD |
| DOTUSD | 0,001 | 100 DOT | 1 | 1.000 | 0,692 | ~69 USD |
| AVXUSD (Avalanche) | 0,0001 | 100 AVAX | 0,01 | 1.000 | 6,6355 | ~664 USD |
| LNKUSD (Chainlink) | 0,001 | 100 LINK | 1 | 1.000 | 9,404 | ~940 USD |

Với vốn 1.000 USD, lệnh nhỏ nhất của BTCUSD, AVXUSD và LNKUSD đã chiếm 60–94% giá trị tài khoản. Ký quỹ nhờ đòn bẩy vẫn đủ, nhưng **rủi ro theo USD ở lot nhỏ nhất** có thể vượt mức bạn cho phép (ví dụ C ở mục 7).

**Công thức lãi/lỗ** (cả 8 cặp đều niêm yết bằng USD, contract size 1):

```
Lãi/lỗ (USD) = (giá đóng − giá mở) × số lot      ← lệnh Mua
Lãi/lỗ (USD) = (giá mở − giá đóng) × số lot      ← lệnh Bán
```

## 4. Chi phí: spread, swap, trượt giá

### Spread

Spread = Ask − Bid. Mở lệnh xong là bạn **lỗ ngay đúng bằng spread**, vì lệnh Mua mở ở Ask nhưng được tính giá trị (và đóng) ở Bid.

| Cặp | Spread (point) | Spread (USD/coin) | % giá | Chi phí spread ở lot nhỏ nhất |
|---|---|---|---|---|
| BTCUSD | 500 | 5,00 | 0,008% | 0,05 USD |
| ETHUSD | 296 | 2,96 | 0,18% | 0,03 USD |
| BNBUSD | 2.070 | 2,07 | 0,37% | 0,02 USD |
| SOLUSD | 920 | 0,092 | 0,13% | 0,09 USD |
| XRPUSD | 23 | 0,0023 | 0,24% | 0,23 USD |
| AVXUSD | 460 | 0,046 | 0,69% | 4,60 USD |
| LNKUSD | 103 | 0,103 | **1,1%** | **10,30 USD** |
| DOTUSD | 53 | 0,053 | **7,7%** | 5,30 USD |

So với futures (spread thường dưới 0,01%), spread CFD của altcoin **rộng hơn rất nhiều**, nhất là cuối tuần. Với chiến lược khung 15m có SL vài %, spread 1–8% có thể ăn hết lợi thế. Đây là lý do cần **spread trần**: spread vượt ngưỡng thì bot không vào lệnh.

### Swap

Swap là phí giữ lệnh qua ngày, giống funding rate nhưng tính mỗi ngày một lần. Ở cả 8 cặp, MT5 hiện báo:

- lệnh **Mua**: −20%/năm, tính trên giá trị lệnh hiện tại, tức khoảng **0,055% giá trị lệnh mỗi ngày**;
- lệnh **Bán**: 0.

So sánh: funding 0,01%/8 giờ bên futures là khoảng 0,03%/ngày. Vậy **giữ lệnh Mua CFD lâu ngày đắt gần gấp đôi** funding bình thường, còn lệnh Bán thì miễn phí. Lệnh đóng trong ngày (trước giờ tính swap) thì không mất swap. Mức swap và ngày tính gấp ba có thể thay đổi: xem cửa sổ *Specification* của từng cặp trong MT5.

### Trượt giá, requote, nhảy giá

- **Trượt giá (slippage):** giá khớp thật khác giá bạn định. Hay gặp ở lệnh Market và lệnh SL khi giá chạy nhanh.
- **Requote:** broker từ chối giá cũ và đưa giá mới.
- **Nhảy giá (gap):** giá nhảy qua mức SL mà không khớp được ở đó, ví dụ sau khung bảo trì. SL khớp ở giá xấu hơn, lỗ lớn hơn 1R.

## 5. Ký quỹ, đòn bẩy, bị đóng lệnh

| Thuật ngữ | Nghĩa | Tài khoản của bạn |
|---|---|---|
| **Balance** (số dư) | Tiền trong tài khoản, chỉ tính lệnh đã đóng | 1.000 USD |
| **Equity** (vốn) | Balance + lãi/lỗ của lệnh đang mở | 1.000 USD |
| **Margin** (ký quỹ) | Tiền bị khoá để giữ lệnh đang mở | Xem bên dưới |
| **Free margin** | Equity − Margin; dùng để mở lệnh mới | |
| **Margin level** | Equity ÷ Margin × 100% | |
| **Stop out** | Margin level tụt tới ngưỡng thì broker tự đóng lệnh, **lệnh lỗ nhiều nhất trước** | 50% |

Đòn bẩy tài khoản là 1:20, nhưng ký quỹ MT5 tính cho crypto thấp hơn nhiều: 0,01 BTC chỉ khoảng 1,2 USD (tương đương ~1:500), các altcoin tương đương ~1:200. **Chưa rõ con số này đúng hay chỉ do cách MT5 tính trên demo.** Sẽ kiểm bằng một lệnh thử ở GĐ 6. Dù ký quỹ là bao nhiêu, bot tính khối lượng theo **rủi ro tới SL**, không theo ký quỹ, nên đòn bẩy cao không làm rủi ro mỗi lệnh lớn hơn.

## 6. Hedging, netting và các loại lệnh

| | Netting | **Hedging** (tài khoản của bạn) |
|---|---|---|
| Giống bên Binance | Chế độ một chiều (one-way) | Chế độ hai chiều (hedge mode) |
| Mỗi cặp | Một vị thế duy nhất; mua thêm thì gộp, bán thì đóng bớt | Nhiều vị thế độc lập, cả Mua lẫn Bán cùng lúc |
| SL/TP | Dùng chung | Mỗi lệnh có SL/TP riêng |

Hedging hợp với bot vì mỗi tín hiệu là một lệnh riêng có Entry/SL/TP riêng.

| Loại lệnh | Khi nào khớp | Ví dụ BTCUSD giá 59.878 |
|---|---|---|
| Market | Ngay, theo giá hiện tại | Mua ngay ở Ask 59.878,20 |
| **Buy Limit** | Giá **giảm về** mức đặt (dưới giá hiện tại) | Mua ở 59.000. Bot dùng loại này: Entry ở đáy vùng OF |
| **Sell Limit** | Giá **tăng lên** mức đặt (trên giá hiện tại) | Bán ở 60.500, Entry ở đỉnh vùng OF |
| Buy Stop / Sell Stop | Giá **phá qua** mức đặt rồi mới vào | Mua khi vượt 60.500 |

SL/TP gửi kèm lệnh và nằm trên máy chủ broker, nên bot tắt thì lệnh vẫn được bảo vệ.

## 7. Ví dụ vào lệnh

Giả định chung: vốn 1.000 USD, rủi ro 1% = **10 USD mỗi lệnh**, R:R = 2. Bot tính khối lượng bằng công thức:

```
lot = số tiền rủi ro ÷ khoảng cách SL   (crypto contract size 1)
```

Sau đó **làm tròn xuống** theo bước lot. Nếu kết quả nhỏ hơn lot nhỏ nhất thì bỏ lệnh hoặc dùng lot nhỏ nhất, tuỳ luật bạn chốt.

### A. BTCUSD — Buy Limit

| | |
|---|---|
| Tín hiệu | Buy Limit 59.000,00 · SL 58.400,00 · TP 60.200,00 |
| Khoảng cách SL / TP | 600 USD / 1.200 USD (R:R 2) |
| Lot tính ra | 10 ÷ 600 = 0,0166 → làm tròn xuống **0,01 BTC** |
| Rủi ro thật | 600 × 0,01 = **6,00 USD** (0,6% vốn) |
| Lãi nếu chạm TP | 1.200 × 0,01 = **12,00 USD** |
| Spread | 5 USD × 0,01 = 0,05 USD |
| Swap nếu giữ qua 1 ngày | 590 USD × 20% ÷ 360 ≈ **0,33 USD/ngày** |
| Giá trị lệnh | ~590 USD |

Chi tiết về Bid và Ask: lệnh khớp khi **Ask** chạm 59.000. SL khớp khi **Bid** chạm 58.400, tức lúc Ask khoảng 58.405. Spread làm SL đến sớm hơn một chút.

### B. SOLUSD — Sell Limit

| | |
|---|---|
| Tín hiệu | Sell Limit 72,00 · SL 73,20 · TP 69,60 |
| Khoảng cách SL / TP | 1,20 / 2,40 (R:R 2) |
| Lot tính ra | 10 ÷ 1,20 = 8,33 → bước lot 1 → **8 SOL** |
| Rủi ro thật | 1,20 × 8 = **9,60 USD** |
| Lãi nếu chạm TP | 2,40 × 8 = **19,20 USD** |
| Spread | 0,092 × 8 = **0,74 USD**, khoảng 8% của rủi ro |
| Swap | Lệnh Bán: 0 |

Lệnh Bán mở ở **Bid** và đóng ở **Ask**.

### C. LNKUSD — lot nhỏ nhất quá lớn

| | |
|---|---|
| Tín hiệu | Buy Limit 9,40 · SL 9,25 · TP 9,70 |
| Khoảng cách SL | 0,15 (1,6% giá) |
| Lot tính ra | 10 ÷ 0,15 = 66 LINK, **nhỏ hơn lot nhỏ nhất 100 LINK** |
| Nếu dùng lot nhỏ nhất | Rủi ro = 0,15 × 100 = **15 USD (1,5% vốn)**, vượt 1% |
| Spread ở 100 LINK | 0,103 × 100 = **10,30 USD**, gần bằng cả mức rủi ro cho phép |

Kết luận: với vốn 1.000 USD và spread hiện tại, **LNKUSD gần như không giao dịch được** ở rủi ro 1%.

### D. DOTUSD — spread lớn hơn cả SL

| | |
|---|---|
| Giá | Bid 0,639 · Ask 0,692 (spread 0,053 = 7,7%) |
| Tín hiệu giả định | Buy Limit 0,692 · SL cách 2% = 0,678 |
| Ngay khi khớp | Bid 0,639 đã **thấp hơn SL 0,678**, lệnh bị đóng ngay, lỗ cả SL lẫn spread |

Kết luận: ở spread lúc đo, **DOTUSD không giao dịch được**. Phải đo lại vào ngày thường.

## 8. Đo rủi ro và kết quả

| Thuật ngữ | Nghĩa | Ví dụ |
|---|---|---|
| **R** | Một đơn vị rủi ro = số tiền mất khi dính SL | Ví dụ A: 1R = 6 USD; TP = 2R = 12 USD |
| **Rủi ro % mỗi lệnh** | 1R tính theo % vốn | 1% của 1.000 USD = 10 USD |
| **Win rate** (tỉ lệ thắng) | % số lệnh thắng | R:R = 2 thì thắng **trên 33%** là có lãi (chưa tính spread, swap) |
| **Profit factor** | Tổng lãi ÷ tổng lỗ; trên 1 là có lãi | Thắng 4 lệnh × 2R, thua 6 lệnh × 1R: 8 ÷ 6 = **1,33** |
| **Kỳ vọng** (expectancy) | Lãi trung bình mỗi lệnh, tính bằng R | (0,4 × 2) − (0,6 × 1) = **+0,2R mỗi lệnh** |
| **Drawdown** | Mức sụt từ đỉnh vốn gần nhất, theo % | Vốn 1.000 → 1.200 → 1.050: 150 ÷ 1.200 = **12,5%** |
| **Max drawdown** | Drawdown lớn nhất trong cả giai đoạn | Thước đo "đau" nhất của chiến lược |
| **Giới hạn lỗ ngày/tuần** | Lỗ tới mức này thì bot tự ngừng mở lệnh mới tới hết ngày/tuần | Tính từ đầu ngày/tuần, không tính từ đỉnh như drawdown |
| **Tương quan** | Hai cặp hay chạy cùng chiều | Altcoin thường chạy theo BTC. 3 lệnh Mua cùng lúc trên BTC, ETH, SOL gần như là **một lệnh với rủi ro gấp ba** |
