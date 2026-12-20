# دليل الهاكنتوش — Lenovo IdeaPad Flex 5 14ITL05 / 15ITL05

[English](HACKINTOSH-GUIDE.md) | **العربية** · شاشة اللمس/القلم/التاتش باد: [EN](TOUCH-PEN-TRACKPAD-GUIDE.md) · [AR](TOUCH-PEN-TRACKPAD-GUIDE.ar.md)

**المنصة:** Intel Tiger Lake، معالج Core i5-1135G7 (4 أنوية / 8 خيوط)، كرت شاشة Intel Xe المدمج، ذاكرة 8 GB
**البوت لودر:** OpenCore (هذا الـ EFI)
**macOS:** الإصدار 26.x (عائلة Tahoe) — مُجرَّب على 26.7.4 (25G429)
**موديل SMBIOS المستخدم:** `MacBookPro16,2`

هذا الدليل يشرح كيف تثبّت macOS على هذا اللابتوب باستخدام الـ EFI المنظّف الموجود في هذا المجلد، وكيف تولّد **أرقام تسلسلية خاصة بك** (هذه النسخة لا تحتوي على أي أرقام).

---

## 1. محتويات الحزمة

```
EFI/
├── BOOT/
│   └── BOOTx64.efi              # نقطة الإقلاع الاحتياطية
└── OC/
    ├── OpenCore.efi             # البوت لودر
    ├── config.plist             # الإعدادات الرئيسية (تسريع كرت الشاشة مُفعّل)
    ├── config-daily.plist       # نسخة بديلة: SIP مفعّل جزئياً (csr 0x03080000)
    ├── config-fallback.plist    # نسخة بديلة: بدون تسريع كرت الشاشة (-wex-noaccel)
    ├── ACPI/                    # 15 ملف SSDT (انظر الجدول)
    ├── Drivers/                 # apfs_aligned, HfsPlus, OpenCanopy, OpenRuntime, ResetNvramEntry
    ├── Kexts/                   # 27 كيفت (انظر الجدول)
    └── Resources/               # ثيم OpenCanopy والخطوط
```

### جداول ACPI

| SSDT | الوظيفة |
|---|---|
| `SSDT-PLUG` | إدارة طاقة المعالج XCPM (`plugin-type=1`) |
| `SSDT-EC` | كنترولر EC وهمي (البطارية / `AppleACPIEC`) |
| `SSDT-EC-TPID` | يضبط `EC0.TPID = 0x02` حتى يعمل `TPD0._INI` على Darwin |
| `SSDT-RTCAWAC` | ساعة RTC عبر AWAC (مطلوب على Tiger Lake) |
| `SSDT-PNLF` | التحكم في إضاءة الشاشة (`AppleBacklight`) |
| `SSDT-USBX` | خصائص طاقة منافذ USB |
| `SSDT-USB-Reset` | إعادة ضبط USB عند الاستيقاظ |
| `SSDT-MCHC` | جهاز كنترولر الذاكرة |
| `SSDT-ALS0` | حساس إضاءة محيطية وهمي (السطوع التلقائي) |
| `SSDT-BUS0` | تسمية ناقل I2C |
| `SSDT-GPI0` | كنترولر GPIO لتاتش باد I2C |
| `SSDT-XOSI` | تمويه `_OSI` على أنه Windows |
| `SSDT-TPD0` | تجاوز `_STA`/`_CRS` لتاتش باد ELAN06FA على Darwin |
| `SSDT-TPL1` | تجاوز `_STA`/`_CRS` لشاشة اللمس WACF2200 على Darwin |
| `SSDT-TPD0-GPIO`، `SSDT-TPL1-GPIO` | نسخ بديلة بتثبيت GPIO (غير مُفعّلة) |

### الكيفتات (ترتيب التحميل مهم)

