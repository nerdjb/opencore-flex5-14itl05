# شاشة اللمس، القلم والتاتش باد — Lenovo IdeaPad Flex 5 14ITL05 / 15ITL05

[English](TOUCH-PEN-TRACKPAD-GUIDE.md) | [العربية](TOUCH-PEN-TRACKPAD-GUIDE.ar.md)

كيف تجعل (وتُبقي) شاشة اللمس والقلم والتاتش باد تعمل على هذا اللابتوب مع الـ OpenCore EFI الموجود في هذا الريبو.

---

## 1. مكونات هذا الجهاز

| الجهاز | عقدة ACPI | كنترولر I2C | معرف HID | الدرايفر في هذا الـ EFI | الحالة |
|---|---|---|---|---|---|
| التاتش باد | `TPD0` | `I2C0` (PCI 0x15.0) | `ELAN06FA` | VoodooI2C + VoodooI2CHID Precision Touchpad | ✅ يعمل (لمس متعدد + إيماءات) |
| شاشة اللمس | `TPL1` | `I2C1` (PCI 0x15.1) | `WACF2200` | VoodooI2C + VoodooI2CHID Touchscreen | ✅ تعمل (لمس 10 نقاط) |
| القلم | (داخل `TPL1`) | نفسه | `WACF2200` (رقمي Wacom AES) | — لا يوجد — | ❌ غير مدعوم في macOS |
| الكيبورد | `PS2K` | PS/2 | — | VoodooPS2Controller | ✅ يعمل |

---

## 2. الحالة الحالية لهذا البناء (تم التحقق مباشرة)

سلسلة الأجهزة المسجّلة في النظام على تثبيت شغّال تكون هكذا:

```
TPD0 (IOName "ELAN06FA")
 └─ VoodooI2CHIDDevice
     └─ VoodooI2CPrecisionTouchpadHIDEventDriver   ← التاتش باد
         └─ VoodooInput (جهاز محاكاة)

TPL1 (IOName "WACF2200")
 └─ VoodooI2CHIDDevice
     └─ VoodooI2CTouchscreenHIDEventDriver        ← شاشة اللمس
         └─ VoodooInput (جهاز محاكاة)
```

لوحة WACF2200 تُبلّغ أيضاً عن القلم (صفحة HID 13)، لكن لا يوجد درايفر أحداث قلم يلتصق بها،
لذلك **إدخال القلم هو الشيء الوحيد الذي لا يعمل** (انظر القسم 6).

---

## 3. تحقق على تثبيتك بنفسك

```bash
# شاهد جهازي I2C HID وأي درايفر ارتبط بهما
ioreg -r -l -w0 | grep -E "ELAN06FA|WACF2200|VoodooI2C.*HIDEventDriver"

# شاهد عقد VoodooInput (registered = يرسل أحداثاً)
ioreg -rc VoodooInput

# تأكد أن كنترولرات I2C تعمل
ioreg -rc VoodooI2CController | grep -E "I2C[01]@|class"
```

فحوصات الواجهة الرسومية:
- **System Settings ← Trackpad**: إيماءات التاتش باد، النقر باللمس، التمرير الطبيعي.
- **System Settings ← Displays**: شاشة اللمس تعمل في أي تطبيق (اسحب النوافذ، انقر).
- مخرجات `ioreg` أعلاه هي الحقيقة؛ لا تحتاج لأداة معلومات النظام لأجهزة I2C.

---

## 4. ما الذي يجعلها تعمل (الملفات والإعدادات)

يجب أن تكون هذه **مفعّلة** في `EFI/OC/config.plist`:

**ACPI ← Add**
- `SSDT-GPI0.aml` — كنترولر GPIO الذي يستخدمه التاتش باد وشاشة اللمس.
- `SSDT-EC-TPID.aml` — يضبط `EC0.TPID = 0x02` حتى يعمل `TPD0._INI` على Darwin.
- `SSDT-TPD0.aml` — تجاوز `_STA`/`_CRS` ليربط Darwin جهاز `ELAN06FA` (التاتش باد).
- `SSDT-TPL1.aml` — نفس التجاوز لجهاز `WACF2200` (شاشة اللمس).
- `SSDT-BUS0.aml`, `SSDT-USBX.aml` — تسمية ناقل I2C / الطاقة (دعم).

**Kernel ← Add (بالترتيب)**
```
VoodooI2C.kext/Contents/PlugIns/VoodooI2CServices.kext
VoodooI2C.kext/Contents/PlugIns/VoodooGPIO.kext
VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext
VoodooI2C.kext
VoodooI2CHID.kext
VoodooPS2Controller.kext            (كيبورد احتياطي + تاتش باد إذا فشل I2C)
```

