# USB-HUB
USB-C PD USB 3.0 Hub

A compact USB 3.0 hub based on the TUSB8041 hub controller with USB-C Power Delivery, SD/microSD support, and per-port power protection.
I made this porject to make use of the empty USB-C 3.0 port on my laptop, and since my laptop does not have a SD reader, this hub would be useful.
Features
2× USB 3.0 Type-A ports
SD card reader
microSD card reader
USB-C upstream connection
USB Power Delivery (UPD350A)
USB-C orientation detection and lane switching
Per-port overcurrent protection
USB 3.0 SuperSpeed (5 Gbps)
# Architecture:
USB-C
│
UPD350A (PD Controller)
│
HD3SS3212 (USB-C Lane Mux)
│
TUSB8041 (USB 3.0 Hub)
├── USB 3.0 Port #1
├── USB 3.0 Port #2
├── GL823K SD Reader
└── GL823K microSD Reader
<img width="1327" height="831" alt="Screenshot 2026-09-07 213716" src="https://github.com/user-attachments/assets/291b7d56-cf7e-417a-8313-7645015c4b22" />

# Power System:
USB-C PD input (5–20V)
Buck converter → 5V rail
Buck converter → 3.3V rail
Buck converter → 1.8V rail
LDO → 1.1V rail (TUSB8041 core)
Protection
TPS2553 on each downstream USB port
900 mA current limit per port
Overcurrent fault reporting to TUSB8041
<img width="1312" height="682" alt="image" src="https://github.com/user-attachments/assets/a7f74a5e-d0e8-414c-b5ea-582ced969ca2" />

# Key Components:
Component	PurposeTUSB8041	USB 3.0 Hub Controller
UPD350A	USB-C PD & Orientation Detection
HD3SS3212	SuperSpeed Lane Multiplexer
TPS2553	Port Power Protection
GL823K	USB-to-SD Bridge
<img width="736" height="422" alt="image" src="https://github.com/user-attachments/assets/f3779cd3-a810-4452-aa48-86907d8c4b45" />

# Design Notes:
USB 3.0 differential pairs routed at 90 Ω differential impedance.
HD3SS3212 SEL pin driven by UPD350A orientation output.
TUSB8041 configured for individual port power control.
External 24 MHz crystal used for hub clock generation.
<img width="662" height="417" alt="image" src="https://github.com/user-attachments/assets/e93eb163-81ff-4733-85d3-b28cbdea1385" />


# Bill of Materials (BOM)