| Kext | الوظيفة |
|---|---|
| Lilu | إطار تعديل الكيفتات (يجب أن يكون الأول) |
| AMFIAnchor, AMFIAnchorInjector | إبقاء AMFI مفعّلاً؛ أساس الثقة لحزمة كرت الشاشة |
| AutoPkgInstaller | يثبّت الحزم الموضوعة في مجلد `AutoPkg` |
| AppleALC | الصوت (layout-id **100** لكوديك هذا الجهاز) |
| BTLEAdvFixup, BlueToolFixup | إعلانات Bluetooth LE / إصلاحات Broadcom وIntel |
| BrightnessKeys | أزرار السطوع (Fn) |
| ECEnabler | قراءة البطارية عبر حقول EC متعددة البايتات |
| ForbiddenItlwm | درايفر واي فاي Intel (فرع من itlwm — يحتاج تطبيق **HeliPort**) |
| IntelBluetoothFirmware | فرم وير بلوتوث Intel |
| NVMeFix | إدارة طاقة NVMe / إصلاحات |
| RestrictEvents | إخفاء رسائل المعالج/اللوحة غير المدعومة + اسم المعالج |
| VirtualSMC + SMCBatteryManager, SMCLightSensor, SMCProcessor, SMCSuperIO | محاكاة SMC، البطارية، حساس الإضاءة، حساسات المعالج والمراوح |
| SimpleHDA | صوت HDMI/DisplayPort |
| USBToolBox + UTBMap | خريطة منافذ USB لهذا الجهاز |
| VoodooI2C (+Services, GPIO, Input) + VoodooI2CHID | تاتش باد I2C + شاشة اللمس |
| VoodooPS2Controller (+Keyboard, Mouse, Trackpad) | كيبورد وتاتش باد PS/2 كاحتياطي |
| WhateverXe | دعم كرت شاشة Intel Xe |
| XHCI-unsupported | تعريفات إضافية لكنترولرات XHCI |
| YogaSMC | خصائص Lenovo: وضع حفظ البطارية، أزرار Fn، الحرارة |

### الدرايفرات

`OpenRuntime.efi` (أساسي)، `OpenCanopy.efi` (واجهة إقلاع رسومية)، `HfsPlus.efi` (أقسام HFS+)، `apfs_aligned.efi` (درايفر APFS مع إصلاح المحاذاة)، `ResetNvramEntry.efi` (خيار مسح NVRAM في قائمة الإقلاع).

---

## 2. قبل أن تبدأ

**ما تحتاجه:**
- فلاشة USB بسعة 16 GB أو أكثر (سيتم مسح كل ما فيها)
- جهاز Mac شغّال (حقيقي أو هاكنتوش آخر) لإنشاء الفلاشة — أو جهاز Linux/Windows مع صورة استرداد macOS
- أرقام SMBIOS خاصة بك (القسم 5) — **لا تستخدم أبداً** أرقام شخص آخر
- حوالي ساعة إلى ساعتين

**اعمل نسخة احتياطية لكل شيء مهم.** تثبيت macOS يمسح القرص الهدف.

---

## 3. إعدادات BIOS (InsydeH2O)

ادخل للـ BIOS بزر **F2** (أو زر Novo ← BIOS Setup). بعض الخيارات تكون مخفية حتى تضع كلمة مرور مشرف (Supervisor Password).

| الإعداد | القيمة |
|---|---|
| Security ← Secure Boot | **Disabled** |
| Boot ← Boot Mode | **UEFI** (بدون CSM/Legacy) |
| Boot ← Fast Boot | **Disabled** |
| Boot ← USB Boot | **Enabled** |
| Configuration ← SATA Controller Mode | **AHCI** (إذا كان الخيار موجوداً) |
| Configuration ← Wireless LAN | **Enabled** |
| Configuration ← DVMT Pre-Allocated | **64 MB** (إذا كان متاحاً) |
| Intel VT-d | يمكن تركه **Enabled** — الإعدادات تحتوي أصلاً على `DisableIoMapper` |
| Intel SGX / TXT / PTT | اختياري: **Disabled** (يقلل المشاكل) |
| CFG Lock | يمكن تركه **Locked** — الإعدادات تحتوي أصلاً على `AppleXcpmCfgLock` |

احفظ واخرج (F10).

---

## 4. إنشاء فلاشة التثبيت

### 4.1 تحميل macOS

على جهاز Mac شغّال، نزّل مثبّت macOS الكامل من App Store (ابحث عن الإصدار الذي تريده). أو استخدم `macrecovery` من أدوات OpenCore لتحميل صورة الاسترداد.

### 4.2 كتابة الفلاشة

```bash
diskutil list                       # اعرف رقم فلاشتك، مثلاً disk5
diskutil eraseDisk APFS USB /dev/disk5

sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia \
     --volume /Volumes/USB
```

