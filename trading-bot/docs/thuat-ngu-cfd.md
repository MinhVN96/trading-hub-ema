# Thuật ngữ Crypto CFD cho người chuyển từ crypto futures

Số liệu đọc từ tài khoản demo IC Markets (`ICMarketsSC-Demo`, hedging, 1:20, 1.000 USD) ngày 28/11/2026. Thông số lot đọc từ MT5. Spread lấy từ **dữ liệu tick** (từng lần báo giá) của 4 ngày: thứ Tư 25/11, thứ Sáu 27/11, Chủ nhật 22/11 và thứ Bảy 28/11. Spread là của tài khoản demo; tài khoản live có thể khác. GĐ 3 sẽ đo lại phân bố spread theo giờ trên dữ liệu dài hơn.

**Cặp giao dịch (chốt 28/11/2026): 6 cặp** BTCUSD, ETHUSD, SOLUSD, BNBUSD, AVXUSD, XRPUSD. Đã bỏ LNKUSD và DOTUSD vì spread quá rộng, không thay bằng cặp khác. Tài liệu vẫn giữ hai cặp này trong các ví dụ để minh hoạ trường hợp không giao dịch được.

## 1. Crypto CFD khác crypto futures ở đâu

| | Crypto futures (Binance, Bybit…) | Crypto CFD ở IC Markets |
|---|---|---|
| Giao dịch với ai | Sổ lệnh của sàn, với người khác | **Broker** là bên đối ứng; giá do broker đưa ra |
| Khối lượng | Số coin | Lot. Với các cặp đang dùng, 1 lot = 1 coin (mục 3); vài cặp khác thì 1 lot = 10 hoặc 100 coin (mục 9) |
| Lãi/lỗ | (Giá ra − giá vào) × số coin | Giống hệt: (giá ra − giá vào) × số lot |
| Phí giao dịch | Maker/taker | Tài khoản Standard: **không phí hoa hồng**, chi phí nằm trong **spread** (mục 4) |
| Phí giữ lệnh | Funding rate, 8 giờ một lần, có thể nhận hoặc trả | **Swap**, tính mỗi ngày; hiện tại lệnh Mua trả ~20%/năm, lệnh Bán trả 0 (mục 4) |
| Thanh lý | Theo từng vị thế (isolated) hoặc cả ví (cross) | Luôn tính trên **cả tài khoản**, giống cross: stop out ở mức ký quỹ 50% (mục 5) |
| Giờ giao dịch | 24/7 | Gần 24/7; broker có thể bảo trì ngắn. Spread thường gần như cố định, nhưng thỉnh thoảng giật rộng (mục 4) |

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

### Bid và Ask là gì

Giống tiệm vàng hay quầy đổi ngoại tệ: luôn có **hai giá** cùng lúc. Tiệm vàng niêm yết "mua vào 8,0 triệu, bán ra 8,2 triệu". Bạn mua thì trả 8,2; bạn bán lại thì chỉ nhận 8,0.

Ở CFD, broker đóng vai tiệm vàng:

| | Là giá broker… | Nên là giá bạn… | Dòng BTCUSD ở trên |
|---|---|---|---|
| **Ask** (giá chào bán, bên phải, luôn cao hơn) | bán cho bạn | **Mua** | 60.061,73 |
| **Bid** (giá chào mua, bên trái, luôn thấp hơn) | mua lại của bạn | **Bán** | 60.056,73 |

Mỗi lệnh dùng cả hai giá, một lúc mở và một lúc đóng:

| Lệnh | Mở ở | Đóng (tay, SL hay TP) ở |
|---|---|---|
| Mua | Ask | Bid |
| Bán | Bid | Ask |

Bên Binance futures cũng có hai giá này: giá mua tốt nhất và giá bán tốt nhất trên sổ lệnh. Chỉ là ở đó hai giá sát nhau đến mức hầu như không ai để ý.

## 3. Khối lượng: lot, contract size, point

