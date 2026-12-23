# 🔌 AD2 확장 키트 v1.0 (Experimental_Kit Rev B)

Analog Discovery 2(AD2)와 마이크로컨트롤러 보드를 함께 꽂아 실습하는 확장 보드의 KiCad 프로젝트이다.
Arduino UNO R3 호환 헤더, STM32 Nucleo Morpho 헤더(CN7/CN10), Adafruit Feather 소켓을 지원하며, 5V 주변장치(I2C LCD, PWM, SPI_5V)를 위한 레벨 시프터가 보드에 실장되어 있다.

> 이 폴더는 **v1.0 (Rev B)**이다. 이전 버전은 `../v0.9/`에 있다.
> Rev B 회로도를 PCB까지 반영했다. 헤더를 넣을 공간을 만들려고 보드 전체를 다시 배선했다(아래 [PCB 반영](#️-pcb-반영-rev-b) 참고).

---

## 📂 파일 구성 (Files)

| 파일 | 내용 |
| :--- | :--- |
| `Experimental_Kit.kicad_pro` | KiCad 프로젝트 파일 (이 파일을 연다) |
| `Experimental_Kit.kicad_sch` | 회로도 (Rev B) |
| `Experimental_Kit.kicad_sch.before_revB` | Rev B 수정 전 회로도 백업 |
| `Experimental_Kit.kicad_pcb` | PCB (2층, Rev B 반영, 전체 재배선) |
| `Experimental_Kit.kicad_pcb.before_revB` | Rev B 반영 전 PCB 백업 (v0.9 배선) |
| `ERC.rpt` / `DRC.rpt` | Rev B 수정 후 kicad-cli ERC / DRC(schematic parity 포함) 결과 |
| `AD2_extension.kicad_sym`, `sym-lib-table` | 프로젝트 심볼 라이브러리 (TXU0304PW 등) |
| `AD2_extension.pretty/`, `fp-lib-table` | 프로젝트 풋프린트 라이브러리 (UNO 실드 헤더, 2×19 미러 소켓 등. 미러 소켓은 Rev B 이후 쓰지 않는다) |
| `Adafruit_nRF52_Feather.kicad_sym`, `Adafruit_nRF52_Feather.pretty/` | Feather 소켓 심볼·풋프린트 (Eagle import) |

---

## 🧩 커넥터 (Connectors)

| 레퍼런스 | 이름 | 용도 |
| :--- | :--- | :--- |
| A1 | Arduino_UNO_R3 | Arduino UNO R3 호환 헤더 |
| J11 / J12 | CN7 / CN10 | STM32 Nucleo Morpho 헤더. 2×19 암 소켓(female socket)을 B면(아랫면)에 장착해 Nucleo의 Morpho 수 핀에 꽂는다 |
| MS1 | Feather | Adafruit Feather 소켓 |
| J10 | AD2 | Analog Discovery 2 연결 |
| J1 | I2C | 3.3V I2C 헤더 |
| J2 | Keypad | 아날로그 키패드 (전원 IOREF, 출력 → A0_IN) |
| J3 / J4 | W2 / W1 | AD2 파형 발생기 → A1_IN / A0_IN 연결 점퍼 (직렬 1kΩ + BAT54S 클램프) |
| J5 | LCD | I2C LCD (5V, 레벨 시프트된 SDA/SCL) |
| J6 | SPI_3V3 | 3.3V SPI 헤더 (Feather SPI MS1.11–13 직결 + DIO10 CS) |
| J13 | SPI_5V | 5V SPI 헤더 (U1 TXU0304 레벨 시프트) |
| J7 / J8 | PWM | 5V PWM 출력 (DIO3 / DIO5) |
| J9 | AREF | 아날로그 기준 전압 |
| **JP1~JP5** | Feather 모드 점퍼 | Rev B 추가 (아래 참고) |

---

## 🔀 Rev B: Feather 호스트/코프로세서 모드 점퍼

Feather를 **호스트**(단독으로 실드를 구동)로 쓰거나, Nucleo가 호스트이고 Feather는 UART로 연결된 **코프로세서**로 쓰도록 점퍼를 추가했다.

| 점퍼 | 연결 | 호스트 모드 (기본) | 코프로세서 모드 |
| :--- | :--- | :--- | :--- |
| JP1 (3핀) | MS1.14 Feather RX ← | 1-2: /DIO0 | 2-3: /DIO8 (PA9, USART1_TX) |
| JP2 (3핀) | MS1.15 Feather TX → | 1-2: /DIO1 | 2-3: /DIO2 (PA10, USART1_RX) |
| JP3 (3핀) | MS1.1 Feather RESET ← | 1-2: /~RESET (실드 리셋) | 2-3: FTH_NRST_CTL = Nucleo PD2 (CN7.4) |
| JP4 (2핀) | MS1.2 3V ↔ +3V3 | 닫힘 | 개방 |
| JP5 (2핀) | MS1.26 USB → D4 → +5V | 닫힘 | 개방 |

- 코프로세서 모드에서 Feather는 **자체 USB/LiPo로 전원**을 받고, 실드와는 **GND만 공유**한다.
- **Feather 리셋 제어 (JP3 2-3)**: Nucleo가 PD2로 Feather를 리셋한다. PD2는 NUCLEO-F103RB에서 CN7.4에만 나와 있고 솔더 브리지·ST-LINK·LED·버튼에 연결되지 않은 핀이다(UM1724 Table 27, 10). 펌웨어 규칙:
  - PD2는 **오픈드레인 출력**으로 설정하고 평상시 ODR = 1(하이임피던스)로 둔다. 리셋할 때만 Low 펄스를 낸다. Feather 쪽 풀업·리셋 버튼과 충돌하지 않는다.
  - Nucleo가 리셋되거나 펌웨어를 기록하는 동안 PD2는 입력(플로팅)이므로 Feather는 리셋되지 않는다.
  - PD2는 이 용도로 예약한다(다른 기능에 쓰지 않는다).
  - 리셋 핀의 실체는 Feather 기종마다 다르다(nRF52: nRESET, pin reset이 UICR에서 활성화되어 있어야 함 / M0: RESET / ESP32: EN). 모두 Low 액티브이지만 실물로 확인한다.
  - Nucleo만 꺼진 상태에서 Feather가 켜져 있으면 Feather 리셋 풀업 전류가 Nucleo PD2 보호 다이오드로 흘러 Feather가 리셋 상태에 머물 수 있다. 두 보드 전원을 함께 켜고 끈다.
- Nucleo의 D0/D1(PA3/PA2)은 ST-LINK 가상 COM(USART2)에 연결되어 있으므로, 코프로세서 UART는 USART1(PA9/PA10 = D8/D2)을 사용한다.
- 회로도에서 Feather 쪽 넷은 `FTH_RX`, `FTH_TX`, `FTH_~{RESET}`, `FTH_NRST_CTL`(PD2), `FTH_3V3`, `FTH_USB`, D4 애노드 쪽은 `USB_D4A`이다. `FTH_3V3`·`FTH_USB`에는 PWR_FLAG를 두었다(Feather가 전원을 공급하는 핀이므로).
- ⚠️ 코프로세서 모드에서도 Feather의 나머지 신호(A0–A5, SPI, SDA/SCL, DIO5/6/9–13)는 호스트 핀과 직접 연결된 상태이다. 한쪽 보드만 전원이 켜지면 신호 핀을 통해 역전원이 흐를 수 있으므로 두 보드의 전원을 함께 켜고 끈다.
- ℹ️ MS1.16(심볼상 NC)은 v0.9부터 /DIO2에 연결되어 있으며 Rev B에서도 그대로이다. 사용하는 Feather 보드에서 이 핀에 기능이 있는지 확인한다.

---

## 〰️ Rev B: A0/A1 안티앨리어싱 RC (선택 실장)

신호원(키패드 J2, W1/W2 점퍼 J4/J3)과 호스트 ADC 핀(UNO, Nucleo, Feather) 사이에 직렬 R과 GND로 가는 C 풋프린트를 넣었다.

| 채널 | 신호원 넷 → 호스트 넷 | 직렬 R (기본) | C to GND (기본) |
| :--- | :--- | :--- | :--- |
| A0 | `A0_IN` (J2.3, J4.2) → `A0` | R14 = 0 Ω | C3 = DNP (풋프린트만) |
| A1 | `A1_IN` (J3.2) → `A1` | R15 = 0 Ω | C4 = DNP (풋프린트만) |

- 기본 상태(0 Ω, C 미실장)는 v0.9와 전기적으로 같다.
- 차단 주파수 fc = 1 / (2π·R·C). 예: R = 1 kΩ, C = 100 nF → fc ≈ 1.59 kHz. 회로도의 C 값(100nF)은 자리 표시용이며 DNP로 지정되어 있다.
- 풋프린트: 0805 핸드솔더 (기존 R/C와 동일).

---

## 🎯 활용 (Use Cases)

v1.0(Rev B)은 한 장의 실드로 세 종류의 호스트 보드와 AD2 계측을 함께 다룰 수 있도록 구성했다. 점퍼 설정에 따라 아래 4가지 모드로 사용한다.

### 사용 가능한 모드

| 모드 | 점퍼 설정 | IOREF / 전원 | 비고 |
| :--- | :--- | :--- | :--- |
| ① UNO 단독 | 영향 없음 (기본 그대로) | IOREF 5 V, +5V·+3V3 = UNO | MS1 소켓은 비워 둔다 |
| ② Nucleo 단독 | 영향 없음 (기본 그대로) | IOREF 3.3 V, +5V·+3V3 = Nucleo | D0/D1(PA3/PA2)은 ST-LINK 가상 COM과 공유된다 |
| ③ Feather 단독 (호스트) | JP1–JP3 1-2, JP4·JP5 닫힘 | IOREF ≈ 2.9 V (D3 경유), +3V3 = Feather 3V, +5V = Feather USB → D4 | LiPo만으로 동작하면 +5V 레일이 없어 LCD·PWM·SPI_5V는 동작하지 않는다 |
| ④ Nucleo + Feather (코프로세서) | JP1–JP3 2-3, JP4·JP5 개방 | IOREF 3.3 V, 실드 전원 = Nucleo, Feather는 자체 USB/LiPo, GND만 공유 | USART1(PA9/PA10) 통신, PD2로 Feather 리셋 |

### 사용하면 안 되는 조합

| 조합 | 이유 |
| :--- | :--- |
| UNO + Nucleo | 둘 다 같은 Arduino 헤더 자리에 꽂히는 베이스 보드라 물리적으로 함께 쓸 수 없다 |
| UNO + Feather | A0–A5, SPI, I2C, DIO5/6/9–13이 레벨 시프터 없이 직결되어 UNO의 5 V 출력이 Feather의 3.3 V 핀에 들어간다. 코프로세서 점퍼로 바꿔도 UNO D8(5 V)이 Feather RX에 연결된다 |
| Nucleo + Feather를 호스트 점퍼(1-2/닫힘)로 사용 | 두 보드의 3.3 V 출력이 JP4로 병렬 연결되고, Feather USB 5 V가 D4를 거쳐 Nucleo +5V로 들어가며, DIO0/DIO1을 두 보드가 동시에 구동한다 |

### 실습 활용 예

| 실습 주제 | 사용 회로 | 모드 | 핵심 내용 |
| :--- | :--- | :--- | :--- |
| GPIO·타이밍 계측 | J10(AD2) DIO0–13, SDA/SCL | ①②③④ | AD2 로직 분석기(logic analyzer)로 호스트 핀 파형과 타이밍을 관찰한다 |
| ADC 샘플링과 엘리어싱(aliasing) | AD2 W1/W2 → J4/J3 → R14·C3 / R15·C4 → A0/A1 | ①②③ | C를 실장/미실장으로 바꿔 안티앨리어싱 필터 유무를 비교한다. fc = 1/(2π·R·C). 입력은 1 kΩ(R1/R2)과 BAT54S(D1/D2)로 IOREF–GND 범위에 클램프된다 |
| 아날로그 키패드 | J2 → A0_IN → A0 | ①②③ | 저항 분배(resistor ladder) 출력을 ADC 구간으로 판별한다. C3를 달면 정착 시간(τ = R_eq·C)만큼 디바운스를 늘려야 한다 |
| 양방향 레벨 시프터(level shifter) | Q1/Q2(I2C) → J5 LCD | ①②③④ | IOREF(5 / 3.3 / 2.9 V)에 따라 호스트 쪽과 5 V 쪽 파형을 AD2 오실로스코프로 비교한다 (NXP AN10441 구조) |
| 단방향 레벨 시프트 PWM | Q3/Q4 → J7/J8 (DIO3/DIO5) | ①②③④ | 5 V 서보를 3.3 V 호스트로 구동한다. 풀업(10 kΩ)에 의한 상승 시간 제한을 관찰한다 |
| 5 V SPI 장치 | U1 TXU0304 → J13 (DIO13/11/10, MISO ← DIO12) | ①②③④ | 고정 방향 레벨 변환기와 MISO 직렬 저항(R13 2.2 kΩ)의 역할을 다룬다 |
| 3.3 V SPI 장치 | J6 SPI_3V3 | ③ | J6 데이터 핀(4–6)은 Feather SPI(MS1.11–13)에만 연결되어 있어 Feather 호스트에서만 동작한다. CS는 DIO10이다 |
| 3.3 V I2C 센서 | J1 (+3V3, SDA/SCL) | ①②③④ | 호스트 공통 SDA/SCL 버스를 사용한다. 버스 풀업은 IOREF 쪽 4.7 kΩ(R5/R7)이다 |
| MCU 간 UART 통신 | JP1/JP2 2-3: PA9 → Feather RX, PA10 ← Feather TX | ④ | ST-LINK 가상 COM(USART2)과 별도로 USART1 채널을 쓴다. AD2로 DIO8(J10.15)·DIO2(J10.20)를 연결해 UART 프로토콜을 디코딩할 수 있다 |
| I2C 마스터/슬레이브 | 공유 SDA/SCL (Nucleo PB9/PB8 ↔ Feather SDA/SCL) | ④ | Nucleo를 마스터, Feather를 슬레이브 주소로 설정하면 회로 변경 없이 마스터-슬레이브 구조가 된다. J1·J5 장치와 주소가 겹치지 않게 한다 |
| 코프로세서 감시·리셋 | JP3 2-3: PD2(오픈드레인) → Feather RESET | ④ | Nucleo가 응답 없는 Feather를 리셋하는 감시(supervisor) 동작을 구현한다 |
| 무선 코프로세서 | Feather nRF52 Bluefruit + Nucleo | ④ | Nucleo가 측정한 데이터를 UART로 넘기고 Feather가 BLE로 전송하는 구조를 실습한다 |

### 운용 시 주의

- 기본 점퍼 상태(JP1–JP3 1-2, JP4·JP5 닫힘)는 ①②③ 모드에 공통이다. 점퍼를 바꾸는 경우는 ④ 모드뿐이므로, 학생용 보드는 쇼트 블록을 기본 위치에 끼운 상태로 배포한다.
- ④ 모드에서 Feather의 나머지 핀(A0–A5, SPI, SDA/SCL, DIO5/6/9–13)은 Nucleo 핀과 직결된 상태이다. Feather 펌웨어에서 이 핀들은 입력(하이임피던스)으로 두고, 한 핀은 한 보드만 구동한다.
- ④ 모드에서는 두 보드의 전원을 함께 켜고 끈다. 한쪽만 켜지면 신호 핀·리셋 핀을 통해 역전원(back-powering)이 생길 수 있다.
- MS1.16(심볼상 NC)은 /DIO2(PA10)에 연결되어 있다. 사용하는 Feather에서 이 핀에 기능이 있으면 ④ 모드에서 Feather TX와 충돌한다.
- ③ 모드의 IOREF는 약 2.9 V라 2N7002의 게이트 여유가 약 0.4 V이다(아래 "2N7002 게이트 여유" 참고). 저온 환경에서는 동작을 확인한다.

---

## 🔁 온보드 레벨 시프터 (On-board Level Shifters)

호스트 쪽 전압은 **IOREF**를 기준으로 하므로 5V 보드(UNO)와 3.3V 보드(Nucleo, Feather) 모두에서 규격에 맞는 신호 레벨이 나온다.

| 신호 | 회로 | 방향 |
| :--- | :--- | :--- |
| SDA, SCL → LCD | 2N7002 MOSFET (Q1, Q2), 호스트 쪽 풀업 4.7kΩ, 5V 쪽 풀업 4.7kΩ | 양방향 |
| DIO3, DIO5 → PWM | 2N7002 MOSFET (Q3, Q4), 풀업 10kΩ | IOREF → 5V |
| DIO13/11/10 → SCK/MOSI/CS (J13) | TXU0304 (U1), VCCA = IOREF, VCCB = +5V | 호스트 → 장치 |
| MISO ← DIO12 (J13) | TXU0304 (U1), 직렬 2.2kΩ(R13) | 장치 → 호스트 |

> **Feather 단독 사용 시 IOREF**: Feather에는 IOREF 핀이 없으므로 쇼트키 다이오드 **D3(1N5819HW)** 가 +3V3에서 IOREF로 전원을 공급한다. 이때 IOREF ≈ 3.3 V − Vf ≈ **2.9 V**이다. (v0.9 README의 "J12 IOREF 점퍼"와 커넥터 번호, I2C 5V 쪽 풀업(10kΩ → 실제 4.7kΩ), U1 VCCB(3.3V → 실제 +5V)는 회로도와 맞지 않아 Rev B README에서 바로잡았다.)

### 2N7002 게이트 여유 (IOREF ≈ 2.9 V)

Q1–Q4의 게이트는 IOREF에 연결되므로, 호스트 쪽이 Low일 때 V_GS ≈ IOREF ≈ 2.9 V이다.

| 제조사 데이터시트 | V_GS(th) (min / typ / max) | 조건 |
| :--- | :--- | :--- |
| onsemi 2N7000/2N7002/NDS7002A | 1.0 / 2.1 / **2.5 V** | V_DS = V_GS, I_D = 250 µA, 25 °C |
| Diodes Inc. 2N7002 | max **2.5 V** | 제품 페이지 사양 |
| Infineon 2N7002 | 1.5 / 2.1 / **2.5 V** | V_DS = V_GS, I_D = 250 µA |

- 최악의 경우(V_GS(th) = 2.5 V)에도 **약 0.4 V 여유**가 있어 동작은 하지만 여유가 작다. 문턱 전압은 온도가 낮을수록 올라가므로(음의 온도 계수) 저온에서는 여유가 더 줄어든다.
- R_DS(on)은 데이터시트에 V_GS = 4.5 V / 5 V / 10 V에서만 규정되어 있어 2.9 V에서의 값은 보증되지 않는다. 다만 풀업 전류가 약 1 mA 이하(5 V / 4.7 kΩ ≈ 1.06 mA)이므로 실제 사용에는 문제가 없을 것으로 본다.
- Rev B에서 회로는 바꾸지 않았다. 여유를 늘리려면 V_GS(th) max가 더 낮은 부품(예: onsemi 2N7002T, max 2.0 V)을 쓰는 방법이 있다.
- 출처: [onsemi 2N7000/2N7002/NDS7002A](https://www.onsemi.com/pub/Collateral/NDS7002A-D.PDF), [Diodes 2N7002](https://diodes.com/part/view/2N7002), [Infineon 2N7002](https://www.infineon.com/assets/row/public/documents/24/49/infineon-2n7002-datasheet-cn.pdf), [onsemi 2N7002T](https://www.onsemi.com/pdf/datasheet/2n7002t-d.pdf)

---

## 🛠️ PCB 반영 (Rev B)

Rev B 회로도를 PCB에 반영했다(2026-11-22). Rev B 반영 전 PCB는 `Experimental_Kit.kicad_pcb.before_revB`에 있다.

**작업 내용**

1. 넷리스트 반영: 새 풋프린트 9개(JP1–JP5, R14, R15, C3, C4)를 추가하고 패드 넷 10건(MS1.1/2/14/15/26, D4.2, J2.3, J3.2, J4.2, J11.4)을 변경했다.
2. 부품 배치: 기존 배선이 양면에 촘촘해서 스루홀 헤더를 둘 빈자리가 없었다. 그래서 헤더를 아래 위치에 두고 보드 전체를 다시 배선했다.
3. 전체 재배선: GND 동박(F.Cu, B.Cu)만 남기고 기존 트랙·비아를 모두 지운 뒤 Freerouting v2.5.0으로 자동배선했다. 넷클래스 규칙을 그대로 적용했다(Default 폭 0.3 mm·간격 0.2 mm, Power 폭 0.6 mm·간격 0.25 mm). GND는 동박과 별도로 폭 0.3 mm 트랙으로도 모든 핀을 연결했다.
4. 실크 정리: 풋프린트는 라이브러리 원본 그대로 두고 보드 문구만 손봤다.
   - JP5 옆 핀 라벨 `MISO/12`, `MOSI/~11`의 글자 폭을 0.7 mm로 줄였다(높이 0.8 mm 유지).
   - A1 NC 핀 라벨 `NC`를 세로로 세우고 0.8 mm로 줄였다(JP3와 겹침 해소).
   - "UNO Compatible" 외곽선 아랫변(y 101)을 x 89.4에서 끊어 R15와 겹치지 않게 했다.
   - B면 문구 `Dept. of EEC, HKNU / 26.10.30`을 JP3·JP4 패드를 피해 (104.5, 85.0)으로 옮겼다(Feather 아래 B면).
5. 배선 다듬기: 자동배선에서 생긴 패드 출구의 짧은 수직·수평 꺾임(예: A1.27/28 DIO12·DIO13)을 정리했다. 패드·비아·분기점 사이 트랙 사슬을 직선 또는 "직선+45°" 구간으로 바꾸되, 간격 규칙(Default 0.2 mm, Power 0.25 mm)을 만족할 때만 바꿨다. 36개 구간에서 선분이 160개에서 102개로 줄었다. 이어서 비아가 많거나 우회가 큰 55개 넷을 하나씩 지우고 다시 배선해, 비아가 늘지 않으면서 길이가 줄어드는 경우만 채택했다(Net-(J6-Pin_6) 비아 3→2, /A1_IN 11.5→9.5 mm, /A3 34.9→32.7 mm). 나머지 넷은 주변이 촘촘해 더 나은 경로가 없어 그대로 두었다.
6. 트랙 폭 통일: 자동배선이 좁은 곳에서 줄여 놓은 폭(신호 0.225 mm, 전원 0.36·0.45 mm)을 넷클래스 폭으로 맞췄다(신호 0.3 mm, Power 0.6 mm). 폭을 넓히면 간격이 부족해지는 DIO10·SPI_SCK 구간은 다시 배선했다. U1(TXU0304PW, 핀 간격 0.65 mm) 패드에 바로 붙는 출구 4곳(+5V 0.17 mm, IOREF 0.64 mm, SPI_MOSI 0.92 mm 길이)만 미세 피치 때문에 0.36/0.225 mm로 두었다.
7. GND 보강: v0.9의 GND 스티칭 비아 가운데 새 배선과 간격 규칙을 만족하는 위치에 비아를 다시 넣었다. 주변 배선 때문에 thermal spoke를 2개 이상 만들 수 없는 GND 핀 4개(J2.1, J12.32, J11.8, J10.12)는 동박 연결 방식을 직결(solid)로 바꿨다. 이 핀들은 납땜할 때 열이 동박으로 빠지므로 인두 온도를 조금 높게 잡는다.
8. 점퍼 모드 실크 표기(F.SilkS, 글자 높이 0.8 mm): JP1·JP2·JP3는 1번 핀 오른쪽에 `H`(HOST, 1-2 단락), 3번 핀 오른쪽에 `C`(COPRO, 2-3 단락)를 넣었다. JP4 오른쪽과 JP5 아래쪽에는 `C:OPEN`(COPRO 모드에서 개방)을 넣었다. 범례 `JP1-3 H=HOST C=COPRO / JP4,5 OPEN=COPRO`는 보드 아래쪽 (117.5, 104.0)에 두었다. Feather를 꽂으면 가려지는 영역과 패드·비아·기존 실크는 피했다.
9. J11·J12(CN7·CN10) 소켓 면 변경: F면에 두었던 `AD2_extension:PinSocket_2x19_P2.54mm_Vertical_Mirrored`를 표준 `Connector_PinSocket_2.54mm:PinSocket_2x19_P2.54mm_Vertical`로 바꿔 B면에 배치했다. 미러 풋프린트는 표준 소켓을 좌우 반전한 것과 패드 76개의 위치·번호가 모두 같아 동박·배선·GND 직결 설정(J11.8, J12.32)은 그대로이고, 소켓 외곽 실크·코트야드·Fab만 B면으로 옮겨졌다. 회로도 J11·J12의 Footprint 필드도 같은 이름으로 바꿨다. 변경 전 파일은 `*.before_socketB`에 있다.

| 부품 | 위치 (mm) | 면 | 비고 |
| :--- | :--- | :--- | :--- |
| JP1 (1×3) | x 98.6, 핀 y 81.5 / 84.1 / 86.6 | F | MS1.14 왼쪽. 2번 핀이 MS1.14와 같은 높이 |
| JP2 (1×3) | x 98.6, 핀 y 90.2 / 92.7 / 95.3 | F | JP1 아래 |
| JP3 (1×3) | x 92.5, 핀 y 54.5 / 57.0 / 59.5 | F | J11.4(PD2)와 MS1.1 사이 |
| JP4 (1×2) | x 97.5, 핀 y 54.5 / 57.0 | F | MS1.2 왼쪽 |
| JP5 (1×2) | x 127.0, 핀 y 62.0 / 64.5 | F | Feather 오른쪽 핀열 바깥, D4 옆 |
| R15 / C4 | (90.75, 100.75) / (85.5, 100.25) | F / B | A1 RC |
| R14 / C3 | (115.0, 109.5) / (116.0, 109.5) | B / F | A0 RC |

> ⚠️ v1.0 PCB의 배선은 v0.9와 완전히 다르다(자동배선). 부품 위치는 Rev B 부품 9개를 빼고 v0.9와 같다.

**남은 확인 사항 (KiCad GUI)**

- [ ] 배선을 눈으로 검토한다. 특히 +5V·+3V3 전원 경로와 AD2(J10) 쪽 신호 경로를 본다.
- [ ] Gerber를 새 날짜 폴더(`Fabrication/Gerber_YYYYMMDD`)로 출력한다. v1.0에서는 아직 Gerber를 만들지 않았다.

---

## ✅ 검증 결과 (kicad-cli 10.0.4)

| 항목 | 결과 |
| :--- | :--- |
| ERC (Rev B 회로도) | 위반 0건 (`ERC.rpt`) |
| DRC (Rev B PCB) | 오류 0건, 경고 0건, 미연결 0건 (`DRC.rpt`) |
| Schematic parity | 0건 |

---

## 🛠️ 여는 방법 (How to Open)

1. [KiCad](https://www.kicad.org/) 최신 버전(10.0 이상)을 설치한다.
2. `Experimental_Kit.kicad_pro`를 연다. 프로젝트 라이브러리(`sym-lib-table`, `fp-lib-table`)는 `${KIPRJMOD}` 상대경로라 자동으로 로드된다.
3. 추가 라이브러리는 [KiCad 라이브러리 저장소](https://github.com/sckim/KiCAD)를 참고한다.

---

*[메인 README.md로 돌아가기](../../../README.md)*