| Designator | Footprint | Qty | Value / Part Number | LCSC Part Number | Availability |
|:---|:---|---:|:---|:---|:---|
| C1, C28, C35, C36, C38, C4, C40, C6 | 0603 | 8 | 1 uF | — | — |
| C10, C11, C9 | 0603 | 3 | 0.2 uF | — | — |
| C12, C13, C14, C15, C16, C17, C18, C19, C20, C21, C22, C23 | 0402 | 12 | 0.1 uF | — | — |
| C2, C25, C27, C7 | 0805 | 4 | 100 nF | — | — |
| C24, C26, C8 | 0603 | 3 | 10 uF | — | — |
| C29 | 1206 | 1 | 63 nF | — | — |
| C3, C5 | 0402 | 2 | 2.2 uF | — | — |
| C30 | 0402 | 1 | 390 pF | — | — |
| C31 | 0805 | 1 | 18 nF | — | — |
| C32 | 0402 | 1 | 100 pF | — | — |
| C33 | 0402 | 1 | 120 pF | — | — |
| C34 | 0805 | 1 | 33 uF | — | — |
| C37, C39 | 0603 | 2 | 1uF | — | — |
| C41 | 0402 | 1 | 30pF | — | — |
| C42 | 0402 | 1 | 30 pF | — | — |
| C43 | 0603 | 1 | 10uF | — | — |
| C44 | 0805 | 1 | 0.1 uF | — | — |
| D1 | POWERDI-5_L5.4-W4.0-LS6.5-RD | 1 | PDS760-13 | [C96113](https://www.lcsc.com/product-detail/C96113.html) | — |
| L1 | IND-SMD_L6.7-W6.7_CDRH6D26HPNP-4R7PC | 1 | 10 uH | [C879413](https://www.lcsc.com/product-detail/C879413.html) | — |
| L2 | IND-SMD_L5.2-W5.2_MCW-0530 | 1 | 5.6 uH | [C181721](https://www.lcsc.com/product-detail/C181721.html) | — |
| L3 | IND-SMD_HMS0530-4R7M | 1 | HMS0530-100M | [C18734447](https://www.lcsc.com/product-detail/C18734447.html) | — |
| Q1 | TO-220AB-3_L10.4-W4.6-P2.54-L | 1 | CSD18534KCS | [C2867071](https://www.lcsc.com/product-detail/C2867071.html) | — |
| R1 | R0805 | 1 | 3.83K 1% | [C2933428](https://www.lcsc.com/product-detail/C2933428.html) | — |
| R10 | R0402 | 1 | 10K 1% | [C60490](https://www.lcsc.com/product-detail/C60490.html) | — |
| R11, R12, R13, R26, R33, R34, R6 | 0402 | 7 | 10K | — | — |
| R14 | 0402 | 1 | 7.87 K | — | — |
| R15 | 0402 | 1 | 11.3 | — | — |
| R16 | 0402 | 1 | 1K | — | — |
| R17 | 0603 | 1 | 86.6K | — | — |
| R18 | 0603 | 1 | 4.75K | — | — |
| R19 | 0603 | 1 | 365K | — | — |
| R2 | 1206 | 1 | 90K 1% | — | — |
| R20, R21, R24, R27, R4, R7 | 0402 | 6 | 100K | — | — |
| R22, R23, R25, R28 | 0603 | 4 | 27.4K | — | — |
| R29 | 0603 | 1 | 1M | — | — |
| R3 | 0402 | 1 | 10K 1% | — | — |
| R30, R31 | 0603 | 2 | 4.7K | — | — |
| R32 | 0603 | 1 | 9.53K 1% | — | — |
| R5 | 0603 | 1 | 22K | — | — |
| R8 | 0201 | 1 | 49.9K | — | — |
| R9 | R0402 | 1 | 90.9K 1% | [C163452](https://www.lcsc.com/product-detail/C163452.html) | — |
| SW1 | SW-SMD_L3.9-W3.0-P4.45 | 1 | Reset UPD350A | [C720477](https://www.lcsc.com/product-detail/C720477.html) | — |
| SW2 | SW-SMD_L3.9-W3.0-P4.45 | 1 | RST TUSB8041 | [C720477](https://www.lcsc.com/product-detail/C720477.html) | — |
| TF1 | TF-SMD_TF-CARD-H1.8 | 1 | Micro SD | [C7529389](https://www.lcsc.com/product-detail/C7529389.html) | — |
| U1 | QFN-64_L9.0-W9.0-P0.50-BL-EP6.0 | 1 | TUSB8041RGCR | [C486066](https://www.lcsc.com/product-detail/C486066.html) | — |
| U10 | MSOP-10_L3.0-W3.0-P0.50-LS5.0-BL-EP-1 | 1 | TPS40211DGQR | [C473356](https://www.lcsc.com/product-detail/C473356.html) | — |
| U11 | R1206 | 1 | 10 mOhm | [C7467248](https://www.lcsc.com/product-detail/C7467248.html) | — |
| U12, U14, U16, U9 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR | 4 | TPS2553DBVR | [C55266](https://www.lcsc.com/product-detail/C55266.html) | — |
| U13, U15 | SSOP-16_L4.9-W3.9-P0.64-LS6.0-BL | 2 | GL823K-HCY04 | [C284879](https://www.lcsc.com/product-detail/C284879.html) | — |
| U17 | CRYSTAL-SMD_L11.4-W4.7-LS12.7 | 1 | 24 MHz | [C1985775](https://www.lcsc.com/product-detail/C1985775.html) | 2 shortfall |
| U18 | TQFN-20_L4.5-W2.5-P0.50-BL-EP3.0 | 1 | HD3SS3212RKSR | [C129320](https://www.lcsc.com/product-detail/C129320.html) | 2 shortfall |
| U2 | VQFN-28_L4.0-W4.0-P0.40-BL-EP2.6 | 1 | UPD350A/Q8X | [C633318](https://www.lcsc.com/product-detail/C633318.html) | 2 shortfall |
| U3, U4 | SOT-563-6_L1.6-W1.2-P0.5-LS1.6-BL | 2 | TPS543021DRLR | [C53283878](https://www.lcsc.com/product-detail/C53283878.html) | — |
| U5 | X2SON-4_L1.0-W1.0-P0.65-TL-EP | 1 | TPS7A20115PDQNR | [C45431438](https://www.lcsc.com/product-detail/C45431438.html) | — |
| U6, U8 | USB-TH_USB3.0-A | 2 | HC-USB3.0-L168-WP | [C7501850](https://www.lcsc.com/product-detail/C7501850.html) | — |
| U7 | SD-SMD_HX-SD-CARD-11P | 1 | SD Reader | [C19189040](https://www.lcsc.com/product-detail/C19189040.html) | Not in stock for now |
| USB1 | USB-TYPE-C_CX60-24S-UNIT | 1 | CX60-24S-UNIT | [C5338340](https://www.lcsc.com/product-detail/C5338340.html) | — |

## JLCPCB Cost Breakdown

| Item | Cost |
|:---|---:|
| PCB (JLCONE) | $2.00 |
| PCBA | $160.96 |
| Additional Parts | $8.00 |
| Shipping (E-Post) | $17.79 |
| JLCPCBA Coupon | -$15.00 |
| **Grand Total** | **$173.75** |

<img width="1456" height="492" alt="image" src="https://github.com/user-attachments/assets/e6872499-e8e0-4ba6-890c-04c5d05ede71" />
(This screenshot shows 8$ for the pcb I know, but this is because I have used the website for the qoute and the website mentions a 2$ price if ordering through JLCONE)