(غيّر اسم التطبيق حسب المثبّت الذي حمّلته.)

### 4.3 نسخ هذا الـ EFI إلى قسم EFI في الفلاشة

```bash
diskutil list                       # الفلاشة الآن باسم "Install macOS ..."، سجّل رقم diskN
sudo diskutil mount diskNs1         # تُركّب على /Volumes/EFI

# انسخ مجلد EFI (الذي يحتوي BOOT و OC)
cp -R /path/to/opencore-flex5/EFI /Volumes/EFI/

sudo diskutil unmount /Volumes/EFI
```

النتيجة على الفلاشة: `EFI/BOOT/BOOTx64.efi` و `EFI/OC/...`.

---

## 5. توليد SMBIOS خاص بك (مطلوب)

هذا الـ EFI المشترك يحتوي على **قيم مؤقتة**:

```
SystemSerialNumber = XXXXXXXXXXXX
MLB                = XXXXXXXXXXXXXXXXX
SystemUUID         = 00000000-0000-0000-0000-000000000000
ROM                = 00:00:00:00:00:00
```

macOS سيقلع بهذه القيم، لكن iMessage وFaceTime وApp Store وiCloud لن تعمل بشكل موثوق — ويجب ألا تستخدم أرقام شخص آخر.

### 5.1 احصل على رقم تسلسلي

استخدم **GenSMBIOS** (موجود في `~/GenSMBIOS` على الجهاز المصدر):

```bash
cd ~/GenSMBIOS
./GenSMBIOS.command
# 1 → Install/Update macserial
# 3 → Generate SMBIOS
# Model: MacBookPro16,2
# ولّد 5–10 خيارات واحتفظ بالنتيجة
```

### 5.2 تأكد أن الرقم غير مستخدم

افتح <https://checkcoverage.apple.com> وأدخل الرقم التسلسلي. المطلوب **"invalid serial"** — أي أنه غير مملوك لأحد. إذا ظهر جهاز Mac حقيقي بضمان، اختر رقماً آخر.

### 5.3 اضبط قيمة ROM

`ROM` يجب أن يكون عنوان MAC لكارت الإيثرنت/الواي فاي الخاص بك، مكتوباً كـ 6 بايتات، مثلاً `A4:BB:6D:11:22:33` ← `A4BB6D112233`.

اعرف عنوانك (على macOS): `ifconfig en0 | grep ether`

### 5.4 أدخل القيم في الإعدادات

عدّل `EFI/OC/config.plist` ببرنامج **ProperTree** أو **OCAT**، قسم `PlatformInfo → Generic`:

| المفتاح | القيمة |
|---|---|
| `SystemProductName` | `MacBookPro16,2` (اتركه) |
| `SystemSerialNumber` | الرقم التسلسلي الذي ولّدته |
| `MLB` | الـ MLB الذي ولّدته |
| `SystemUUID` | الـ UUID الذي ولّدته |
| `ROM` | عنوان MAC كـ 6 بايتات (نوع data) |

طبّق هذا على الإعدادات التي ستقلع بها (`config.plist` أو النسخ البديلة).

---

## 6. التحقق والإقلاع

### 6.1 تحقق من الإعدادات

```bash
# ocvalidate يأتي مع OpenCore (Utilities/ocvalidate)
./ocvalidate /Volumes/EFI/EFI/OC/config.plist
```

يجب أن يظهر `No issues found`. برنامج OCAT يعمل نفس الشيء بواجهة رسومية ويتحقق أيضاً من إصدارات الكيفتات والدرايفرات.

### 6.2 الإقلاع من الفلاشة

1. أدخل الفلاشة، شغّل الجهاز، اضغط **F12** لقائمة الإقلاع (أو زر Novo ← Boot Menu).
2. اختر **EFI USB Device** أو `OpenCore`.
3. اختر **Install macOS …** من قائمة OpenCore.
4. خيارات الإقلاع تحتوي على `-v` (وضع تفصيلي) بشكل مقصود — سترى نصوصاً تتحرك على الشاشة. هذا طبيعي.

### 6.3 التثبيت

