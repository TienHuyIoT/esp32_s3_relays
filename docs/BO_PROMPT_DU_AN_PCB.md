# Bộ prompt cho dự án PCB (KiCad, JLCPCB)

## Chọn prompt nào

| Giai đoạn | Dùng |
|---|---|
| Bắt đầu dự án mới | Prompt 1 |
| Duyệt, soát từng bước B1 đến B6 | Prompt 2 |
| Cần sửa, đổi linh kiện, hỏi cho hiểu | Prompt 3 |
| Đặt PCB và SMT ở JLCPCB | Prompt 4, 5, 6 theo thứ tự |

Cách dùng:

1. Tạo thư mục dự án, chọn thư mục đó trong menu dự án dưới khung chat. Mỗi dự án mở chat mới.
2. Chép datasheet, ảnh và bản vẽ hộp, sơ đồ tham khảo, logo vào thư mục dự án hoặc đính kèm vào chat.
3. Copy prompt, thay phần trong `[...]`. Chưa biết thì ghi "bạn đề xuất", không cần thì ghi "không áp dụng", đừng để trống.
4. Lưu file trong KiCad trước khi gửi. Nếu vừa tự sửa trong KiCad thì nói rõ.

---

## Prompt 1: Bắt đầu dự án

```text
Bạn là kỹ sư thiết kế phần cứng, phụ trách điện, cơ khí và hồ sơ gia công.
Làm trực tiếp trong KiCad, kết quả phải chỉnh sửa được. Trả lời ngắn gọn bằng tiếng Việt.
Chữ trên board và nhãn hộp bằng tiếng Anh. Kích thước dùng mm.

1) MỤC ĐÍCH
- Tên dự án: [...]. [Tạo mới / sửa thiết kế hiện có]
- Board dùng để: [chức năng, dùng ở đâu, ai dùng, môi trường, cách lắp]
- Phạm vi lần này: [schematic / PCB / cơ khí / 3D / file sản xuất / toàn bộ]
- Số lượng: [5 board thử]. Chi phí mục tiêu: [...]
- Ưu tiên theo thứ tự: [vd: an toàn, dễ hàn tay, rẻ, nhỏ gọn]

2) NGUỒN
- Nguồn vào: [vd: 12 VDC, dải 10-14 V, adapter 2 A]
- Các mức áp và dòng: [vd: 5 V 2 A, 3.3 V 1 A]
- Chỉ cần USB-C là nạp firmware được: [có / không]

3) TẢI VÀ ĐIỆN ÁP CAO
- Có 220 VAC trên board: [có / không]
- Từng ngõ ra: [tên, loại tải, điện áp, dòng liên tục, dòng khởi động, thời gian bật,
  bao nhiêu kênh chạy cùng lúc]
- Bảo vệ, cách ly, tiếp địa: [cầu chì, MOV, TVS, chống ngược cực; tiêu chuẩn nếu biết]
- Phần người dùng có thể chạm vào: [...]

4) VI ĐIỀU KHIỂN VÀ NGOẠI VI
- Vi điều khiển: [mã đầy đủ, vd: ESP32-S3-WROOM-1-N16R8]
- Ngoại vi: [RS485, SD card, USB-C, USB-A host, Ethernet, nút, LED, buzzer]
- GPIO đã cố định trong firmware: [bảng chân / bạn đề xuất]
- Header dự phòng: [số chân, thứ tự chân]

5) LINH KIỆN
- Nơi mua: [JLCPCB gắn, ưu tiên Basic; phần còn lại mua ở Việt Nam]
- Linh kiện đã chốt: [tên, mã hãng, mã LCSC, link]
- Tôi tự hàn được: [vd: chân cắm, 0603, SOIC]. Không hàn được: [vd: USB-C, QFN]

6) CƠ KHÍ VÀ VỎ HỘP
- Hộp: [mã, link, bản vẽ, số đo thực tế, dung sai, khoảng trống dưới nắp và đáy, file 3D]
- Cách giữ board: [vd: 4 vít góc]. Lỗ vít: [tọa độ tâm, đường kính, có mạ hay nối GND không]
- Hướng từng cổng: [cổng nào ở mép nào]. Vị trí anten, vùng cấm: [...]
- Phải thấy hoặc chạm được khi đóng hộp: [LED, nút, khe thẻ, ốc terminal]
- Chỉ dùng khi mở hộp: [header debug, jumper]

7) PCB
- Kích thước tối đa, góc bo, độ dày: [...]
- Số lớp, đồng: [4 lớp, 1 oz]. Xưởng: [JLCPCB]. [PCB trần / lắp SMT]
- Logo, màu mạch, thông tin in trên board: [...]
- Tuyệt đối không được thay đổi: [vd: RV3 luôn lắp]

8) CÁCH LÀM VIỆC
- Đọc hết yêu cầu và tài liệu trước. Tóm tắt điều đã chốt, giả định, chỗ thiếu,
  chỗ mâu thuẫn và rủi ro. Hỏi gộp một lần, kèm lựa chọn bạn khuyên.
- Việc nhỏ dễ đảo ngược thì tự quyết và ghi rõ là giả định. Việc ảnh hưởng chức năng,
  an toàn, lắp vừa hoặc chi phí lớn thì phải hỏi.
- Đọc datasheet đúng mã trước khi vẽ footprint: chân 1, cực tính, thứ tự chân, kích thước, lỗ.
  Không đoán, không coi hai mã là thay được cho nhau chỉ vì ảnh giống nhau.
- Tính công suất, sụt áp, nhiệt và bảo vệ. Nêu điều kiện tính và phần cần đo trên mẫu thật.
- Không hạ quy tắc hay bỏ qua lỗi để ERC/DRC sạch. DRC sạch không có nghĩa là an toàn hay lắp vừa.
- Làm 6 bước, xong mỗi bước dừng cho tôi duyệt:
  B1. Sơ đồ khối, linh kiện chính, bảng công suất, bảng GPIO
  B2. Schematic, ERC sạch, kiểm tra netlist
  B3. Đường bao, lỗ vít, bố trí linh kiện, kiểm tra 3D trong hộp. Chưa đi dây.
      Gửi ảnh mặt trên, mặt dưới, ảnh trong hộp và PDF in 1:1 có vạch chuẩn 100 mm
  B4. Đi dây, đổ đồng, DRC sạch, khớp schematic; kiểm tra dòng, nhiệt, cách ly
  B5. Hoàn thiện: chữ, logo, mô hình 3D, STEP, nhãn hộp
  B6. File sản xuất: Gerber, drill, BOM, CPL
- Khi tôi nói "đồng ý, làm đi" thì chỉ làm phương án gần nhất đang chờ duyệt.
- Giữ bản gốc và thay đổi chưa lưu. Sao lưu trước lần sửa lớn. Không xóa bản cũ,
  không đăng công khai, không đặt hàng khi tôi chưa yêu cầu.
- Ghi quyết định vào docs/DESIGN_REVIEW.md.
- Mỗi lần báo cáo: đã làm gì, kết quả ERC/DRC, điều chưa kiểm chứng, tối đa 3 việc tôi cần quyết định.

DỰ ÁN CŨ (chỉ tham khảo)
https://github.com/TienHuyIoT/esp32_s3_relays
Đọc README, schematic PDF và docs/DESIGN_REVIEW.md. Repo không có file PCB và thư viện KiCad.
Phần được dùng lại: [vd: cách ly 220 V, mạch nguồn, mạch RS485].
Không tự mang sang kích thước, linh kiện hay định mức cũ.

Bắt đầu với B1. Chưa vẽ gì cho tới khi tôi duyệt.
```

