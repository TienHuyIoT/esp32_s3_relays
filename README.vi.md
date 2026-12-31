# ESP32-S3 Relay Controller

[English](README.md) | **Tiếng Việt**

Board điều khiển 3 kênh relay 220 VAC dùng ESP32-S3, có RS485, USB host, microSD, header cho module Ethernet W5500, ngõ vào bàn phím và cổng I2C. Board chạy bằng adapter 12 V, kích thước 93 x 87 mm.

**[Schematic, PDF, 11 trang](hardware/schematic/esp32_s3_relay_controller_RevA.pdf)** | [Sơ đồ hệ thống](#sơ-đồ-hệ-thống) | [Pinout](#pinout) | [Vỏ hộp](#vỏ-hộp) | [PCB layout](#pcb) | [Các sheet schematic](#schematic) | [Bảng GPIO](#bảng-gpio) | [Đầu nối](#đầu-nối) | [Firmware](#firmware) | [Ghi chú thiết kế (tiếng Anh)](hardware/documentation/DESIGN_REVIEW.md) | [Bộ prompt cho dự án PCB](docs/BO_PROMPT_DU_AN_PCB.md) | [Giấy phép](#giấy-phép-và-phạm-vi-công-khai) | [Ủng hộ](#support)

<p align="center">
  <a href="https://youtu.be/NFObThD74Vk"><img src="hardware/360_video/ESP32_S3_Relay_360_preview.webp" alt="Board relay ESP32-S3 xoay 360 độ" width="800"/></a>
</p>

<p align="center">
  <a href="https://youtu.be/NFObThD74Vk"><img src="https://img.shields.io/badge/YouTube-Xem%20video-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Xem video giới thiệu trên YouTube"/></a>
</p>

<p align="center">
  Video giới thiệu trên YouTube | <a href="hardware/360_video/ESP32_S3_Relay_360.mp4">Chỉ xem board xoay 360 độ (MP4, 10 giây)</a>
</p>

> [!IMPORTANT]
> **Công khai:** schematic và hình PCB layout. **Không công bố, vì lý do thương mại:** file nguồn PCB layout (file board KiCad), Gerber và các file sản xuất khác. Xem [Giấy phép và phạm vi công khai](#giấy-phép-và-phạm-vi-công-khai).

> [!WARNING]
> **Chú ý an toàn điện:** board này đóng cắt điện 220 VAC. Vui lòng đọc phần [An toàn điện lưới](#an-toàn-điện-lưới) trước khi đấu dây hoặc thử nghiệm. Rev A là thiết kế sơ bộ, chưa được làm và thử trên phần cứng.

## Sơ đồ hệ thống

Các chức năng trên board, đường cấp nguồn và GPIO điều khiển từng chức năng.

[![Sơ đồ hệ thống với các đường nguồn, chức năng và số GPIO](docs/system_diagram.png)](docs/system_diagram.png)

## Pinout

Tất cả đầu nối với thứ tự chân và GPIO của ESP32-S3. Bấm vào hình để phóng to. Thông tin này cũng có ở dạng chữ trong [bảng GPIO](#bảng-gpio) và [bảng đầu nối](#đầu-nối).

[![Pinout của tất cả đầu nối, nhìn từ mặt trên](docs/pcb_pinout.png)](docs/pcb_pinout.png)

## Tính năng

| Khối | Chi tiết |
|---|---|
| MCU | ESP32-S3-WROOM-1-N16R8: flash 16 MB, PSRAM 8 MB, Wi-Fi và Bluetooth LE |
| Relay K1, K2 | Panasonic ALQ312, tiếp điểm thường mở, tối đa 5 A 250 VAC tải thuần trở |
| Relay K3 | Songle SLA-12VDC-SL-C, giới hạn thiết kế 15 A ở NO hoặc 10 A ở NC, chọn bằng vị trí hàn cầu chì F7 |
| Nguồn vào | 12 VDC, jack 5.5 x 2.1 mm, cực dương ở giữa, có cầu chì, diode chống ngược cực và TVS |
| Nguồn 5 V | Mạch buck TPS54331, giới hạn thiết kế 2.5 A |
| Nguồn 3.3 V | AMS1117-3.3 cho ESP32-S3, RT9013-33 cho microSD và RS485 |
| USB-C | Nạp chương trình và USB device. Cấp nguồn cho phần logic khi không có adapter 12 V |
| USB-A | USB host, full speed (12 Mbit/s) |
| RS485 | SP3485, bán song công, không cách ly. Có ống phóng khí, PPTC, TVS, cuộn lọc nhiễu đồng pha, điện trở đầu cuối 120 ohm bật tắt được |
| microSD | SDMMC 4-bit, có chống tĩnh điện |
| Ethernet | Header 2x5 cho module W5500 gắn ngoài (SPI) |
| I2C | Header 4 chân, 3.3 V hoặc 5 V, có chuyển mức |
| Giao tiếp người dùng | 4 phím, header bàn phím, LED trạng thái, LED cho từng relay, còi |
| PCB | 4 lớp, dày 1.6 mm, 93 x 87 mm, thiết kế cho hộp SZOMK AK-P-01 |

## Vỏ hộp

Board được thiết kế cho hộp SZOMK AK-P-01, 115 x 90 x 40 mm. Các đầu nối điện áp thấp nằm một phía, USB-C và ngõ ra relay 220 VAC nằm phía còn lại, mỗi phía có nhãn ngay trên đầu nối.

| Phía điện áp thấp | Phía ngõ ra relay |
|---|---|
| ![Hộp đóng nắp, phía điện áp thấp](docs/box_lv_side.png) | ![Hộp đóng nắp, phía ngõ ra relay](docs/box_mains_side.png) |
| ![Nhãn và đầu nối phía điện áp thấp](docs/box_front.png) | ![Nhãn và đầu nối phía ngõ ra relay](docs/box_back.png) |

| Đóng nắp, nhìn từ trên | Mở nắp, nhìn từ trên | Mở nắp, phía điện áp thấp |
|---|---|---|
| ![Hộp đóng nắp nhìn từ trên](docs/box_top.png) | ![Hộp mở nắp nhìn từ trên](docs/open_top.png) | ![Hộp mở nắp từ phía điện áp thấp](docs/open_lv_side.png) |

Độ khớp của board với hộp được kiểm tra với mô hình 3D dựng từ bản vẽ của nhà sản xuất, chưa thử với hộp thật. Hai vách trong của nắp cần cắt bớt 1.5 mm.

## PCB

[![Hình tách lớp stackup 4 lớp của PCB và các via](docs/ESP32_S3_Relay_V2_cover.png)](docs/ESP32_S3_Relay_V2_cover.png)

Hình tách lớp của stackup 4 lớp và các via nối giữa các lớp. Dưới đây là hai lớp đồng ngoài cùng. Bấm vào hình để phóng to. File nguồn layout [không được công bố](#giấy-phép-và-phạm-vi-công-khai).

| Lớp TOP | Lớp BOT, nhìn từ mặt dưới |
|---|---|
| [![PCB layout lớp TOP](hardware/pcb-layout/pcb_layout_top.png)](hardware/pcb-layout/pcb_layout_top.png) | [![PCB layout lớp BOT](hardware/pcb-layout/pcb_layout_bot.png)](hardware/pcb-layout/pcb_layout_bot.png) |

Vùng 220 VAC cách phần điện áp thấp 8 mm trên cả bốn lớp. K3 là ngoại lệ: xem [An toàn điện lưới](#an-toàn-điện-lưới).

| Nhìn từ trên | Phía điện áp thấp | Phía 220 VAC |
|---|---|---|
| ![Mặt trên PCB](docs/pcb_top.png) | ![Góc nhìn 3D từ phía điện áp thấp](docs/pcb_render_high.png) | ![Góc nhìn 3D từ phía đầu nối 220 VAC](docs/pcb_3d_mains.png) |

RV1 và RV2, hai linh kiện tròn nhỏ màu xanh sau TB1 và TB2, có trong hình nhưng là tùy chọn và mặc định không gắn.

## Schematic

[File PDF](hardware/schematic/esp32_s3_relay_controller_RevA.pdf) là schematic đầy đủ, có ghi chú trên từng sheet. Các lựa chọn chính và giới hạn đã biết được giải thích trong [ghi chú thiết kế](hardware/documentation/DESIGN_REVIEW.md) (tiếng Anh).

![Sheet tổng quan hệ thống](docs/sheet_system.png)

| Trang PDF | Sheet | Hình |
|---|---|---|
| 1 | Tổng quan hệ thống | [Xem](docs/sheet_system.png) |
| 2 | 01 Nguồn vào và bảo vệ | Chỉ có trong PDF |
| 3 | 02 Mạch buck, 12 V sang 5 V | [Xem](docs/sheet_buck.png) |
| 4 | 03 Ổn áp, 5 V sang 3.3 V | Chỉ có trong PDF |
| 5 | 04 Khối ESP32-S3 | [Xem](docs/sheet_esp32_core.png) |
| 6 | 05 Mạch lái cuộn dây relay | [Xem](docs/sheet_relay_drivers.png) |
| 7 | 06 Tiếp điểm relay, 220 VAC | [Xem](docs/sheet_relay_contacts.png) |
| 8 | 07 Đầu nối và USB | [Xem](docs/sheet_connectors.png) |
| 9 | 08 RS485 | [Xem](docs/sheet_rs485.png) |
| 10 | 09 Phím, bàn phím và I2C | [Xem](docs/sheet_keys_i2c.png) |
| 11 | 10 microSD và Ethernet | [Xem](docs/sheet_sd_ethernet.png) |

## Bảng GPIO

| Chức năng | GPIO | Ghi chú |
|---|---|---|
| Relay K1, K2, K3 | IO4, IO5, IO6 | HIGH = đóng. Có điện trở kéo xuống nên relay luôn tắt khi reset |
| KEY1, KEY2, KEY3 | IO13, IO14, IO15 | LOW khi nhấn |
| KEY4 / BOOT | IO0 | LOW khi nhấn |
| LED trạng thái | IO21 | HIGH = sáng |
| Còi | IO16 | PWM 2.7 kHz, duty 50 %. Không để HIGH liên tục khi có gắn BZ1 |
| I2C SDA, SCL | IO8, IO9 | |
| RS485 TXD, RXD, DE | IO10, IO11, IO12 | DE HIGH = phát |
| microSD CLK, CMD | IO40, IO41 | |
| microSD D0, D1, D2, D3 | IO39, IO38, IO2, IO42 | |
| W5500 SCLK, MOSI, MISO, CS | IO17, IO18, IO47, IO48 | |
| W5500 INT, RST | IO7, IO1 | |
| USB D-, D+ | IO19, IO20 | SW8 chọn USB-C hoặc USB-A |
| UART0 TXD, RXD | IO43, IO44 | Header J4 |
| Dự phòng | IO3, IO45, IO46 | Header J12. Là chân strapping: không được kéo hay lái các chân này khi reset |

IO35, IO36 và IO37 đã dùng cho PSRAM bên trong module nên không nối ra ngoài.

## Đầu nối

| Ref | Công dụng | Thứ tự chân, từ chân 1 |
|---|---|---|
| J1 | Nguồn vào 12 VDC | Cực dương ở giữa |
| J2 | Ngõ ra 5 V | 5V, GND |
| J3 | USB-C | Nạp chương trình, USB device, cấp nguồn logic |
| J4 | Header UART0 | VCC, GND, RST, TX, RX, BOOT. TX là ngõ ra của ESP32 |
| J5 | I2C | GND, VCC, SCL, SDA |
| J6 | RS485 | A, B, PE. Mass của bus lấy ở J2 GND |
| J7 | Bàn phím | GND, KEY1, KEY2, KEY3, KEY4 |
| J8 | USB-A host | 5V, D-, D+, GND |
| J9 | Khe microSD | D2, D3, CMD, VDD, CLK, GND, D0, D1 |
| J10 | Module W5500, 2x5 | GND (qua JP11), SCLK, INT, CS, RST, MOSI, GND, MISO, 5V, 3V3 (qua JP10) |
| J11 | Còi ngoài | +, -. Chỉ gắn BZ1 hoặc J11, không gắn cả hai |
| J12 | I/O dự phòng | GND, IO3, IO45, IO46 |
| TB1, TB2 | Relay K1, K2 | COM, NO |
| TB3 | Relay K3 | COM, OUT |

J2, J4, J5, J8 và J10 được lấy tổng cộng 1.4 A từ 5 V. Khi JP4 và JP5 chọn 3V3, J4 và J5 được lấy tổng cộng 50 mA. Tín hiệu trên J4 và J12 chỉ dùng mức 3.3 V.

### Công tắc và jumper hàn

| Ref | Cách đặt |
|---|---|
| SW8 | 1+2 ON = USB-C (mặc định). 3+4 ON = USB-A host. Không bật cả bốn. Chỉ đổi khi đã tắt nguồn |
| SW7 | ON = nối điện trở đầu cuối 120 ohm cho RS485. Chỉ dùng ở đầu cáp |
| JP4, JP5 | Nguồn cho J4 và J5: hàn 3V3 (mặc định) **hoặc** 5V. Hàn cả hai sẽ làm hỏng ESP32 |
| JP8 | Nối PE của RS485 với GND. Mặc định hở. Chỉ hàn khi không có tiếp địa |
| JP9 | Thử USB-C ở chế độ host. Để hở. Không cắm PC hay bộ sạc vào J3 khi JP9 đang nối |
| JP10 | Cấp 3.3 V ra chân 10 của J10. Mặc định hở. Chỉ hàn cho module không có ngõ vào 5 V |
| JP11 | Nối GND cho chân 1 của J10. Mặc định hở. Hàn khi chân 1 của module là GND |

## Nạp chương trình

Ngắt điện lưới trước khi nạp: cổng USB-C nằm cạnh các đầu nối 220 VAC.

1. Đặt SW8: 1+2 ON, 3+4 OFF.
2. Nối USB-C với máy tính. Không cần adapter 12 V khi nạp.
3. Nếu board không tự vào chế độ nạp, giữ **KEY4 / BOOT**, nhấn rồi thả **RESET**, sau đó thả KEY4.

Ở chế độ USB-A host, nạp qua UART0 trên J4.

Relay cần adapter 12 V, không hoạt động khi chỉ có nguồn USB. Không lấy tải từ J2, J5, J8 hay J10 khi đang dùng nguồn từ cổng máy tính.

### Cấp nguồn từ USB-C

Q6 và Q7 nối USB-C vào đường 5 V khi không có adapter 12 V, và ngắt ra khi cắm adapter. Cắm hoặc rút adapter có thể làm ESP32 reset.

| Mạch | Mô phỏng (ngspice, mô hình MOSFET chung) |
|---|---|
| ![Mạch chuyển nguồn USB-C với Q6 và Q7](docs/sheet_q6_q7_usb_power.png) | ![Điện áp và dòng USB mô phỏng](docs/usb_power_simulation.png) |

## Firmware

Firmware test board đang được chuẩn bị và sẽ có tại [firmware/test-firmware](firmware/test-firmware/README.md). Hiện chưa có bản phát hành.

## An toàn điện lưới

- Chỉ người có chuyên môn mới được đấu dây hoặc thử phần 220 VAC. Ngắt điện lưới trước khi chạm vào board.
- **Cả ba relay chỉ có cách điện cơ bản (basic insulation).** Không chạm vào đầu nối, cáp, thẻ nhớ hay bàn phím khi đang có điện lưới.
- **Các lỗ bắt vít H2, H3 và H4 nối với GND phía điện áp thấp, và GND này không nối đất.** Khi relay hỏng, vít kim loại có thể mang điện. Hãy dùng vít nylon, che đầu vít, hoặc nối đất cho GND.
- Vít của TB3 để hở và có điện, kể cả khi đã đóng nắp hộp. Phải che lại khi sử dụng.
- Chân thứ sáu của K3, nằm giữa hai chân cuộn dây, **có điện lưới**. Không hàn chân này; cắt sát mặt board. Khoảng cách tại đây nhỏ hơn 8 mm: 5 mm tới phần đồng điện áp thấp khác và 3.6 mm tới pad cuộn dây.
- Mỗi kênh phải có cầu chì hoặc CB bên ngoài: 5 A cho TB1 và TB2; với TB3 là 16 A khi dùng NO hoặc 10 A khi dùng NC. F7 không thay thế được CB này.
- F7: chỉ hàn **một** cầu chì, 20 A 250 V ở vị trí NO (mặc định) hoặc 10 A 250 V ở vị trí NC. Khi chọn NC, tải **có điện** mỗi khi board mất nguồn.
- RV3 mắc ngang ngõ ra K3 có thể hỏng ở trạng thái ngắn mạch. Khi đó tải tự có điện và F7 bị nối tắt.
- Giới hạn 15 A của K3 là giá trị thiết kế, chưa được xác nhận bằng thử nghiệm nhiệt.
- Đèn và adapter nguồn có dòng khởi động lớn, có thể làm dính tiếp điểm relay.

Thiết kế không công bố đạt tiêu chuẩn nào về chống sét lan truyền, EMC hay an toàn điện.

## Trạng thái

| Hạng mục | Kết quả |
|---|---|
| Kiểm tra ERC (KiCad 10.0.7) | 0 lỗi, 0 cảnh báo |
| Kiểm tra DRC | 0 lỗi, 0 cảnh báo, 0 đường chưa nối |
| Thử trên phần cứng | Chưa làm |
| Phát hành để sản xuất | Chưa |

Chữ và ký hiệu trên linh kiện trong ảnh 3D chỉ để minh họa, không dùng để nhận dạng linh kiện.

<a id="support"></a>

## ❤️ Ủng hộ TienHuyIoT

Nếu các dự án mã nguồn mở của tôi hữu ích với bạn, bạn có thể ủng hộ để tôi tiếp tục công việc này.

Sự ủng hộ của bạn giúp tôi duy trì các dự án hiện có, phát triển tính năng mới và đóng góp nhiều hơn cho cộng đồng ESP32 và mã nguồn mở.

<p align="center">
  <a href="https://me.momo.vn/JRtJCqUxsQtXTMiw">
    <img src="https://img.shields.io/badge/Donate-MoMo-A50065?style=for-the-badge&logo=momo&logoColor=white" alt="Ủng hộ qua MoMo"/>
  </a>
</p>

<p align="center">
  <a href="https://me.momo.vn/JRtJCqUxsQtXTMiw"><img src="docs/momo_qr.png" alt="Mã QR MoMo" width="200"/></a>
</p>

<p align="center">
  Cảm ơn bạn đã ủng hộ TienHuyIoT! ❤️
</p>

## Giấy phép và phạm vi công khai

| Hạng mục | Có trong repo | Giấy phép |
|---|---|---|
| Firmware (`firmware/`) | Sẽ bổ sung | [MIT](firmware/LICENSE) |
| Schematic, hình các sheet, ghi chú thiết kế và tài liệu | Có | [CERN-OHL-P-2.0](hardware/LICENSE) |
| Hình PCB layout: lớp TOP, BOT và hình tách lớp | Có, chỉ để xem | Giữ mọi quyền |
| Video 360 độ, ảnh render PCB và vỏ hộp, hình pinout, mã QR MoMo | Có | Giữ mọi quyền |
| File nguồn PCB layout | Không công bố | - |
| Gerber / file sản xuất | Không công bố | - |

File [LICENSE](LICENSE) (tiếng Anh) ghi rõ phạm vi của từng giấy phép.

Copyright (c) 2026 TienHuyIoT.