1. في شاشة الاسترداد Recovery افتح **Disk Utility**.
2. أظهر كل الأجهزة (⌘2)، اختر **القرص الداخلي SSD**، واضغط **Erase**:
   - الاسم: `Macintosh HD`
   - الصيغة: **APFS**
   - المخطط: **GUID Partition Map**
3. أغلق Disk Utility ← **Install macOS** ← اختر القرص.
4. الجهاز سيعيد التشغيل عدة مرات. في كل مرة أقلع من الفلاشة واختر المدخل الظاهر:
   - `macOS Installer` (أثناء التثبيت)
   - `Macintosh HD` (بعد انتهاء التثبيت)

التثبيت يستغرق عادة من 30 إلى 60 دقيقة.

---

## 7. بعد التثبيت

### 7.1 انقل الـ EFI إلى القرص الداخلي

انسخ مجلد `EFI` الشغّال أولاً لمكان ما (مثلاً `~/Desktop/EFI-backup`)، ثم:

```bash
diskutil list                       # اعرف EFI للقرص الداخلي، عادة disk0s1
sudo diskutil mount disk0s1         # تُركّب على /Volumes/EFI

sudo rm -rf /Volumes/EFI/EFI                        # احذف البوت لودر القديم
sudo cp -R ~/Desktop/EFI-backup/EFI /Volumes/EFI/   # انسخ الـ EFI الشغّال
sudo diskutil unmount /Volumes/EFI
```

احتفظ بالنسخة في `~/Desktop/EFI-backup` — هذه نسختك للاسترداد إذا تعطّل الـ EFI الداخلي يوماً ما.

### 7.2 اختياري: اجعل OpenCore يصمد بعد مسح NVRAM

في `Misc → Boot`: اضبط `LauncherOption = Full`، ثم أقلع مرة واحدة واستخدم خيار "Reset NVRAM" من القائمة. هذا يعيد إضافة مدخل الإقلاع إذا مسحه الفرم وير.

### 7.3 تفعيل كرت الشاشة / التحقق من التسريع

الإعدادات الرئيسية `config.plist` تُقلع مع تسريع كرت الشاشة. تحقق عبر:

```bash
system_profiler SPDisplaysDataType | head -20    # يجب أن يظهر كرت الشاشة المدمج مع دعم Metal
```

إذا ظهرت شاشة سوداء أو علّق الجهاز أثناء الإقلاع، استخدم `config-fallback.plist` (يُقلع مع `-wex-noaccel`)، ثم عالج إعدادات كرت الشاشة.

### 7.4 الواي فاي

`ForbiddenItlwm` هو درايفر من عائلة **itlwm**: ثبّت تطبيق **HeliPort** للاتصال بالشبكات (لا توجد قائمة واي فاي أصلية في النظام). البلوتوث يتولاه `IntelBluetoothFirmware` + `BlueToolFixup`.

### 7.5 تسجيل الدخول لخدمات Apple

فقط بعد إتمام القسم 5 والتأكد من أن الرقم التسلسلي سليم:
1. سجّل الدخول إلى iCloud ← اختبر iMessage/FaceTime.
2. إذا فشل التنشيط، امسح NVRAM مرة واحدة (Reset NVRAM من القائمة) وأعد المحاولة.

### 7.6 تحسين تجربة الإقلاع

- احذف `-v` من `NVRAM → Add → 7C436110-… → boot-args` (ومدخل `boot-args`) لإخفاء النصوص التفصيلية.
- `Misc → Debug → Target = 3` في هذه النسخة يعني أن OpenCore لم يعد يكتب ملفات `opencore-*.txt` على الـ ESP. ارفعه إلى `67` مؤقتاً إذا احتجت تشخيص المشاكل.
- اترك `SecureBootModel = Disabled` إلا إذا كنت تعرف أنك تحتاجه.

---

## 8. نسخ الإعدادات (config variants)

| الملف | الاستخدام |
|---|---|
| `config.plist` | الإقلاع العادي مع تسريع كامل |
| `config-daily.plist` | SIP مفعّل جزئياً (`csr-active-config 0x03080000`) |
| `config-fallback.plist` | بدون تسريع كرت الشاشة (`-wex-noaccel`)، لحل المشاكل |

للتبديل: أعد تسمية الملف المختار إلى `config.plist` (مع الاحتفاظ بنسخة احتياطية من الأصلي).

---

