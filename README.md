<div align="center" dir="rtl">

# SonicCam-64 — دوربین آکوستیک فراصوت ۶۴ کاناله متن‌باز

**یک دوربین تصویربرداری صوتی و فراصوتی حرفه‌ای با ۶۴ میکروفون MEMS، پردازنده FPGA و فقط یک کابل USB-C — با هزینه ساخت حدود ۱۰۰ دلار!**

[![Hardware](https://img.shields.io/badge/Hardware-Open_Source-00c853?style=for-the-badge)](boards/main/)
[![Microphones](https://img.shields.io/badge/Array-64x_MEMS_Ultrasonic-2979ff?style=for-the-badge)](#مشخصات-فنی)
[![FPGA](https://img.shields.io/badge/FPGA-Cyclone_IV_E_(EP4CE10)-ff6d00?style=for-the-badge)](fpga/)
[![Interface](https://img.shields.io/badge/Cable-Single_USB--C-aa00ff?style=for-the-badge)](#معماری-سیستم)
[![BOM](https://img.shields.io/badge/Core_BOM-~%24100-00b8d4?style=for-the-badge)](#برآورد-هزینه-ساخت)
[![Platforms](https://img.shields.io/badge/Apps-Linux_%26_Android-37474f?style=for-the-badge)](#نرمافزارها-لینوکس-و-اندروید)

**🇮🇷 فارسی** | **[🇬🇧 English](README_EN.md)**

---

**[🛠️ راهنمای کامل ساخت و راه‌اندازی](docs/ASSEMBLY_AND_BRINGUP.md)** · **[📊 مشخصات فنی](#مشخصات-فنی)** · **[💰 هزینه ساخت](#برآورد-هزینه-ساخت)** · **[🧩 فایل‌های تولید PCB](mfg/main/)** · **[🖨️ فایل‌های قاب سه‌بعدی](mech/)** · **[📱 اپ اندروید](android/)**

</div>

---

<div dir="rtl">

شصت‌وچهار میکروفون فراصوت **MEMS** در یک چیدمان **مارپیچ ووگل (Vogel Spiral)** با قطر ۱۴۶ میلی‌متر اطراف یک لنز دوربین هم‌محور قرار گرفته‌اند. پردازنده **FPGA (Cyclone IV E `EP4CE10`)** صدای هم‌زمان ۶۴ کانال را با نرخ `96 kS/s` دریافت و بسته‌بندی می‌کند و جریان خام ۶۴ کاناله PCM (`12.7 MB/s`) را به‌همراه تصویر زنده دوربین نوری `720p UVC` از طریق **فقط یک کابل USB-C** مستقیماً به گوشی اندرویدی یا کامپیوتر لینوکسی می‌فرستد.

## 🎥 دمو زنده روی سخت‌افزار واقعی

این ویدیو به‌صورت مستقیم روی یک گوشی اندرویدی متصل به **SonicCam-64** با کابل USB-C OTG ضبط شده است (الگوریتم هم‌زمان C11 Functional Beamforming + دوربین هم‌محور `720p UVC` + طیف‌سنج زنده `0–48 kHz`):

</div>

<p align="center">
  <img src="docs/renders/soniccam_live_cat_demo.gif" alt="دمو زنده دوربین آکوستیک SonicCam-64 روی گوشی اندروید" width="760" />
</p>

<div align="center" dir="rtl">

**[▶️ مشاهده / دانلود ویدیو کامل 720p با صدا (`soniccam_live_cat_demo.mp4` — ۱۱ ثانیه)](https://github.com/poryarastegar813-boop/sonic_camera/raw/main/docs/renders/soniccam_live_cat_demo.mp4)**

### سخت‌افزار ساخته‌شده (نمونه واقعی درون قاب پرینت‌شده FDM)

</div>

| نمای جلو — آرایه ۶۴ میکروفون مشکی مات و لنز هم‌محور M12 | نمای پشت — قاب نازک سه‌تکه FDM، دسته ارگونومیک و یک کابل USB-C |
| :---: | :---: |
| ![نمای جلو دوربین آکوستیک SonicCam-64](docs/renders/soniccam_assembled_front_real.jpg) | ![نمای پشت دوربین آکوستیک SonicCam-64](docs/renders/soniccam_assembled_back_real.jpg) |

<div dir="rtl">

> [!NOTE]
> **تست‌شده روی سخت‌افزار واقعی:** تمام `64/64` میکروفون فعال (همدوسی فاز فرکانس پایین `0.92–0.99`)، انتقال پایدار `12.71 MB/s` با نرخ `96 kS/s` روی رابط Sync FT245 FIFO بدون حتی یک گسستگی یا سرریز (`0` sequence gaps / `0` FIFO overruns)، جبران‌سازی زنده سرعت صوت با سنسور دما و رطوبت `SHT40` و استریم هم‌زمان ویدیوی `720p UVC` از روی فقط یک کابل USB-C.

---

## 💡 چرا این پروژه انقلابی است؟

دوربین‌های آکوستیک فراصوت تجاری ۶۴ کاناله (مثل `Fluke ii900`، `HIKMICRO AI56` و `Sorama CAM64`) معمولاً بین **۴,۰۰۰ تا ۱۲,۰۰۰+ دلار** قیمت دارند و دسترسی به داده خام میکروفون‌ها را قفل می‌کنند.

**SonicCam-64** همان فیزیک آرایه ۶۴ میکروفونی را روی یک **برد ۴ لایه تک‌رو (Single-sided Assembly)** با حدود **۶۱.۶۵ دلار** قطعات الکترونیکی (**~۱۰۰ دلار** برای کل سر سنسور شامل برد، قطعات، دوربین نوری و پیچ‌ومهره) پیاده‌سازی می‌کند و موارد زیر را به‌صورت کاملاً متن‌باز در اختیارتان می‌گذارد:

- دسترسی مستقیم به **داده خام و فشرده‌نشده ۶۴ کانال `96 kS/s`**
- فایل‌های کامل طراحی مدار و برد در **KiCad 10** (`0` خطای ERC و `0` خطای DRC)
- فایل‌های آماده سفارش تولید: **Gerber**، **BOM**، **CPL** و فایل سه‌بعدی **STEP**
- کد منبع **Verilog** و فایل برنامه‌ریزی آماده **FPGA Bitstream (`soniccam.rbf`)**
- فایل‌های طراحی **قاب سه‌بعدی (STL / STEP)** در دو نسخه: سریع FDM و حرفه‌ای MJF
- اپلیکیشن آماده برای **اندروید (USB-OTG بدون نیاز به روت)** و **لینوکس (رابط وب زنده)**

---

## 🏗️ معماری سیستم

</div>

```mermaid
flowchart LR
    subgraph Array["آرایه ۶۴ میکروفون (مارپیچ ووگل)"]
        MICS["64× Knowles SPH0641LM4H-1<br/>PDM Ultrasonic MEMS"]
    end

    subgraph Core["پردازش و کنترل روی برد اصلی"]
        CLK["49.152 MHz Osc +<br/>CDCLVC1108 Buffer"]
        FPGA["Intel Cyclone IV E<br/>EP4CE10E22I7N<br/>(64-ch DDR PDM + CIC + FIFO)"]
        FT["FT232HL<br/>(Sync FT245 FIFO · 60 MHz)"]
        RP["RP2040 Supervisor<br/>(PIO FPGA Loader + Telemetry)"]
        FLASH["W25Q128JVSIQ<br/>16 MB Flash (soniccam.rbf)"]
        SHT["SHT40<br/>دما / رطوبت / سرعت صوت"]
        CAM["دوربین هم‌محور<br/>M12 UVC 1080p (J2)"]
        HUB["FE1.1S<br/>USB 2.0 HS Hub"]
    end

    subgraph Host["دستگاه میزبان"]
        APP["گوشی اندروید (USB-OTG)<br/>یا کامپیوتر لینوکس"]
    end

    CLK --> MICS
    CLK --> FPGA
    MICS -->|"64× PDM · 3.072 MHz"| FPGA
    FPGA -->|"132-byte frames · 12.7 MB/s"| FT
    FLASH --> RP
    RP -->|"8 MHz Passive Serial"| FPGA
    SHT -->|"I2C (0x44)"| RP
    FT --> HUB
    RP --> HUB
    CAM --> HUB
    HUB ==>|"یک کابل USB-C"| APP
```

<div dir="rtl">

---

## 📊 مشخصات فنی

</div>

| ویژگی | مشخصات دقیق |
| :--- | :--- |
| **آرایه میکروفون** | 64× `Knowles SPH0641LM4H-1` فراصوت Bottom-Port PDM MEMS در مارپیچ ووگل `146.2 mm` (دهانه آکوستیک حدود `140 mm` در سند طراحی) |
| **پهنای باند و نرخ نمونه‌برداری** | حدود `0.1 – 48 kHz` (کلاک PDM برابر `3.072 MHz` ← خروجی هم‌زمان ۶۴ کانال PCM با نرخ `96 kS/s` یا `48 kS/s`) |
| **تفکیک زاویه‌ای (Resolution)** | حدود `12°` در `10 kHz` · حدود `6°` در `20 kHz` · **حدود `3.0° × 3.7°` در `40 kHz`** (مناسب تشخیص نشت هوای فشرده، خلأ و کرونا) |
| **پردازنده FPGA** | Intel/Altera Cyclone IV E `EP4CE10E22I7N` (۱۰,۳۲۰ واحد منطقی، گیرنده ۶۴ کاناله DDR PDM، فیلتر CIC مرتبه ۳ و بافر ۱۶ کیلوبایتی) |
| **کنترلر و کالیبراسیون** | `RP2040` (بارگذاری خودکار بیت‌استریم FPGA هنگام روشن شدن از طریق PIO Passive Serial با سرعت `8 MHz`) + سنسور `SHT40` |
| **رابط تک‌کابل USB-C** | هاب USB 2.0 HS با چیپ `FE1.1S` برای ترکیب `FT232HL` (دیتای صدا)، `RP2040` (کنترل و دما) و دوربین هم‌محور M12 UVC (`J2`) |
| **برد مدار چاپی (PCB)** | هشت‌ضلعی `168 mm`، ۴ لایه FR-4، ضخامت `1.6 mm`، سولدرماسک مشکی مات، روکش `ENIG`، مونتاژ یک‌طرفه (Top)، صفحه GND یکپارچه در `In1.Cu` |
| **هزینه هسته سخت‌افزار** | **$61.65** قطعات PCBA (۲۷۵ قطعه) · **حدود $97–$103** کل سر سنسور (برد + قطعات + دوربین UVC + پیچ‌ومهره، در سفارش ۵ عددی) |

<div dir="rtl">

---

## 💰 برآورد هزینه ساخت

</div>

| بخش | توضیحات | هزینه تقریبی (هر دستگاه) |
| :--- | :--- | :---: |
| **قطعات الکترونیکی روی برد** | ۲۷۵ قطعه SMD شامل ۶۴ میکروفون، FPGA، FT232HL، RP2040 و… (فهرست کامل در [BOM](mfg/main/soniccam_main_bom.csv)) | **`$61.65`** |
| **ساخت برد ۴ لایه ENIG + مونتاژ** | تقسیم‌شده روی یک سفارش ۵ عددی برد (مونتاژ فقط سمت رو / Top) | **`~$18–$22`** |
| **دوربین هم‌محور M12 UVC** | ماژول ۳۲×۳۲ میلی‌متری USB 2.0 (تست‌شده با `Innomaker U20CAM-1080p-S1` یا مدل‌های OV2710 / IMX291) | **`~$12–$15`** |
| **پیچ‌ومهره، اینسرت و گسکت** | پیچ‌ها، اسپیسرهای M2، اینسرت برنجی و ورق فوم آکوستیک `0.5 mm` | **`~$5`** |
| **جمع کل هسته دستگاه** | **برد + قطعات + دوربین نوری + اتصالات** | **حدود `$97–$103`** |
| *قاب سه‌بعدی (اختیاری)* | پرینت صنعتی MJF PA12 یا پرینت خانگی FDM با PLA/PETG/ASA | `~$45` (MJF) / `~$6` (FDM) |

<div dir="rtl">

> [!TIP]
> **نسخه اقتصادی‌تر (~$45 قطعات):** اگر فقط محدوده شنیداری (`≤20 kHz`) مد نظرتان است، می‌توانید میکروفون‌های `SPH0641LM4H-1` (حدود `$0.50`) را با `MSM261DDB019` (حدود `$0.22`) جایگزین کنید. برای تشخیص نشت فراصوتی تا `80 kHz` همان `SPH0641LM4H-1` را نگه دارید.

---

## 🛠️ راهنمای ساخت سریع (گام‌به‌گام)

> برای جزئیات کامل، جداول پین‌آوت، لیست کامل ۲۷۵ قطعه، تست مولتی‌متر و دستورات دقیق، حتماً **[راهنمای کامل ساخت و راه‌اندازی (`docs/ASSEMBLY_AND_BRINGUP.md`)](docs/ASSEMBLY_AND_BRINGUP.md)** را بخوانید.

### گام ۱ — سفارش ساخت برد PCB و مونتاژ (PCBA)
فایل‌های زیر را از پوشه [mfg/main/](mfg/main/) مستقیماً در سایت سازنده برد (مثل JLCPCB) آپلود کنید:
- فایل گربر: [soniccam_main_gerbers.zip](mfg/main/soniccam_main_gerbers.zip)
- لیست قطعات (BOM): [soniccam_main_bom.csv](mfg/main/soniccam_main_bom.csv)
- مختصات مونتاژ (CPL): [soniccam_main_cpl.csv](mfg/main/soniccam_main_cpl.csv)

> تنظیمات برد: ۴ لایه، FR-4، ضخامت `1.6 mm`، سولدرماسک **مشکی مات (Matte Black)**، روکش **ENIG**، مونتاژ یک‌طرفه سمت **Top**.

### گام ۲ — اتصال و نصب دوربین هم‌محور M12 UVC (`J2`)
یک ماژول دوربین `32×32 mm` USB 2.0 (مثل `Innomaker U20CAM-1080p-S1` با ترتیب پایه `V M P G G`) را به هدر `J2` روی برد (`+5V, D-, D+, GND`) وصل کنید:
- **روش A (بدون لحیم‌کاری):** کابل آداپتور کوتاه ۵ پین `JST-PH 2.0 mm` به ۴ پین `JST-GH 1.25 mm` (اتصال مستقیم ۱ به ۱ بدون هیچ ضربدری!).
- **روش B (لحیم‌کاری مستقیم):** برداشتن هر دو کانکتور سفید و اتصال ۴ سیم کوتاه (رشته‌های `D+` و `D-` را کمی به هم بتابانید). جدول دقیق پین‌آوت و تست مولتی‌متر در **[مرحله ۲ راهنمای مونتاژ](docs/ASSEMBLY_AND_BRINGUP.md#مرحله-۲--سیمکشی-و-نصب-ماژول-دوربین-هممحور-m12-uvc)** آمده است.

### گام ۳ — پرینت سه‌بعدی قاب
دو گزینه آماده در پوشه [mech/](mech/) قرار دارد:
- **قاب نازک و سریع FDM ([mech/fdm_case/](mech/fdm_case/)):** چاپ یک‌صفحه‌ای (~۳.۷ ساعت، حدود ۱۷۳ گرم فیلامنت، بدون ساپورت و بدون نیاز به اینسرت حرارتی!). فقط `6× M3×12` پیچ و `6× M3` مهره شش‌گوش لازم است.
- **قاب کامل سه‌تکه MJF PA12 / FDM ([mech/](mech/)):** شامل `front_baffle`، `rear_shell` و `pistol_grip` با ۶۴ بوقک پخ‌دار و اینسرت‌های برنجی حرارتی.

### گام ۴ — فلش کردن فریمور `RP2040`، بارگذاری FPGA و تنظیم `FT232HL`
1. روی `RP2040` (درایو `RPI-RP2`) فایل رسمی MicroPython (`.uf2`) را کپی کنید.
2. فایل‌های `fw/rp2040/main.py` و بیت‌استریم آماده `fpga/output_files/soniccam.rbf` را با `mpremote` آپلود کنید — از این به بعد، FPGA در هر بار روشن شدن به‌صورت **خودکار** بوت می‌شود!
3. فقط یک‌بار EEPROM چیپ `FT232HL` را با اسکریپت `host/program_ft232h_eeprom.py --program` برنامه‌ریزی کنید.

> [!WARNING]
> **نکته حیاتی EEPROM:** پایه `ACBUS7` (`PWRSAV#`) روی این برد متصل نیست؛ بنابراین بایت `0x01` باید دقیقاً `0x00` باشد. **هرگز** از `FtdiEeprom.initialize()` در `pyftdi` به‌طور مستقیم روی EEPROM خام استفاده نکنید و حتماً اسکریپت [host/program_ft232h_eeprom.py](host/program_ft232h_eeprom.py) را اجرا کنید.

### گام ۵ — اجرای اپلیکیشن روی لینوکس یا اندروید

</div>

```bash
# ۱) محیط پایتون و پیش‌نیازها (در ریشه پروژه)
python3 -m venv .venv
source .venv/bin/activate
pip install mpremote pyftdi numpy matplotlib opencv-python

# ۲) بررسی سلامت ۶۴ میکروفون و تست لینک 96 kS/s
python host/soniccam_bringup.py --port /dev/ttyACM0 --mode 0 --gain 2

# ۳) اجرای رابط وب زنده دوربین آکوستیک (http://127.0.0.1:8765)
python host/soniccam_web.py --camera /dev/video0 --rp-port /dev/ttyACM0
```

<div dir="rtl">

---

## 💻 نرم‌افزارها (لینوکس و اندروید)

- **رابط وب زنده کامپیوتر ([`host/soniccam_web.py`](host/soniccam_web.py)):** اجرای زنده **Functional Beamforming** (`DAS` / `Sharp ν=6` / `Laser ν=10`) با سرعت حدود `~20 fps`، سیستم دو مرحله‌ای حذف نویز (`Noise Squelch`) برای تصویر شفاف در اتاق ساکت، طیف‌سنج زنده `0–48 kHz`، هم‌پوشانی تصویر دوربین `UVC` و تولیدکننده صوت تست چپ/راست روی آدرس `http://127.0.0.1:8765`.
- **اپلیکیشن مستقل اندروید USB-OTG ([`android/`](android/)):** قابل ساخت با `./android/build_apk.sh` (از طریق `podman` و Android NDK `27.3.13750724`)؛ ارتباط مستقیم و **بدون نیاز به روت** با `RP2040`، `FT232HL` و دوربین `UVC` (`usbdevfs` MJPEG)، اجرای Native C11 Functional Beamforming، پشتیبانی از حالت عمودی و افقی + پنهان‌کردن رابط کاربری با لمس صفحه، و ضبط ویدیوی هم‌زمان **H.264 MP4 + صدای AAC** مستقیم در گالری گوشی.
- **اسکریپت راه‌اندازی و تست سخت‌افزار ([`host/soniccam_bringup.py`](host/soniccam_bringup.py)):** بررسی خودکار سلامت هر ۶۴ میکروفون، تست لینک مصنوعی `96 kS/s` و سازگار با مختصات **Acoular** در فایل [docs/soniccam64_acoular_micgeom.xml](docs/soniccam64_acoular_micgeom.xml).

---

## 🖼️ اندازه‌گیری‌ها، طرح PCB و رندرهای سه‌بعدی

</div>

| دیاگرام عیب‌یابی ۶۴ میکروفون (96 kS/s) | طراحی ۴ لایه PCB |
| :---: | :---: |
| ![دیاگرام عیب‌یابی ۶۴ میکروفون](docs/renders/bringup_live_diagnostics.png) | ![طرح برد ۴ لایه SonicCam-64](docs/renders/soniccam_pcb_layout.png) |

| رندر قاب کامل MJF (نمای جلو) | رندر برد ۶۴ میکروفونی مونتاژشده |
| :---: | :---: |
| ![رندر جلو قاب کامل MJF](docs/renders/soniccam_enclosure_front_hero.png) | ![رندر برد مشکی مات ENIG](docs/renders/soniccam_pcb_hero.png) |

| رندر سمت آکوستیک برد (محل ۶۴ حفره) | شبیه‌سازی تابع PSF آرایه مارپیچ ووگل |
| :---: | :---: |
| ![سمت آکوستیک برد SonicCam-64](docs/renders/soniccam_pcb_baffle_side.png) | ![شبیه‌سازی PSF آرایه ۶۴ میکروفونی](docs/array_psf_simulation.png) |

<p align="center">
  <img src="docs/renders/soniccam_showcase_clean.png" alt="نمای منفجرشده سخت‌افزار و نقشه آکوستیک شبیه‌سازی‌شده SonicCam-64" width="900" />
</p>

<div dir="rtl">

*رندرهای محصول بالا مفهوم قاب کامل MJF و چیدمان اولیه را نشان می‌دهند؛ عکس‌های واقعی در بالای صفحه و فایل [soniccam_pcb_layout.png](docs/renders/soniccam_pcb_layout.png) مربوط به برد نهایی Rev 1 و قاب نازک FDM ساخته‌شده هستند.*

---

## 📂 ساختار مخزن

</div>

```text
boards/main/       پروژه کامل KiCad 10، شماتیک ۴ صفحه‌ای، PCB چهارلایه، سمبل‌ها و فوت‌پرینت‌ها
mfg/main/          خروجی‌های تولید: Gerber، BOM (۲۷۵ قطعه)، CPL، PDF شماتیک/برد، STEP و گزارش‌های ERC/DRC
fpga/              کد Verilog پردازنده Cyclone IV E، محدودیت‌های SDC، مولد پین و بیت‌استریم آماده soniccam.rbf
fw/rp2040/         فریمور MicroPython برای بارگذاری FPGA با PIO Passive Serial، کنترل SPI و سنسور SHT40
host/              برنامه‌ریز EEPROM چیپ FT232HL، ابزار تست ۶۴ میکروفون، نمایشگر OpenCV و وب‌اپ زنده
android/           سورس اپلیکیشن مستقل اندروید USB-OTG (موتور DSP بومی C11 + UVC MJPEG + ضبط MP4/AAC)
mech/              قاب سه‌تکه کامل MJF/FDM (فایل‌های .sc / .step) و قاب نازک و سریع FDM (در mech/fdm_case/)
docs/              راهنمای فارسی و انگلیسی ساخت و راه‌اندازی، فایل XML آکولار، نمودار PSF، عکس‌ها و دمو ویدیویی
README_EN.md       مستندات اصلی به زبان انگلیسی
```

<div dir="rtl">

---

## 🙏 قدردانی و منابع

- این مخزن نسخه مستندسازی‌شده و فارسی‌سازی‌شده پروژه متن‌باز **[jlcjak/sonic_camera](https://github.com/jlcjak/sonic_camera)** (ساخته‌شده با [Backplane](https://github.com/BackplaneWorks/Backplane)) است. تمامی حقوق طراحی سخت‌افزار، گیت‌ویر و نرم‌افزارهای اصلی متعلق به سازنده اصلی است.
- عکس پس‌زمینه صنعتی در نیمه راست تصویر `docs/renders/soniccam_showcase_clean.png`: فایل [File:Tērvete Biogas plant in Kroņauce (40).jpg](https://commons.wikimedia.org/wiki/File:T%C4%93rvete_Biogas_plant_in_Kro%C5%86auce_(40).jpg) اثر **Vasyatka1** تحت مجوز [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) (برش‌خورده، بدون رنگ و ترکیب‌شده با نقشه شبیه‌سازی‌شده Beamforming).

---

<div align="center">

**اگر این پروژه برای شما مفید بود، به مخزن اصلی در گیت‌هاب و این مخزن یک ستاره بدهید!** ⭐

</div>

</div>