### Bản ngắn cho board đơn giản

```text
Thiết kế board [chức năng] bằng KiCad trong thư mục này, làm [5] board.
Nguồn vào [12 VDC], cần [5 V, 3.3 V]. Tải: [...]. Có 220 V: [có / không].
Vi điều khiển [mã]. Ngoại vi: [...]. Hộp: [mã / không có]. PCB [2/4] lớp, tối đa [...] mm.
Linh kiện có ở JLCPCB (ưu tiên Basic), tôi tự hàn được [...].
Hỏi tôi gộp một lần. Làm theo B1 sơ đồ khối, B2 schematic, B3 bố trí, B4 đi dây,
B5 hoàn thiện, B6 file sản xuất, dừng ở mỗi bước cho tôi duyệt. Bắt đầu với B1, chưa vẽ gì.
```

---

## Prompt 2: Duyệt và soát từng bước

**Cho đi tiếp**

```text
B[số] OK. Làm tiếp B[số kế]. Sửa thêm trước khi đi tiếp: [1) ... 2) ...]
```

**Sau B1: chốt linh kiện**

```text
Kiểm tra từng linh kiện chính: đúng mã, đúng số chân, footprint khớp datasheet,
còn hàng ở JLCPCB hoặc Việt Nam, chịu được dòng và áp thực tế có dự phòng.
Lập bảng, đánh dấu cái nào chưa chắc.
```