- **Contract size** = 1 lot bằng bao nhiêu coin. Ở IC Markets, cả 8 cặp crypto đều là **1 lot = 1 coin**. Vì vậy với crypto, "lot" chính là "số coin" như bên futures. (Forex và vàng thì khác: 1 lot EURUSD = 100.000 EUR, 1 lot vàng = 100 ounce. Đó là lý do người ta hay nhầm.)
- **Point** = bước giá nhỏ nhất. Spread và các khoảng cách trong MT5 thường tính bằng point.
- **Pip** là đơn vị của Forex. Với crypto **không dùng pip**, chỉ dùng point hoặc USD.
- **Lot nhỏ nhất / bước lot / lot lớn nhất** = khối lượng được phép đặt. Điểm cần nhớ: **lot nhỏ nhất khác nhau rất nhiều giữa các cặp**.
  - Đây là **số coin**, không phải số USD. Lot nhỏ nhất của BTCUSD luôn là 0,01 BTC. Giá trị USD thì thay đổi theo giá: BTC 60.000 thì 0,01 BTC ≈ 600 USD, BTC 70.000 thì ≈ 700 USD.
  - **Bước lot** là mỗi lần tăng thêm bao nhiêu coin, **không nhất thiết bằng lot nhỏ nhất**. BTCUSD có lot nhỏ nhất và bước lot đều là 0,01, nên khối lượng là 0,01 → 0,02 → 0,03 BTC (≈ 601 → 1.202 → 1.803 USD). LNKUSD có lot nhỏ nhất 100 nhưng bước lot 1, nên là 100 → 101 → 102 LINK, không phải nhảy lên 200. XRPUSD bước lot 0,01: 100,00 → 100,01 XRP.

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

### Vì sao lot nhỏ nhất mỗi cặp một khác

Cả 8 cặp đều có contract size 1, tức 1 lot = 1 coin. Thứ khác nhau là **lot nhỏ nhất** và **bước lot**. Hai con số này do **broker tự đặt** cho từng cặp, không theo một công thức chung:

- **Không theo giá trị lệnh.** 100 XRP chỉ khoảng 95 USD, nhưng 100 AVAX khoảng 664 USD, còn ETH tối thiểu chỉ khoảng 17 USD. Nếu broker đặt theo giá trị thì các con số đã gần nhau.
- **Lý do thường gặp:** broker phải đặt lệnh đối ứng ở nhà cung cấp thanh khoản của họ. Nhà cung cấp có khối lượng tối thiểu riêng cho từng coin, và broker đặt lot nhỏ nhất theo đó. Coin giá thấp thường bị đặt tròn 100 coin. IC Markets không công bố lý do cho từng cặp.
- **Giống bên Binance:** mỗi cặp futures cũng có khối lượng tối thiểu (`minQty`) và bước khối lượng (`stepSize`) riêng. Ở CFD thì con số tối thiểu thường lớn hơn nhiều.
- **Có thể đổi bất cứ lúc nào.** Vì vậy bot đọc `volume_min` và `volume_step` từ MT5 trước mỗi lệnh, không ghi cứng.

**Lot nhỏ nhất quyết định rủi ro nhỏ nhất bạn có thể đặt.** Rủi ro tối thiểu = giá trị lệnh nhỏ nhất × khoảng cách SL (% giá). Ở vốn 1.000 USD, mức cho phép 1% là 10 USD:

| Cặp | Giá trị lệnh nhỏ nhất | Rủi ro tối thiểu, SL 1% | Rủi ro tối thiểu, SL 2% |
|---|---|---|---|
| BTCUSD | ~601 USD | 6,01 USD | **12,03 USD** (vượt 10) |
| ETHUSD | ~17 USD | 0,17 USD | 0,33 USD |
| BNBUSD | ~6 USD | 0,06 USD | 0,11 USD |
| SOLUSD | ~72 USD | 0,72 USD | 1,44 USD |
| XRPUSD | ~95 USD | 0,95 USD | 1,91 USD |
| DOTUSD | ~69 USD | 0,69 USD | 1,39 USD |
| AVXUSD | ~666 USD | 6,66 USD | **13,33 USD** (vượt 10) |
| LNKUSD | ~942 USD | 9,42 USD | **18,83 USD** (vượt 10) |

Ví dụ: nếu tín hiệu BTCUSD có SL cách 2% giá thì ngay cả 0,01 BTC cũng đã rủi ro 12 USD. Bot phải chọn giữa bỏ lệnh và chấp nhận 1,2%. Đây là một mục cần chốt trong `requirements.md`.

**Bước lot làm lệch rủi ro một chút.** Bot luôn làm tròn **xuống** để không vượt rủi ro cho phép:

