# مخبر الذكاء الصنعي

محاكٍ تفاعلي لمادة مبادئ الذكاء الصنعي، بقسميها العملي والنظري. كل مثال محلول خطوة خطوة، ثم يُجرَّب، ثم يُتدرَّب عليه باليد، ثم تظهر ورقة الإجابة. وفيه دفتر Python يعمل داخل الصفحة. يعمل على الهاتف والآيباد والحاسوب، بلا تنزيل ولا تسجيل.

**الموقع:** https://iha1a.github.io/ai-simulator/

![مخبر الذكاء الصنعي](screenshot.jpg)

## المحتوى

‏222 مثالًا في 32 موضوعًا.

| القسم العملي | القسم النظري |
|---|---|
| البرمجة المنطقية بلغة Prolog | منطق الفرضيات وجداول الحقيقة |
| أساسيات Python وGoogle Colab | الشكل النظامي CNF والاستتباع |
| استيراد المكتبات وجداول pandas | الاستدلال الأمامي والحل بالنقض |
| القيم المفقودة والمتطرفة والمتكررة | منطق الدرجة الأولى والتوحيد |
| العلاقات والمخططات والاستعلام | التصنيف والانحدار ومقاييسهما |
| التوقع الخطي، وأخطاء الكود | التعلم غير الخاضع للإشراف، والشبكات العصبونية |

ومعها:

- **المختبر:** دفتر Python، وبرنامج Prolog، وآلة المنطق، والتوحيد، والبراهين.
- **الدورات:** نماذج امتحانات عملية ونظرية، ومع كل سؤال سبب الجواب.

## كيف يعمل

- **التصحيح بالناتج:** يُنفَّذ الكود المكتوب ويُقارَن ناتجه بالمطلوب، فكل طريقة صحيحة مقبولة. وتُقارَن صيغ منطق الفرضيات بالتكافؤ المنطقي.
- **الخطأ يُشرح بسببه:** تظهر رسالة الخطأ كما في Python، ومعها السطر والسبب وطريقة الإصلاح.

## التقنية

- ‏HTML وCSS وJavaScript بلا مكتبات ولا خادم.
- مفسّرا Python وProlog مصغّران، كُتبا للمحاكي بلغة JavaScript، ويغطيان أوامر المقرر لا اللغة كلها.
- الصور المجسّمة مرسومة في Blender، وتجميع الملفات بلغة Python.
- التقدّم يُحفظ في المتصفح نفسه (localStorage)، ولا يُرسل إلى أي مكان.
- تطبيق ويب قابل للتثبيت، ويعمل بلا إنترنت بعد أول فتح.

## التشغيل

| الطريقة | كيف |
|---|---|
| **الموقع** | فتح الرابط. وللإضافة إلى الشاشة الرئيسية: زر المشاركة في Safari، أو القائمة ⋮ في Chrome. |
| **ملف واحد** | تنزيل [ai-simulator.html](ai-simulator.html) وفتحه في متصفح الحاسوب. يعمل بلا إنترنت. |

## ملاحظات

- المحاكي للتعلّم والتدريب، ولا يغني عن المحاضرات.
- الملف `data.csv` ملف تدريب بأعمدة ملف المحاضرة نفسها، وقد تختلف أرقامه قليلًا عنه.
- الخطان Amiri وIBM Plex برخصة SIL Open Font License، ونصّاها في المستودع.

محاكيات أخرى: [مخبر الشبكات](https://iha1a.github.io/networks-simulator/) · [مخبر الأتومات](https://iha1a.github.io/automata-simulator/) · [محاكي Java](https://iha1a.github.io/java-simulator/) · [لوحة الاتصالات Y-0024](https://iha1a.github.io/y0024-simulator/)

---

## English

**AI Lab** is an interactive simulator for an introductory artificial intelligence course, in Arabic. Every example is solved step by step, then tried, practised by hand and written as an exam answer.

- 222 worked examples in 32 topics: Prolog, Python, pandas, data cleaning, linear regression, propositional and first-order logic, CNF, resolution, unification, classification and regression metrics, clustering and neural networks.
- A Python notebook and a Prolog console run inside the page. Both are small interpreters written in JavaScript that cover the commands used in the course.
- Code answers are checked by their output, so any correct approach is accepted.
- One self-contained HTML file with no dependencies. Progress is stored in `localStorage`.