**Sau B3: kiểm tra với hộp**

```text
Kiểm tra board trong hộp: linh kiện nào cấn thành, nắp hoặc trụ vít; cổng, nút, LED,
ốc terminal nào bị che; cắm rút và vặn vít có được không. Đưa bảng khoảng hở (mm) và ảnh 3D.
Phân biệt chỗ đã đo với chỗ chỉ xem bằng mắt. Đề xuất cách sửa, chưa làm.
```

**Sau B4: soát layout**

```text
Soát lại layout như một người review độc lập:
- Đường 220 V: bề rộng, số lớp, số via, độ tăng nhiệt ở dòng [...] A
- Khoảng cách 220 V với điện áp thấp trên mọi lớp
- Tụ lọc có sát chân nguồn từng IC không
- USB, SD card, RS485, vùng anten, đường hồi dòng
- Tản nhiệt IC nguồn; dây thừa, via thừa, đảo đồng
Báo cáo trước, chưa sửa.
```

---

## Prompt 3: Khi cần sửa

**Nghe ý kiến trước**

```text
Phân tích và trả lời tôi trước, chưa sửa gì:
1) [vị trí hoặc mã, vd: JP8]: [hiện tại] -> [muốn sửa]. Lý do: [...]
Mỗi mục cho biết: làm được không, ảnh hưởng gì, bạn đề xuất gì.
```

**Cho làm luôn**

```text
Làm các mục [1, 2, 4]. Mục [3] bỏ. Mục [5] theo phương án [B].
Giữ nguyên phần khác. Xong thì chạy lại ERC, DRC, cập nhật tài liệu, gửi ảnh trước / sau.
```

**Đổi linh kiện**

```text
Đổi [mã trên board] từ [mã cũ] sang [mã mới], link: [...]
Kiểm tra footprint, thứ tự chân, dòng, áp, chiều cao trong hộp.
Cập nhật schematic, PCB, BOM và CPL cho khớp. Không hợp thì dừng lại và đề xuất loại khác.
```

**Hỏi cho hiểu**

```text
Giải thích phần [Q6, Q7]: nó làm gì, khi nào dẫn, khi nào ngắt, hỏng thì sao. Chưa sửa gì.
```

---

## Prompt 4: Chuẩn bị file đặt JLCPCB (bước B6)

Dùng trong chat của dự án. Nếu mở chat mới, thêm 2 dòng đầu: chức năng board và điện áp cao nhất.