- ETHUSD bước 0,01: 10 USD ÷ SL 25 USD = 0,40 ETH, rủi ro đúng 10 USD.
- SOLUSD bước 1: 10 USD ÷ SL 1,20 USD = 8,33, làm tròn xuống **8 SOL**, rủi ro 9,60 USD.
- LNKUSD bước 1 và tối thiểu 100: muốn 66 LINK cũng không được, thấp nhất là 100.

**Công thức lãi/lỗ** (cả 8 cặp đều niêm yết bằng USD, contract size 1):

```
Lãi/lỗ (USD) = (giá đóng − giá mở) × số lot      ← lệnh Mua
Lãi/lỗ (USD) = (giá mở − giá đóng) × số lot      ← lệnh Bán
```

## 4. Chi phí: spread, swap, trượt giá

### Spread

**Spread = Ask − Bid**, tức khoảng chênh giữa giá mua và giá bán (mục 2). Ở tiệm vàng, khoảng chênh 0,2 triệu là tiền lời của tiệm. Ở CFD, spread là **tiền công của broker**. Tài khoản Standard không thu phí hoa hồng, nên spread chính là phí giao dịch của bạn.

Mở lệnh xong là bạn **lỗ ngay đúng bằng spread**. Ví dụ với dòng BTCUSD ở mục 2:

- Mua 0,01 BTC ở Ask 60.061,73.
- Đóng ngay lập tức thì bán ra ở Bid 60.056,73.
- Lỗ (60.061,73 − 60.056,73) × 0,01 = **0,05 USD**. Giá chưa hề nhúc nhích mà bạn đã mất đúng phần spread.

Spread chỉ trả **một lần cho cả mở lẫn đóng**. Bên Binance futures thì trả phí taker khoảng 0,05% mỗi chiều, cả đi lẫn về khoảng 0,1% giá trị lệnh (tuỳ cấp VIP).

**Vì sao spread quan trọng:**

1. **Là chi phí.** So với phí Binance khoảng 0,1% đi về: BTCUSD (0,008%) còn rẻ hơn, ETHUSD (0,18%) đắt khoảng gấp đôi, LNKUSD (1,1%) đắt khoảng 11 lần.
2. **Quyết định chỗ khớp lệnh và SL.** Biểu đồ MT5 vẽ theo Bid, nhưng lệnh Mua khớp theo Ask và lệnh Bán dính SL theo Ask. Spread càng rộng thì lệnh càng khác những gì bạn thấy trên biểu đồ (ví dụ 2 bên dưới).
3. **Đòi tỉ lệ thắng cao hơn.** Nếu SL cách 2% giá mà spread là 0,65% thì mỗi lệnh mất thêm khoảng 0,32R. Với R:R = 2, tỉ lệ thắng hoà vốn từ 33% tăng lên 44% (bảng ở mục 9).

Spread thông thường (trung vị từ tick của ngày thường):

| Cặp | Spread (point) | Spread (USD/coin) | % giá | Lot nhỏ nhất | Chi phí spread ở lot nhỏ nhất |
|---|---|---|---|---|---|
| BTCUSD | 500 | 5,00 | 0,008% | 0,01 | 0,05 USD |
| ETHUSD | 296 | 2,96 | 0,18% | 0,01 | 0,03 USD |
| BNBUSD | 2.100 | 2,10 | 0,38% | 0,01 | 0,02 USD |
| SOLUSD | 1.020 | 0,102 | 0,14% | 1 | 0,10 USD |
| XRPUSD | 23 | 0,0023 | 0,24% | 100 | 0,23 USD |
| AVXUSD | 470 | 0,047 | 0,71% | 100 | 4,70 USD |
| LNKUSD | 103 | 0,103 | **1,1%** | 100 | **10,30 USD** |
| DOTUSD | 54 | 0,054 | **7,8%** | 100 | 5,40 USD |

Cách đọc một dòng, lấy SOLUSD: spread 1.020 point × point 0,0001 = 0,102 USD mỗi SOL. Mở 1 SOL (lot nhỏ nhất) thì lỗ ngay 0,10 USD; mở 8 SOL thì lỗ ngay 0,82 USD.

So với futures (spread thường dưới 0,01%), spread CFD của altcoin **rộng hơn rất nhiều**. Với chiến lược khung 15m có SL vài %, spread 1–8% có thể ăn hết lợi thế. Đây là lý do cần **spread trần**: spread vượt ngưỡng thì bot không vào lệnh.

