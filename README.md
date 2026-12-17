# ms-lever-meticulous
M&amp;S Lever: True spring-lever physics profile for the Meticulous espresso machine, based on cumulative weight (Caffeine Hub collaboration).
# M&S Lever Profile (Meticulous)

**Applying Real Spring-Lever Physics to the Meticulous Espresso Machine**  
Developed through a collaborative initiative by **Caffeine Hub** (`caf-hub.com`) members: **Sallooum** (Physical Data & Step Engineering) and **Mou** (Profile Architecture & JSON Implementation).

> **Official Article & Community Discussion:**  
> [Read the full guide and join the discussion on Caffeine Hub]([https://caf-hub.com/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv](https://caf-hub.com/en/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv))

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

---

# Attribution & License

Created by **Sallooum** & **Mou** — **Caffeine Hub** (`https://caf-hub.com/articles/brofayl-ms-lever-ttbyk-fyzyaaa-allyfr-alhkyky-aal-mkyn-meticulous-7tDgTv`).  
Licensed under **CC BY-NC 4.0** (Free for personal use and sharing with clear attribution to the authors and original Caffeine Hub link; commercial use without permission is prohibited).