## 9. حل المشاكل

| العَرَض | الحل |
|---|---|
| التوقف عند `EXITBS:START` | تحقق من `Booter → Quirks`: `DevirtualiseMmio`، `EnableWriteUnprotector`، `SetupVirtualMap` |
| التوقف عند `[EB|#LOG:EXITBS:START]` مع أخطاء USB | جرّب منفذ USB آخر (منفذ USB 2.0 إن وجد)، وأعد فحص `UTBMap` |
| Kernel panic في WhateverXe | أقلع بـ `config-fallback.plist`؛ راجع `framebuffer-stolenmem` وإعداد DVMT في BIOS |
| لا إضاءة / شاشة سوداء بعد الإقلاع | تأكد أن `SSDT-PNLF` مفعّل وأن `-igfxdvmt` موجود في boot-args |
| التاتش باد لا يعمل | تأكد من تفعيل `SSDT-GPI0` و`SSDT-TPD0` و`SSDT-EC-TPID`؛ راجع تثبيت GPIO في `VoodooI2C` |
| شاشة اللمس لا تعمل | `SSDT-TPL1` + `VoodooI2CHID`؛ جرّب نسخ `-GPIO` |
| لا صوت | `layout-id 100` في `DeviceProperties`؛ جرّب layouts أخرى مع AppleALC |
| نسبة البطارية غير ظاهرة | `SMCBatteryManager` + `ECEnabler` + `SSDT-EC` |
| البلوتوث غير موجود | `IntelBluetoothFirmware` + `BlueToolFixup`؛ يحتاج خريطة USB صحيحة |
| الجهاز يستيقظ فوراً من النوم | عطّل Wake-on-LAN/USB من BIOS، وراجع `SSDT-USB-Reset` |
| خدمات Apple ترفض تسجيل الدخول | أعد توليد serial/MLB/UUID، وتأكد أن `ROM` = عنوان MAC الحقيقي، ثم امسح NVRAM |

احتفظ **بالفلاشة الشغّالة** حتى تتأكد من عمل الـ EFI الداخلي.

---

## 10. القيود المعروفة على هذا الجهاز

- **واي فاي Intel**: يعمل فقط عبر `itlwm`/HeliPort — بدون AirDrop أو Handoff أو Continuity أو قائمة واي فاي أصلية.
- **DRM**: تشغيل Netflix/Apple TV+ في Safari قد لا يعمل (حماية DRM العتادية غير متاحة).
- **بصمة الإصبع**: غير مدعومة في macOS.
- **Thunderbolt/USB4**: غير مدعوم.
- **قارئ كروت SD**: قد لا يعمل حسب الكنترولر.
- **شاشة اللمس**: لمس متعدد أساسي عبر VoodooI2CHID، بدون مزايا Apple Pencil.
- **النوم/الإسبات**: عادة يحتاج ضبطاً؛ الإسبات معطّل (`HibernateMode = None`).

---

## 11. ملاحظات قانونية ومشاركة

- هذه الحزمة **لا تحتوي أي برامج من Apple** (لا مثبّت macOS ولا كيفتات Apple).
- **لا تحتوي أي أرقام تسلسلية أو MLB أو UUID أو عنوان MAC** — كلها استُبدلت بقيم مؤقتة (انظر `SANITIZATION-REPORT.md`).
- لا تشارك أرقام SMBIOS الخاصة بشخص آخر. كل مستخدم يولّد أرقامه بنفسه.
- تثبيت macOS على عتاد غير Apple يخالف اتفاقية ترخيص Apple في بعض الدول؛ أنت مسؤول عن طريقة استخدامك لهذه الحزمة.

---

## 12. تحقق من التنظيف بنفسك

```bash
cd opencore-flex5
plutil -p EFI/OC/config.plist | grep -E "SystemSerialNumber|MLB|SystemUUID|ROM"
grep -ra -E "C02[A-Z0-9]{9}|[0-9A-F]{17}" EFI/OC/config*.plist ; echo "exit=$? (1 = clean)"
```

الناتج المتوقع: `XXXXXXXXXXXX`، `XXXXXXXXXXXXXXXXX`، UUID كله أصفار، و6 بايتات أصفار، ولا توجد أي نصوص تشبه الأرقام التسلسلية أو الـ MLB في أي مكان.