### Spread ngày thường và cuối tuần

Với Forex, spread giãn mạnh lúc thị trường đóng và mở lại đầu tuần. Crypto CFD ở IC Markets thì khác: dữ liệu tick cho thấy **spread thông thường gần như cố định**, ngày thường và cuối tuần như nhau. Khác biệt nằm ở **những lần giật**: spread bỗng rộng gấp vài lần trong vài giây, thường khi giá chạy nhanh hoặc thanh khoản mỏng.

Bảng dưới so một ngày thường (thứ Tư 25/11) với một ngày cuối tuần (Chủ nhật 22/11). "Trung vị" là mức spread bạn gặp phần lớn thời gian. "1% lúc tệ nhất" là mức mà chỉ 1% số lần báo giá rộng hơn.

| Cặp | Trung vị: thứ Tư / CN | 1% lúc tệ nhất: thứ Tư / CN | Lớn nhất trong ngày: thứ Tư / CN |
|---|---|---|---|
| BTCUSD | 5,00 / 5,00 USD | 21,31 / **39,78 USD** | 66,91 / **91,99 USD** |
| ETHUSD | 2,96 / 2,96 USD | 3,57 / 3,82 USD | 14,78 / 4,70 USD |
| BNBUSD | 2,10 / 2,10 USD | 2,18 / 2,19 USD | 2,69 / 2,81 USD |
| SOLUSD | 0,102 / **0,082 USD** | 0,122 / 0,102 USD | 0,122 / 0,132 USD |
| XRPUSD | 0,0023 / 0,0022 USD | 0,0025 / 0,0023 USD | 0,0027 / 0,0027 USD |
| AVXUSD | 0,047 / 0,047 USD | 0,048 / 0,048 USD | 0,056 / 0,051 USD |
| LNKUSD | 0,103 / 0,106 USD | 0,111 / 0,111 USD | 0,125 / 0,112 USD |
| DOTUSD | 0,054 / 0,054 USD | 0,054 / 0,054 USD | 0,056 / 0,054 USD |

Rút ra:

- **Altcoin:** spread gần như cố định cả tuần. Spread rộng của LNKUSD, AVXUSD, DOTUSD là rộng **thường trực**, đợi ngày thường cũng không hẹp lại. Riêng SOLUSD cuối tuần còn rẻ hơn ngày thường khoảng 20%.
- **BTCUSD:** bình thường vẫn 5 USD, nhưng cuối tuần **giật mạnh và thường xuyên hơn**. Xét theo giờ trong 7 ngày gần nhất, cuối tuần có nhiều giờ spread chạm 100 USD (10.000 point), gấp 20 lần bình thường. Ngày thường cao nhất khoảng 94 USD.

**Ví dụ 1: lệnh Mua BTCUSD, chi phí spread.** Buy 0,01 BTC: lúc bình thường mất 5 × 0,01 = **0,05 USD**. Nếu khớp đúng lúc spread giật 40 USD thì mất 40 × 0,01 = **0,40 USD**. Ở lot nhỏ thì vẫn nhỏ, chưa đáng lo.

**Ví dụ 2: lệnh Bán BTCUSD bị spread quét SL.** Đây mới là rủi ro thật:

| | |
|---|---|
| Lệnh | Sell 0,01 BTC ở 60.500 · SL 61.100 · TP 59.300 |
| Biểu đồ MT5 vẽ theo | **Bid** |
| Lệnh Bán dính SL khi | **Ask** chạm 61.100 |
| Lúc bình thường | Bid 61.000 → Ask = 61.005. Còn cách SL 95 USD, an toàn |
| Chủ nhật, spread giật 100 USD | Bid vẫn 61.000 → Ask = **61.100**, SL khớp |
| Kết quả | Lỗ 6 USD, dù trên biểu đồ giá **chưa từng chạm** 61.100 |

Lệnh Mua thì ngược lại: SL khớp theo Bid, nên spread giật làm Bid tụt xuống và cũng có thể quét SL của lệnh Mua.

**Ví dụ 3: SOLUSD rẻ hơn vào cuối tuần.** Sell 8 SOL: thứ Tư mất 0,102 × 8 = **0,82 USD**, Chủ nhật mất 0,082 × 8 = **0,66 USD**.