**NVRAM ← Add ← boot-args** يجب أن تحتوي على:
```
-vi2c-force-polling                 # مطلوب عندما لا يوجد IRQ لكنترولرات I2C
```
(هذا الـ EFI يحتويها أصلاً في `config.plist`).

إذا نسخت `VoodooI2C.kext` بدون PlugIns الخاصة به فلن يلتصق شيء — انسخ الحزمة كاملة.

---

## 5. ضبط التاتش باد

في **System Settings ← Trackpad**:
- **Tap to click**: فعّلها.
- **Natural scrolling**: حسب تفضيلك.
- **السحب بثلاثة أصابع**: Accessibility ← Pointer Control ← Trackpad Options ← Enable dragging with three fingers.
- **التمرير بإصبعين / التنقل بين الصفحات**: يعمل تلقائياً.

التاتش باد I2C يعطي لمساً متعدداً حقيقياً (بدون تحويله إلى ماوس بتمرير)، لذلك هذه الإعدادات
تتصرف مثل تاتش باد MacBook حقيقي. إذا كان التاتش باد يُستخدم كفأرة عادية، فدرايفر
Precision Touchpad لم يلتصق — راجع القسم 4 وأعد التشغيل.

---

## 6. القلم — الصورة الصادقة

- لوحة `WACF2200` في الـ Flex 5 هي رقمي **Wacom AES**؛ وقلم Lenovo الرقمي الذي يعمل في Windows هو نفس العتاد.
- لا يوجد مسار درايفر له هنا في macOS: VoodooI2CHID يقرأ اللوحة لكن **لا درايفر أحداث قلم يلتصق** (لن تجد عقدة `VoodooI2CStylusHIDEventDriver` في `ioreg`).
- هذا قيد معروف في VoodooI2CHID، وليس خطأ في الإعدادات. تغيير config.plist لن يصلحه.
- إذا كان القلم ضرورياً، استخدم **Windows أو Linux** للتطبيقات التي تحتاج الكتابة/الرسم — يعمل أصلاً هناك (Wacom AES).
- تابع فوركات VoodooI2CHID التي تضيف دعم القلم (ابحث في GitHub)؛ إذا ظهر واحد، استبدل الكيفت وجرّب.

---

## 7. إذا كان شيء مفقوداً — حل المشاكل

| العَرَض | الحل |
|---|---|
| التاتش باد/شاشة اللمس غير مكتشفين نهائياً | تأكد من تفعيل SSDT الأربعة في القسم 4؛ شغّل `ioreg -r -l -w0 \| grep -E "ELAN06FA\|WACF2200"`؛ امسح NVRAM مرة وأعد التشغيل |
| `ELAN06FA`/`WACF2200` موجودان لكن لا يوجد درايفر أحداث تحتهما | أعد إضافة حزمة `VoodooI2C.kext` كاملة بثلاثة PlugIns + `VoodooI2CHID.kext` |
| المؤشر يتحرك لكن الإيماءات لا تعمل | درايفر Precision Touchpad لم يلتصق؛ أعد التشغيل مع `-vi2c-force-polling` في boot-args |
| شاشة اللمس مقلوبة / مدورة | أقلع مع `NVRAM → Add → 7C436110-… → ForceDisplayRotationInEFI = 0`. متقدم: أضف `DisplayOrientation` (0–3) في `DeviceProperties` على `PciRoot(0x0)/Pci(0x15,0x1)` وجرّب |
| القلم لا يظهر في macOS | متوقع (انظر القسم 6). لا يوجد إصلاح إعدادات |
| التاتش باد يتجمد بعد النوم | تأكد من تفعيل `SSDT-USB-Reset`؛ عطّل "Wake on LAN" من BIOS |
| النقر المزدوج يعمل كزر أيمن | سلوك macOS طبيعي؛ اختر النقر بثلاثة أصابع حسب رغبتك في إعدادات Trackpad |

---

## 8. لماذا توجد نسخ `-GPIO`

`SSDT-TPD0-GPIO.aml` / `SSDT-TPL1-GPIO.aml` جداول بديلة يُعدَّل فيها `_CRS` لتثبيت GPIO
بدلاً من المقاطعة القادمة من DSDT. استخدمها فقط إذا كانت التجاوزات العادية لا تعطي أي مقاطعة
(يعمل التاتش باد بالاستطلاع لكن ببطء). وهي **غير مفعّلة** في الإعدادات الافتراضية.

---

## 9. اختبار سريع بعد أي تغيير

```bash
ioreg -rc VoodooI2CHIDDevice | grep -c "VoodooI2C.*HIDEventDriver"   # المطلوب ≥ 2
ioreg -rc VoodooInput | grep -c "VoodooInputSimulatorDevice"          # المطلوب ≥ 2
```

اثنان من كل نوع = التاتش باد وشاشة اللمس كلاهما يعملان.