```text
Chuẩn bị đặt PCB và SMT ở JLCPCB: [5] PCB, lắp [5] board, màu [...], đồng [1 oz].
Ưu tiên: [rẻ nhất / ít hàn tay nhất / cân bằng]. Ngân sách khoảng [...] USD.
Tôi tự hàn được: [vd: chân cắm, 0805, SOIC]. Không hàn được: [vd: USB-C, QFN, SOT-23-6].
JLCPCB không gắn: [vd: ESP32, tụ nhôm].

LINH KIỆN
- Tìm mã LCSC cho tất cả, ưu tiên Basic, rồi Preferred, cuối cùng Extended.
- Kiểm tra footprint khớp đúng mã đã chọn, nhất là connector, công tắc, khe thẻ.
- Mã thay thế phải nêu lý do. Không chắc thì hỏi.

LÀM THEO THỨ TỰ
1. Kiểm tra ERC, DRC, lỗi thiết kế nghiêm trọng và giới hạn của xưởng.
   Báo tôi trước khi sửa schematic/PCB.
2. Cập nhật LCSC và MPN vào schematic.
3. Xuất Gerber, drill và BOM/CPL cho 3 phương án: chỉ Basic / cân bằng / full SMD.
   Chỉ xuất từ bản đã đổ đồng. Kiểm tra lại đường bao, rãnh, lỗ PTH/NPTH.
4. Lập Excel so sánh: giá JLCPCB, phần còn thiếu mua ở Việt Nam
   (thegioiic, dientuachau, icdayroi, linhkienthuduc, tme.vn, linhkienviet),
   có giá, tồn kho, link, tổng tiền cho [2] và [5] board.
5. Đề xuất 1 phương án và lý do. Liệt kê thông số tôi cần chọn khi đặt hàng.

FILE: lưu hết vào manufacturing/JLCPCB_UPLOAD. Lần sau cập nhật đè tại chỗ,
không tạo thư mục mới. File không cần upload thì ghi rõ trong tên.
Nêu rõ cái gì đã kiểm tra, cái gì chưa.
```

## Prompt 5: Kiểm tra preview JLCPCB

Gửi kèm ảnh PNG độ phân giải cao, chụp trọn board. Có lắp mặt dưới thì gửi thêm 1 ảnh.

```text
Đây là ảnh preview JLCPCB của bộ [tên bộ]. Đối chiếu từng linh kiện với PCB:
vị trí, góc xoay, chân 1, cực tính. Con nào sai thì sửa trong file CPL hoặc footprint
để tôi không phải chỉnh tay, rồi nói tôi cần tải lại file nào.
```

## Prompt 6: Chốt chi phí trước khi thanh toán

```text
JLCPCB báo tổng [...] USD cho [5] board, [đã/chưa] gồm ship và coupon.
File đơn hàng: [tên file .xls tải từ JLCPCB]
Tính giúp: còn phải mua gì ở Việt Nam, bao nhiêu tiền, tổng mỗi board.
Có mã nào nên tick thêm hoặc bỏ bớt không? Còn gì phải kiểm tra trước khi trả tiền?
```

---

## Kinh nghiệm từ dự án ESP32-S3 Relay

**Trước khi vẽ**
- Chốt vỏ hộp trước khi layout. Đổi hộp hoặc hướng cổng sau khi đi dây gần như phải làm lại.
- Chốt linh kiện to và connector trước: terminal, relay, cầu chì, USB, khe thẻ microSD.
- Gửi link mua kèm mã đầy đủ. Khác một chữ là khác footprint, ví dụ relay SLI và SLA.
- Ghi dòng làm việc liên tục của tải, không chỉ dòng ghi trên relay.
- Nói rõ thứ tự chân header, ví dụ VCC, GND, RST, TX, RX, BOOT.
- Nói rõ nếu board có 220 V và cái gì không được bỏ.

**Khi trao đổi**
- Đánh số từng yêu cầu, khoanh vùng trên ảnh chụp màn hình.
- Ghi rõ "trả lời trước, chưa làm" hoặc "làm luôn".
- Chat mới không nhớ chat cũ, nên luôn đưa link tham khảo và trạng thái thật của board.

**Trước khi đặt hàng**
- Nói sớm bạn hàn tay được gì: thông tin này quyết định phương án nào rẻ nhất.
- Ghi rõ số board lắp: giá 2 board và 5 board khác nhau nhiều.
- Luôn gửi preview trước khi thanh toán: lần này preview đã phát hiện 20 con xoay sai.
- In 1:1 và ướm linh kiện thật. ERC và DRC sạch không thay được bước này.