Bot sẽ xử lý như sau (chốt chi tiết ở GĐ 1):

- **Kiểm spread ngay trước khi đặt lệnh.** Spread vượt trần thì không vào lệnh. Trần đặt riêng cho từng cặp, ví dụ gấp đôi trung vị.
- **SL phải cách giá xa hơn nhiều so với spread.** Với BTCUSD, SL cách 600 USD thì một lần giật 100 USD vẫn chưa tới. SL chỉ cách 100 USD thì rất dễ bị quét.
- **Đo lại spread trên tài khoản live**, vì spread demo và live có thể khác nhau.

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

**Giá trị lệnh và ký quỹ là hai con số khác nhau**, giống "kích thước vị thế" và "margin" bên futures:

- **Giá trị lệnh** = số lot × giá, **không nhân hay chia đòn bẩy**. 0,02 BTC ở giá 59.909 là lệnh trị giá 1.198 USD. **Lãi/lỗ và rủi ro tính trên con số này.**
- **Ký quỹ** = phần tiền bị khoá để giữ lệnh = giá trị lệnh × tỉ lệ ký quỹ.

Tài khoản có đòn bẩy 1:20, nhưng **crypto không dùng con số này**. MT5 tính crypto theo kiểu CFD (`trade_calc_mode` = 2), tức là dùng tỉ lệ ký quỹ riêng của từng cặp, không dùng đòn bẩy tài khoản. Số MT5 trả về ngày 28/11/2026:

| Lệnh | Giá trị lệnh | Ký quỹ bị khoá | Tương đương |
|---|---|---|---|
| 0,01 BTC | 599 USD | 1,20 USD | 1:500 |
| 0,02 BTC | 1.198 USD | 2,40 USD | 1:500 |
| 0,40 ETH | 666 USD | 1,33 USD | 1:500 |
| 8 SOL | 574 USD | 2,87 USD | 1:200 |
| 1 BCH | 210 USD | 1,05 USD | 1:200 |
| 100 UNI | 479 USD | 2,39 USD | 1:200 |

Ví dụ: Mua 0,02 BTC chỉ khoá 2,40 USD. Nhưng nếu BTC giảm 1% thì bạn lỗ 1.198 × 1% = **12 USD**, gấp 5 lần số tiền bị khoá.

Ký quỹ thấp như vậy là **con dao hai lưỡi**:

- Tốt: hiếm khi thiếu ký quỹ.
- Nguy hiểm: MT5 cho phép mở lệnh rất lớn. 1.000 USD có thể mở tới khoảng 8 BTC, tức lệnh trị giá gần 480.000 USD. Khi đó stop out 50% chỉ kích hoạt lúc tài khoản gần cháy.

Vì vậy bot tính khối lượng theo **rủi ro tới SL**, không theo ký quỹ hay đòn bẩy.

### Đòn bẩy không phải mức tối thiểu

**1:500 là mức tối đa broker cho vay**, tức bạn chỉ cần đặt cọc 1/500 giá trị lệnh. Đây không phải mức bắt buộc phải có. Tài khoản đặt 1:20 vẫn đặt lệnh crypto bình thường: con số 1:20 áp dụng cho sản phẩm khác (Forex…), còn với crypto thì MT5 bỏ qua nó và dùng tỉ lệ riêng của từng cặp. Bằng chứng: MT5 tính ký quỹ 1,20 USD cho lệnh 0,01 BTC ngay trên tài khoản 1:20 của bạn (bảng ở trên).

**Mỗi lệnh có ba con số, và đòn bẩy chỉ đổi con số thứ hai:**

| Con số | Cách tính | Ý nghĩa | Đòn bẩy có làm đổi không |
|---|---|---|---|
| ① Giá trị lệnh | lot × giá | Giá chạy 1% thì lãi/lỗ 1% của con số này | Không |
| ② Ký quỹ | giá trị lệnh ÷ 500 (hoặc 200) | Tiền bị khoá, đóng lệnh là nhận lại | **Có** |
| ③ Rủi ro | lot × khoảng cách từ Entry tới SL | Tiền mất thật nếu dính SL | Không |

Ví dụ ở tài khoản 400 USD: Mua 0,10 ETH ở 1.665, SL 1.632 (cách 33 USD, khoảng 2%).

