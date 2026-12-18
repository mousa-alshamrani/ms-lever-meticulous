# ms-lever-meticulous
M&amp;S Lever: True spring-lever physics profile for the Meticulous espresso machine, based on cumulative weight (Caffeine Hub collaboration).
# M&S Lever Profile (Meticulous)

**Applying Real Spring-Lever Physics to the Meticulous Espresso Machine**  
Developed through a collaborative initiative by **Caffeine Hub** (`caf-hub.com`) members: **slom** (Physical Data & Step Engineering) and **Mou** (Profile Architecture & JSON Implementation).

> **Official Article & Community Discussion:**  
> [Read the full guide and join the discussion on Caffeine Hub]([https://caf-hub.com/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv](https://caf-hub.com/en/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv))



## Profile Versions

The **M&S Lever** profile is now available in two versions to simulate different brew chamber sizes on spring-lever machines. Starting from **v1.2 / V1.2**, all flow limits have been removed (`limits: []`) so extraction is purely governed by pressure and puck resistance for a true spring-lever feel.

### 1. ( L ) — Large (`MS_Lever_L_v1.2.json`)
* **Concept:** Simulates larger brew chamber spring-lever machines.
* **Pressure Decline:** Decreases by **`0.1 bar`** per gram (finishes around **`5.8–6.0 bar`** at `36g`).
* **Ratio Flexibility:** You can adjust `final_weight` up to **`90ml / 93g`**.

### 2. ( M ) — Medium (`MS_Lever_M_V1.2.json`)
* **Concept:** Simulates smaller brew chamber spring-lever machines.
* **Pressure Decline:** Steeper decline of **`0.2 bar`** per gram (finishes around **`2.6–3.0 bar`** at `36g`).
* **Ratio Flexibility:** **Cannot be increased** beyond `36g` (as the profile reaches its end at `36g`), but **can be decreased** to lower ratios.

---

## Why M&S Lever?

Most existing lever-emulation profiles rely on **time** as the reference for pressure decline (e.g., dropping from 9 bar to 2 bar over a fixed 30 seconds regardless of grind size). In a real spring-lever machine, pressure is governed by **displaced water volume and chamber geometry** according to Hooke's Law:

$$P(V) = P_{\max} - \frac{k}{A^2} \cdot V$$

* **Small chamber / short spring:** Faster, sharper pressure decline.
* **Large chamber / long spring:** Slower, smoother pressure decline.
* **True grind control:** By triggering pressure decline using **cumulative weight (`V`)** rather than time, grinding finer slows down flow and naturally extends high pressure, while grinding coarser accelerates flow and drops pressure instantaneously.

## Profile Mechanics

* **Pre-infusion:** Constant `2.5 bar` until cumulative cup weight reaches `3.0 g`.
* **Spring Decline:** Ramp to `9.0 bar`, then step down by `0.1 bar` per `1.0 g` of cumulative weight gained.
* **Alignment:** Tested to match the physical curve and flow behavior of classic spring-lever machines (e.g., **Londinium** and **Nurri**).

## Installation

1. Download `MS_Lever_Meticulous.json` from this repository.
2. Import the file directly into the **Meticulous** app.

---

# بروفايل M&S Lever لمكينة Meticulous

**تطبيق فيزياء الليفر الحقيقية على مكينة Meticulous**  
ثمرة تعاون بين أعضاء منصة **كافيين هب (`caf-hub.com`)**: **سلوم** (المعطيات الفيزيائية وهندسة الخطوات) و**Mou** (بناء البروفايل وهيكلة ملفات الـ JSON).

> **الموضوع الرسمي والنقاش:**  
> [اقرأ الشرح الكامل وشارك تجربتك على كافيين هب](https://caf-hub.com/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv)

### الفكرة الأساسية
بعيداً عن المحاكاة التقليدية المعتمدة على الوقت، يربط بروفايل **M&S Lever** هبوط الضغط بـ **حجم الماء المزاح (الوزن التراكمي على الميزان)** وفق قانون هوك وحجم حجرة التخمير (Chamber Volume):

* **الترطيب (Pre-infusion):** ضغط ثابت `2.5 بار` حتى وصول الوزن التراكمي إلى `3.0 جرام`.
* **النزول المتدرج (Spring Decline):** الصعود إلى `9.0 بار` ثم الهبوط بمقدار `0.1 بار` مقابل كل `1.0 جرام` إضافي على الميزان، مما يجعل درجة الطحنة ومقاومة الكيكة هما المتحكم الفعلي في زمن وتدفق الاستخلاص.

  
## إصدارات البروفايل (Profile Versions)

تم تقسيم بروفايل **M&S Lever** إلى نسختين لمحاكاة أحجام حجرة الاستخلاص (Brew Chamber) المختلفة في مكائن الليفر (Spring-Lever)، مع تحديث **`V1.2`** الذي أزال حد التدفق (Flow Limit) ليعتمد الاستخلاص بشكل كامل على الضغط ومقاومة قرص البن لمحاكاة فيزياء الليفر الحقيقية.

### 1. نسخة ( L ) — Large (`MS_Lever_L_v1.2.json`)
* **الفكرة:** محاكاة مكائن الليفر ذات حجرة الاستخلاص الأكبر (Large Chamber).
* **انحدار الضغط:** ينزل الضغط تدريجياً بمقدار **`0.1 bar`** لكل جرام (ينتهي عند حوالي **`5.7 - 6.0 bar`** عند وزن `36g`).
* **الريشيو (الوزن النهائي):** مرن جداً؛ يمكنك تعديل الوزن النهائي (`final_weight`) وزيادة الريشيو حتى **`90ml / 93g`**.

### 2. نسخة ( M ) — Medium (`MS_Lever_M_V1.2.json`)
* **الفكرة:** محاكاة مكائن الليفر ذات حجرة الاستخلاص الأصغر (Medium/Compact Chamber).
* **انحدار الضغط:** ينزل الضغط بوتيرة أسرع بمقدار **`0.2 bar`** لكل جرام (ينتهي عند حدود **`2.6 - 3.0 bar`** عند وزن `36g`).
* **الريشيو (الوزن النهائي):** **لا يمكن زيادة الريشيو** عن `36g` (لانتهاء شوط البروفايل عند هذا الوزن)، ولكن **يمكن تقليله** لأقل من ذلك حسب الرغبة.

---

### مقارنة سريعة بين النسختين

| الميزة | M&S Lever L (`v1.2`) | M&S Lever M (`V1.2`) |
| :--- | :--- | :--- |
| **المحاكاة** | مكائن الليفر الكبيرة (Large Chamber) | مكائن الليفر الأصغر (Medium Chamber) |
| **معدل نزول الضغط** | `0.1 bar` لكل `1g` | `0.2 bar` لكل `1g` |
| **الضغط عند `36g`** | تقريباً `5.8 - 6.0 bar` | تقريباً `2.6 - 3.0 bar` |
| **الحد الأقصى للوزن** | حتى `90ml / 93g` | `36g` (لا يُمكن الزيادة) |
| **إمكانية تعديل الريشيو** | زيادة وتقليل | تقليل فقط |
| **حد التدفق (Flow Limit)** | بدون حد (مفتوح) | بدون حد (مفتوح) |

---

### سجل التحديثات (Changelog)
* **v1.2 / V1.2:**
  * إزالة حد التدفق (`limits: []`) من جميع المراحل لمحاكاة مكينة الليفر بشكل حقيقي.
  * إضافة نسخة **`M`** لمحاكاة مكائن الليفر ذات الشامبر الأصغر.
  * إعادة تسمية البروفايل السابق إلى نسخة **`L`**.

---

# Attribution & License

Created by **Slom** & **Mou** — **Caffeine Hub** (`https://caf-hub.com/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv`).  
Licensed under **CC BY-NC 4.0** (Free for personal use and sharing with clear attribution to the authors and original Caffeine Hub link; commercial use without permission is prohibited).

## الحقوق والترخيص
تم تطوير هذا العمل بواسطة **سلوم وموسى (Slom & Mou)** — **[كافيين هب (Caffeine Hub)](https://caf-hub.com/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv)**.

مرخّص بموجب **CC BY-NC 4.0** (متاح مجاناً للاستخدام الشخصي والمشاركة بشرط نسب العمل بوضوح للمؤلفين وإرفاق رابط المقال الأصلي في كافيين هب؛ ويُمنع الاستخدام التجاري دون إذن مسبق).