| | Ký quỹ 1:500 (thực tế) | Nếu ký quỹ là 1:20 |
|---|---|---|
| ① Giá trị lệnh | 166,50 USD | 166,50 USD |
| ② Ký quỹ bị khoá | **0,33 USD** | **8,33 USD** |
| ③ Mất nếu dính SL | 0,10 × 33 = 3,30 USD (0,8% vốn) | 3,30 USD (0,8% vốn) |

Đòn bẩy khác nhau nhưng tiền mất khi dính SL vẫn y như nhau.

**Khác với isolated margin bên Binance.** Bên Binance, mở isolated x20 với 30 USD margin thì lệnh trị giá 600 USD, và lỗ tối đa chỉ là 30 USD margin đó (giá đi ngược 5% là bị thanh lý). Vì vậy bên futures người ta hay coi margin là "tiền thật bỏ vào lệnh". MT5 **không có isolated**: toàn bộ tiền trong tài khoản đứng sau mọi lệnh. Lệnh 0,01 BTC chỉ khoá 1,20 USD, nhưng nếu không có SL và BTC giảm 10% thì vẫn lỗ 60 USD. Lỗ tiếp thì sẽ bị stop out khi gần hết tài khoản. Vì vậy: **lệnh nào cũng phải có SL, và tiền thật bỏ vào lệnh chính là con số ③.**

### Tài khoản 300–500 USD

Quyết định ngày 28/11/2026: mỗi tài khoản MT5 giao dịch một cặp, vốn 300–500 USD mỗi tài khoản. Ở vốn này, lot nhỏ nhất đã quyết định rủi ro tối thiểu tính theo % vốn:

| Cặp | Giá trị lệnh nhỏ nhất | SL 1%: vốn 300 / 500 | SL 2%: vốn 300 / 500 |
|---|---|---|---|
| BTCUSD | ~599 USD | **2,0% / 1,2%** | **4,0% / 2,4%** |
| AVXUSD | ~663 USD | **2,2% / 1,3%** | **4,4% / 2,7%** |
| XRPUSD | ~95 USD | 0,32% / 0,19% | 0,63% / 0,38% |
| SOLUSD | ~72 USD | 0,24% / 0,14% | 0,48% / 0,29% |
| ETHUSD | ~17 USD | 0,06% / 0,03% | 0,11% / 0,07% |
| BNBUSD | ~6 USD | 0,02% / 0,01% | 0,04% / 0,02% |

Ví dụ: tài khoản BTCUSD 300 USD, SL cách 2% thì ngay cả 0,01 BTC cũng đã rủi ro 4% vốn mỗi lệnh. BTCUSD và AVXUSD cần vốn lớn hơn, hoặc SL rất hẹp. Bốn cặp còn lại chia khối lượng thoải mái. Số trên đọc từ tài khoản demo; GĐ 6 kiểm lại bằng một lệnh thử, và kiểm lại trên tài khoản live.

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
| Spread | 0,102 × 8 = **0,82 USD**, khoảng 8,5% của rủi ro (Chủ nhật: 0,66 USD) |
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

Kết luận: **DOTUSD không giao dịch được.** Dữ liệu tick cho thấy spread khoảng 7,8% cả ngày thường lẫn cuối tuần. Số lần báo giá cũng ít: khoảng 13 nghìn lần/ngày, trong khi BTCUSD hơn 2 triệu lần.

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

## 9. Toàn bộ crypto CFD ở IC Markets

MT5 có 18 cặp crypto. Bảng xếp theo spread từ hẹp đến rộng. Spread là trung vị tick ngày thứ Tư 25/11/2026; "Báo giá/ngày" đo độ sôi động (càng ít thì giá càng dễ giật).

| Cặp | Coin | 1 lot = | Lot nhỏ nhất | Bước lot | Giá trị lệnh nhỏ nhất | Spread % giá | Báo giá/ngày | Hiện trạng |
|---|---|---|---|---|---|---|---|---|
| BTCUSD | Bitcoin | 1 coin | 0,01 | 0,01 | ~599 USD | 0,008% | 3,1 triệu | Đang dùng |
| SOLUSD | Solana | 1 coin | 1 | 1 | ~72 USD | 0,14% | 134 nghìn | Đang dùng |
| ETHUSD | Ethereum | 1 coin | 0,01 | 0,01 | ~17 USD | 0,18% | 346 nghìn | Đang dùng |
| XRPUSD | XRP | 1 coin | 100 | 0,01 | ~95 USD | 0,24% | 107 nghìn | Đang dùng |
| BNBUSD | BNB | 1 coin | 0,01 | 0,01 | ~6 USD | 0,38% | 201 nghìn | Đang dùng |
| UNIUSD | Uniswap | 1 coin | 100 | 0,01 | ~478 USD | 0,63% | 79 nghìn | Không dùng (chọn giữ 6 cặp) |
| BCHUSD | Bitcoin Cash | 1 coin | 0,01 | 0,01 | ~2 USD | 0,65% | 107 nghìn | Không dùng (chọn giữ 6 cặp) |
| AVXUSD | Avalanche | 1 coin | 100 | 0,01 | ~663 USD | 0,71% | 88 nghìn | Đang dùng |
| LNKUSD | Chainlink | 1 coin | 100 | 1 | ~929 USD | 1,11% | 92 nghìn | Đã bỏ 28/11/2026 |
| DATAUSD | Streamr | 100 coin | 1 | 1 | ~8 USD | 1,79% | 9 nghìn | |
| ADAUSD | Cardano | 10 coin | 100 | 0,01 | ~149 USD | 1,81% | 12 nghìn | |
| XLMUSD | Stellar | 1 coin | 100 | 1 | ~13 USD | 2,34% | 97 nghìn | |
| LTCUSD | Litecoin | 1 coin | 0,05 | 0,01 | ~2 USD | 2,38% | 78 nghìn | |
| XTZUSD | Tezos | 10 coin | 100 | 0,01 | ~232 USD | 2,59% | 3 nghìn | |
| DOGUSD | Dogecoin | 100 coin | 100 | 0,01 | ~590 USD | 4,75% | 18 nghìn | |
| POLUSD | Polygon | 100 coin | 1 | 0,01 | ~8 USD | 6,75% | 10 nghìn | |
| DOTUSD | Polkadot | 1 coin | 100 | 1 | ~69 USD | 7,84% | 13 nghìn | Đã bỏ 28/11/2026 |
| KSMUSD | Kusama | 1 coin | 100 | 0,01 | ~278 USD | 15,87% | 16 nghìn | |

Chú ý: ADAUSD, XTZUSD, DOGUSD, POLUSD, DATAUSD có **1 lot khác 1 coin** (10 hoặc 100 coin). Với các cặp này, lãi/lỗ = chênh giá × số lot × contract size. Ví dụ lot nhỏ nhất của DOGUSD là 100 lot = 10.000 DOGE. Bot luôn nhân với `trade_contract_size` đọc từ MT5.

**Spread đòi tỉ lệ thắng bao nhiêu.** Giả định SL cách 2% giá và R:R = 2. Chi phí spread tính theo R là c = spread % ÷ 2%. Mỗi lệnh thắng được 2R − c, thua mất 1R + c, nên tỉ lệ thắng hoà vốn = (1 + c) ÷ 3. Chưa tính swap.

| Cặp | Spread % | Chi phí mỗi lệnh | Tỉ lệ thắng hoà vốn | Rủi ro tối thiểu ở SL 2% |
|---|---|---|---|---|
| BTCUSD | 0,008% | 0,004R | 33,5% | 12,0 USD |
| SOLUSD | 0,14% | 0,07R | 35,7% | 1,4 USD |
| ETHUSD | 0,18% | 0,09R | 36,3% | 0,3 USD |
| XRPUSD | 0,24% | 0,12R | 37,4% | 1,9 USD |
| BNBUSD | 0,38% | 0,19R | 39,6% | 0,1 USD |
| UNIUSD | 0,63% | 0,31R | 43,8% | 9,6 USD |
| BCHUSD | 0,65% | 0,32R | 44,1% | 0,04 USD |
| AVXUSD | 0,71% | 0,35R | 45,2% | 13,3 USD |
| LNKUSD | 1,11% | 0,55R | 51,8% | 18,6 USD |
| DOTUSD | 7,84% | 3,92R | 164% (không thể) | 1,4 USD |

Nếu SL thật của chiến lược rộng hơn 2% thì chi phí theo R nhỏ hơn, và ngược lại. GĐ 3–4 sẽ tính lại bằng SL thật từ backtest.
