<div dir="rtl" align="right">

<h1 dir="rtl" align="right">
فرایند تیم ۱ | مدل افزایشی با تکرار پنج‌روزه
</h1>
<p dir="rtl" align="right">
<strong>مبنای فرایند:</strong> کارت سناریوی تیم ۱ و تصمیم ثبت‌شده در
<code dir="ltr">decision.md</code>. این سند طراحی پیشنهادی فاز اول است؛
امضا و پذیرش واقعی ذی‌نفعان یا اجرای محصول را ادعا نمی‌کند.
</p>
<p dir="rtl" align="right">
<strong>مدل:</strong> توسعه افزایشی با تکرارهای پنج روز کاری، بازخورد
کوتاه، کنترل رسمی تغییرات و گیت‌های انسانی. تخصیص دو نقش به هر عضو و چرخش
فاز بعد در roles.md آمده است و تا تأیید اعضا پیشنهادی است. در فاز اول
فقط مصنوعات فرایندی و طرح‌های متنی تهیه می‌شوند؛ کد محصول، ارسال واقعی
پیام و استقرار انجام نمی‌شود.
</p>
<h2 dir="rtl" align="right">
۱. اصول و قیود کارت تیم ۱
</h2>
<ul dir="rtl" align="right">
<li>
مشتری کم‌حوصله و نتیجه‌گراست؛ بنابراین در پایان هر تکرار، پیش‌نمایش حداکثر
۱۵ دقیقه‌ای یا گزارش وضعیت کوتاه و خلاصه مکتوب حداکثر یک‌صفحه‌ای برنامه‌ریزی
می‌شود. پیش‌نمایش فقط با مجوز مستقل <code dir="ltr">G3-P</code> مجاز است.
</li>
<li>
اولویت کسب‌وکار کاهش نوبت‌هایی است که بدون اطلاع لغو می‌شوند. تعریف دقیق
«لغو بدون اطلاع»، شخصی که باید مطلع شود، کانال، زمان و محتوای اطلاع‌رسانی
باید در فاز نیازمندی‌ها با مدیر درمانگاه و پزشک روشن شود؛ این موارد در
کارت تعیین نشده‌اند.
</li>
<li>
افزایش اول در سطح طراحی باید یک برش سرتاسری شامل رزرو، تأیید/لغو، رویداد
اطلاع‌رسانی و ثبت رخداد را پوشش دهد تا هدف کسب‌وکار به انتهای پروژه موکول
نشود. در فاز اول فقط طرح و آزمون‌های پیشنهادی با داده ساختگی آماده
می‌شوند.
</li>
<li>
اطلاعات سامانه پزشکی است؛ داده واقعی بیمار، شناسه قابل اتصال، شماره
تماس، رمز و توکن نباید وارد ورودی یا شواهد Agent شوند. کمینه‌سازی داده و
کنترل دسترسی در <code dir="ltr">A06</code> بررسی می‌شوند.
</li>
<li>
سازمان رسمی است؛ هر تغییر نیاز یا دامنه پس از تصویب مبنا باید نامه
اداری، تحلیل اثر و امضای مسئول مجاز داشته باشد. بازخورد شفاهی یا سکوت،
تصویب تغییر نیست.
</li>
<li>
موعد نسخه اول شروع ترم بعد و ثابت است. تاریخ دقیق تقویمی و ظرفیت واقعی
باید احراز شود؛ برنامه از موعد به عقب محاسبه و پنج روز کاری پایانی برای
یکپارچه‌سازی، پذیرش و رفع نقص رزرو می‌شود. تعداد تکرارها تا احراز تاریخ و
ظرفیت قطعی نیست.
</li>
<li>
حدود ۱۲۰ مراجعه در روز، به‌تنهایی تعداد کاربران هم‌زمان یا نرخ درخواست را
مشخص نمی‌کند؛ الگوی اوج و آستانه‌های آزمون بار باید از ذی‌نفعان پرسیده
شوند.
</li>
<li>
کارت تیم ۱ محل میزبانی، کانال رزرو و ابزار مورد استفاده پزشک را تعیین
نکرده است؛ این موارد باید از ذی‌نفعان پرسیده شوند و نباید از کارت‌های دیگر
فرض شوند.
</li>
</ul>
<h2 dir="rtl" align="right">
۲. نمودار جریان فرایند
</h2>

</div>

```mermaid
flowchart TD
    S([Start])
    A01["A01 Analyst: card facts and open questions"]
    A02["A02 Agent: draft needs, metric, acceptance criteria"]
    G1{"G1: initial baseline approved?"}
    A03["A03 PM: baseline and traceability"]
    A04["A04 PM: five-day plan and approval windows"]
    A05["A05 Agent: booking, confirm/cancel, notification, audit model"]
    A06["A06 Architect: data minimization, privacy, threat review"]
    J2["A05 and A06 complete"]
    G2{"G2: design and data controls approved?"}
    A07["A07 Agent: Phase 1 process artifacts and test design"]
    A08["A08 QA: independent review and evidence"]
    PCHOICE{"Limited preview needed?"}
    G3P{"G3-P: limited preview authorized?"}
    A09P["A09-P PM: up to 15-minute synthetic-data preview"]
    A10P["A10-P Analyst: record preview feedback"]
    A10S["A10-S Analyst: record status and reason preview was withheld"]
    QP{"Preview feedback type?"}
    QPRE{"Why was preview not authorized?"}
    G3{"G3: all four formal approvals recorded?"}
    PENDP["No preview; formal G3 remains independent"]
    PEND["Formal acceptance remains pending"]
    A09F["A09-F PM: formal handover of Phase 1 artifacts"]
    A10F["A10-F Analyst: record feedback and metric status"]
    Q3{"Reason for formal rejection?"}
    A04R["A04-R PM: estimate rework, capacity, deadline impact"]
    TRIAGE{"Which approved area needs rework?"}
    CR["CR PM + Analyst: formal change request and impact analysis"]
    G1CR{"G1-CR: authorized official signed the change?"}
    RETRO["Retrospective and archive"]
    N{"Another increment required?"}
    E([End: fixed term-start deadline])

    S --> A01 --> A02 --> G1
    G1 -->|Revise or clarify| A01
    G1 -->|No response| G1
    G1 -->|Approve| A03 --> A04

    A04 --> A05
    A04 --> A06
    A05 --> J2
    A06 --> J2
    J2 --> G2
    G2 -->|Approve| A07
    G2 -->|Reject| A04R --> TRIAGE
    PEND2["G2 pending; no approval"]
    G2 -->|No response| PEND2 --> G2

    TRIAGE -->|Behavior| A05
    TRIAGE -->|Data or security| A06
    TRIAGE -->|Artifact or test| A07
    A07 --> A08 --> PCHOICE

    PCHOICE -->|Yes| G3P
    PCHOICE -->|No| G3
    G3P -->|Approve| A09P --> A10P --> QP
    G3P -->|Reject| A10S --> QPRE
    G3P -->|No response| PENDP
    PENDP --> G3

    QP -->|No change| G3
    QP -->|In-scope defect| A04R
    QP -->|New requirement| CR

    QPRE -->|Scheduling only| A04 --> G3
    QPRE -->|In-scope artifact defect| A04R
    QPRE -->|Design or privacy issue| A04R
    QPRE -->|New requirement| CR

    A04R --> TRIAGE

    G3 -->|All four approve| A09F --> A10F --> RETRO --> N
    G3 -->|Reject| Q3
    G3 -->|No response| PEND --> G3
    Q3 -->|Artifact or test defect| A04R
    Q3 -->|Behavior or design defect| A04R
    Q3 -->|Data or security defect| A04R
    Q3 -->|New requirement| CR

    CR --> G1CR
    G1CR -->|Approve| A03
    G1CR -->|Reject and keep current baseline| A04
    G1CR -->|No response| G1CR

    N -->|Yes| A04
    N -->|No| E
```

<div dir="rtl" align="right">

<h3 dir="rtl" align="right">
توضیح مسیرها و گیت‌ها
</h3>
<ul dir="rtl" align="right">
<li>
فعالیت‌های <code dir="ltr">A05</code> و <code dir="ltr">A06</code> مستقل
و موازی آماده می‌شوند؛ <code dir="ltr">G2</code> فقط پس از تکمیل هر دو
خروجی تصمیم می‌گیرد. رد <code dir="ltr">G2</code> ابتدا از
<code dir="ltr">A04-R</code> می‌گذرد و سپس نقص به مدل رفتار، داده/امنیت
یا مصنوع/آزمون ارجاع می‌شود.
</li>
<li>
<code dir="ltr">G3-P</code> فقط مجوز پیش‌نمایش محدود است:
<code dir="ltr">G2</code> باید برای همان نسخه و محتوا تأیید شده باشد؛ QA
انطباق با دامنه و نبود داده واقعی/محرمانه را بررسی می‌کند؛ PM مخاطب، هدف
و زمان را مشخص می‌کند؛ نمایش فقط روی سند یا طرح غیرعملیاتی با داده ساختگی
و حداکثر ۱۵ دقیقه است.
</li>
<li>
<code dir="ltr">G3-P</code> جایگزین <code dir="ltr">G3</code> نیست و به
معنی پذیرش رسمی، تحویل رسمی، دسترسی تولید یا استقرار نیست. اگر پیش‌نمایش
مجاز نشود، فقط گزارش وضعیت ارائه و علت ثبت می‌شود. مانع زمان‌بندی به
<code dir="ltr">A04</code>، نقص درون دامنه به
<code dir="ltr">A04-R</code>، نقص طراحی/محرمانگی به بازبینی
<code dir="ltr">A06</code> و نیاز جدید به <code dir="ltr">CR</code>
می‌رود.
</li>
<li>
پیش‌نمایش برای پذیرش رسمی اجباری نیست. اگر پیش‌نمایش لازم نباشد، مسیر از
<code dir="ltr">A08</code> مستقیماً به <code dir="ltr">G3</code> می‌رود.
اگر پیش‌نمایش انجام شود و تغییر لازم نباشد، سپس <code dir="ltr">G3</code>
بررسی می‌شود.
</li>
<li>
<code dir="ltr">G3</code> پذیرش رسمی همان نسخه را کنترل می‌کند و چهار
تأیید حوزه‌ای می‌خواهد: QA شواهد و DoD؛ مدیر درمانگاه پذیرش کسب‌وکار؛ پزشک
عمومی صحت گردش‌کار نوبت/تأیید/لغو؛ مسئول امنیت محرمانگی و دسترسی. نبود
پاسخ هر تأییدکننده به معنی تأیید نیست و گیت در انتظار می‌ماند.
</li>
<li>
<code dir="ltr">A04-R</code> فقط برای بازکاری درون دامنه مصوب است. PM
کار اصلاحی، ظرفیت باقی‌مانده، وابستگی‌ها و اثر بر موعد ثابت را ثبت می‌کند؛
موعد خودکار جابه‌جا نمی‌شود. اگر موعد در خطر باشد، کاهش دامنه اختیاری فقط
از مسیر <code dir="ltr">CR</code> و <code dir="ltr">G1-CR</code> قابل
پیشنهاد و اعمال است.
</li>
<li>
اگر بازکاری مدل رفتار، جریان داده، سطح دسترسی یا کنترل امنیت را تغییر
دهد، خروجی مربوط در
<code dir="ltr">A05</code>/<code dir="ltr">A06</code> و گیت
<code dir="ltr">G2</code> دوباره بررسی می‌شود. اصلاح صرفاً نگارشی یا
آزمون‌محور، با شواهد QA در <code dir="ltr">A08</code> بازبینی می‌شود.
</li>
<li>
در فاز اول، تحویل رسمی <code dir="ltr">A09-F</code> فقط پذیرش مصنوعات و
مستندات همین فاز است؛ این فعالیت به معنی استقرار سامانه نیست. استقرار
عملیاتی در فازهای بعدی به مجوز مستقل و بررسی محیط واقعی نیاز دارد.
</li>
</ul>
<h2 dir="rtl" align="right">
۳. جدول فعالیت‌ها
</h2>
<table dir="rtl" align="right">
<thead>
<tr>
<th dir="rtl" align="right">
شناسه / فعالیت
</th>
<th dir="rtl" align="right">
انجام‌دهنده
</th>
<th dir="rtl" align="right">
ورودی و خروجی
</th>
<th dir="rtl" align="right">
گیت تأیید انسانی و معیار عبور
</th>
</tr>
</thead>
<tbody>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A01</code> ارتباط و شناخت
</td>
<td dir="rtl" align="right">
انسان؛ Analyst
</td>
<td dir="rtl" align="right">
ورودی: کارت و بازخورد. خروجی: نیازها، ابهام‌ها، ذی‌نفع و منبع هر گزاره.
</td>
<td dir="rtl" align="right">
بازبینی عضو دوم و سپس <code dir="ltr">G1</code>. واقعیت کارت از فرض و
سؤال جدا باشد.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A02</code> پیش‌نویس نیاز
</td>
<td dir="rtl" align="right">
Agent
</td>
<td dir="rtl" align="right">
ورودی: خروجی <code dir="ltr">A01</code> و داده ساختگی. خروجی: معیار
پذیرش، پرسش شاخص و پیش‌نویس برش اول.
</td>
<td dir="rtl" align="right">
بازبینی انسانی متفاوت از تهیه‌کننده؛ هیچ داده واقعی یا فرض تأییدنشده وارد
مبنا نشود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G1</code> تصویب مبنا
</td>
<td dir="rtl" align="right">
انسان؛ مدیر درمانگاه برای کسب‌وکار، مسئول مجاز برای امضای رسمی در تغییرات
</td>
<td dir="rtl" align="right">
ورودی: پیش‌نویس و معیارها. خروجی: مبنای نسخه‌دار یا رد مستند.
</td>
<td dir="rtl" align="right">
دامنه اولیه و معیارها تأیید شوند؛ مقام مجاز امضا احراز شود. تغییر پس از
مبنا فقط با نامه، تحلیل اثر و امضا.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A03</code> ثبت مبنا
</td>
<td dir="rtl" align="right">
انسان؛ PM
</td>
<td dir="rtl" align="right">
ورودی: تصویب <code dir="ltr">G1</code>/<code dir="ltr">G1-CR</code>.
خروجی: نسخه مبنا، فهرست کار و ردیابی.
</td>
<td dir="rtl" align="right">
بازبینی عضو دوم؛ هیچ کار تغییرکرده بدون شناسه تصویب وارد مبنا نشود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A04</code> برنامه‌ریزی
</td>
<td dir="rtl" align="right">
انسان؛ PM
</td>
<td dir="rtl" align="right">
ورودی: مبنا، موعد و ظرفیت واقعی. خروجی: برنامه پنج‌روزه، پنجره تأییدها،
وابستگی و ریسک.
</td>
<td dir="rtl" align="right">
توافق دو عضو؛ یک بسته اصلی در جریان؛ پنج روز کاری پایانی برای پذیرش و
رفع نقص رزرو؛ تاریخ نامعلوم جعل نشود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A05</code> مدل رفتار
</td>
<td dir="rtl" align="right">
Agent؛ با بازبینی انسان
</td>
<td dir="rtl" align="right">
ورودی: نیاز مصوب. خروجی: مدل رزرو، تأیید/لغو، رویداد اطلاع‌رسانی، ثبت
رخداد و آزمون‌های پیشنهادی.
</td>
<td dir="rtl" align="right">
بازبین انسانی و <code dir="ltr">G2</code>. کانال، گیرنده و زمان
اطلاع‌رسانی فرض نشود؛ پرسش‌ها ثبت شوند.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A06</code> مدل داده و تهدید
</td>
<td dir="rtl" align="right">
انسان؛ Architect
</td>
<td dir="rtl" align="right">
ورودی: نیاز مصوب و مرز داده. خروجی: کمینه داده، دسترسی، تهدید و کنترل
پیشنهادی.
</td>
<td dir="rtl" align="right">
بازبینی عضو دوم و تأیید مسئول امنیت در <code dir="ltr">G2</code>. داده
واقعی بیمار وارد Agent یا شواهد نشود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G2</code> تصویب طراحی
</td>
<td dir="rtl" align="right">
انسان؛ Architect و مسئول امنیت فناوری
</td>
<td dir="rtl" align="right">
ورودی: هر دو خروجی <code dir="ltr">A05</code> و
<code dir="ltr">A06</code>. خروجی: تأیید نسخه مشخص یا رد مستند.
</td>
<td dir="rtl" align="right">
هر دو خروجی کامل؛ کمینه‌سازی داده و کنترل دسترسی بررسی؛ مورد باز
مسدودکننده باقی نماند.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A07</code> تهیه مصنوع فاز
</td>
<td dir="rtl" align="right">
Agent
</td>
<td dir="rtl" align="right">
ورودی: بسته تأییدشده. خروجی: سند، نمودار، طرح متنی و طرح آزمون نسخه‌دار؛
نه کد محصول.
</td>
<td dir="rtl" align="right">
بازبینی انسانی؛ استفاده از داده ساختگی؛ هیچ ادعای اجرا یا استقرار ثبت
نشود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A08</code> QA و شواهد
</td>
<td dir="rtl" align="right">
انسان؛ QA
</td>
<td dir="rtl" align="right">
ورودی: مصنوعات <code dir="ltr">A07</code> و DoD. خروجی: گزارش بازبینی،
ردیابی و نقص‌ها.
</td>
<td dir="rtl" align="right">
بازبین متفاوت از تهیه‌کننده؛ شاهد با ادعا متناسب؛ نقص مسدودکننده باز
نماند.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G3-P</code> مجوز پیش‌نمایش
</td>
<td dir="rtl" align="right">
انسان؛ QA و PM
</td>
<td dir="rtl" align="right">
ورودی: نسخه عبورکرده از <code dir="ltr">G2</code>. خروجی: مجوز یا رد
پیش‌نمایش محدود.
</td>
<td dir="rtl" align="right">
QA دامنه و نبود داده واقعی/محرمانه را بررسی کند؛ PM مخاطب، هدف و زمان را
ثبت کند. نبود پاسخ یعنی انتظار.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A09-P</code> پیش‌نمایش
</td>
<td dir="rtl" align="right">
انسان؛ PM
</td>
<td dir="rtl" align="right">
ورودی: مجوز <code dir="ltr">G3-P</code>. خروجی: نمایش حداکثر ۱۵ دقیقه‌ای
سند/طرح غیرعملیاتی با داده ساختگی.
</td>
<td dir="rtl" align="right">
فقط با مجوز؛ پیش‌نمایش، پذیرش رسمی یا استقرار نیست.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A10-P</code> ثبت بازخورد
</td>
<td dir="rtl" align="right">
انسان؛ Analyst
</td>
<td dir="rtl" align="right">
ورودی: بازخورد پیش‌نمایش. خروجی: خلاصه یک‌صفحه‌ای و طبقه‌بندی نقص/نیاز
جدید/بدون تغییر.
</td>
<td dir="rtl" align="right">
نقص درون دامنه به <code dir="ltr">A04-R</code>؛ نیاز جدید به
<code dir="ltr">CR</code>؛ بدون تغییر به <code dir="ltr">G3</code>.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A10-S</code> ثبت عدم پیش‌نمایش
</td>
<td dir="rtl" align="right">
انسان؛ Analyst
</td>
<td dir="rtl" align="right">
ورودی: رد یا انتظار <code dir="ltr">G3-P</code>. خروجی: وضعیت، علت و
اقدام بعدی.
</td>
<td dir="rtl" align="right">
مصنوع مسدودشده نمایش داده نشود؛ زمان‌بندی به <code dir="ltr">A04</code>،
نقص به <code dir="ltr">A04-R</code> و تغییر نیاز به
<code dir="ltr">CR</code> برود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G3</code> پذیرش رسمی
</td>
<td dir="rtl" align="right">
انسان؛ QA، مدیر درمانگاه، پزشک عمومی و مسئول امنیت
</td>
<td dir="rtl" align="right">
ورودی: نسخه و شواهد <code dir="ltr">A08</code>. خروجی: پذیرش رسمی یا رد
مستند.
</td>
<td dir="rtl" align="right">
چهار تأیید حوزه‌ای برای همان نسخه ثبت شوند؛ نبود پاسخ به معنی تأیید نیست
و گیت در انتظار می‌ماند.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A09-F</code> تحویل رسمی
</td>
<td dir="rtl" align="right">
انسان؛ PM
</td>
<td dir="rtl" align="right">
ورودی: تأیید <code dir="ltr">G3</code>. خروجی: صورت‌جلسه پذیرش مصنوعات
فاز اول.
</td>
<td dir="rtl" align="right">
نسخه، دامنه و مخاطب ثبت شوند؛ تحویل فاز اول به معنی استقرار محصول نیست.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A10-F</code> بازخورد و سنجش
</td>
<td dir="rtl" align="right">
انسان؛ Analyst
</td>
<td dir="rtl" align="right">
ورودی: تحویل/بازخورد و تعریف شاخص. خروجی: وضعیت شاخص، ابهام و درخواست
تغییر.
</td>
<td dir="rtl" align="right">
داده مصنوعی از واقعی جدا باشد؛ کاهش واقعی لغو بدون داده پس از بهره‌برداری
ادعا نشود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">A04-R</code> بازبرآورد بازکاری
</td>
<td dir="rtl" align="right">
انسان؛ PM
</td>
<td dir="rtl" align="right">
ورودی: رد مستند. خروجی: برآورد کار، ظرفیت، وابستگی و اثر بر موعد.
</td>
<td dir="rtl" align="right">
فقط برای نقص درون دامنه؛ موعد خودکار جابه‌جا نشود. تغییر نیاز به
<code dir="ltr">CR</code> منتقل شود.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">CR</code> درخواست تغییر
</td>
<td dir="rtl" align="right">
انسان؛ PM و Analyst
</td>
<td dir="rtl" align="right">
ورودی: نیاز/دامنه جدید. خروجی: نامه شماره‌دار و تحلیل اثر.
</td>
<td dir="rtl" align="right">
نامه اداری، اثر بر ظرفیت/وابستگی/امنیت و امضای مسئول مجاز در
<code dir="ltr">G1-CR</code> الزامی است.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">R</code> بازاندیشی
</td>
<td dir="rtl" align="right">
انسان؛ هر دو عضو
</td>
<td dir="rtl" align="right">
ورودی: بازخورد و نقص‌ها. خروجی: یک اقدام بهبود با مسئول و موعد.
</td>
<td dir="rtl" align="right">
۱۵ دقیقه پس از هر تکرار؛ اقدام در تکرار بعد بررسی شود.
</td>
</tr>
</tbody>
</table>
<h2 dir="rtl" align="right">
۴. گیت‌های تأیید انسانی و خطاهای قابل پیشگیری
</h2>
<table dir="rtl" align="right">
<thead>
<tr>
<th dir="rtl" align="right">
گیت و محل دقیق
</th>
<th dir="rtl" align="right">
تأییدکننده
</th>
<th dir="rtl" align="right">
شاهد و کنترل
</th>
<th dir="rtl" align="right">
خطای قابل پیشگیری
</th>
<th dir="rtl" align="right">
مسیر رد
</th>
</tr>
</thead>
<tbody>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G1</code> پس از <code dir="ltr">A02</code> و پیش از
<code dir="ltr">A03</code>
</td>
<td dir="rtl" align="right">
مدیر درمانگاه برای کسب‌وکار؛ مسئول مجاز برای امضای تغییر
</td>
<td dir="rtl" align="right">
منبع نیاز، دامنه، معیار پذیرش و در تغییرات نامه/تحلیل اثر/امضا.
</td>
<td dir="rtl" align="right">
نیاز اختراعی، تغییر شفاهی یا مبنای بدون اختیار.
</td>
<td dir="rtl" align="right">
بازگشت به <code dir="ltr">A01</code>/<code dir="ltr">A02</code>؛ مبنای
قبلی معتبر می‌ماند.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G2</code> پس از هر دو
<code dir="ltr">A05</code>/<code dir="ltr">A06</code> و پیش از
<code dir="ltr">A07</code>
</td>
<td dir="rtl" align="right">
مسئول امنیت فناوری؛ بازبینی Architect
</td>
<td dir="rtl" align="right">
مدل تهدید، کمینه داده، دسترسی، ورودی Agent و آزمون‌های منفی.
</td>
<td dir="rtl" align="right">
افشای اطلاعات پزشکی، دسترسی اضافی و فرض فناوری تأییدنشده.
</td>
<td dir="rtl" align="right">
بازکاری از <code dir="ltr">A04-R</code>؛ سپس
<code dir="ltr">A05</code>/<code dir="ltr">A06</code> و اخذ مجدد
<code dir="ltr">G2</code> در صورت اثر بر طراحی.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G3-P</code> پس از <code dir="ltr">A08</code> و پیش از
<code dir="ltr">A09-P</code>
</td>
<td dir="rtl" align="right">
QA و PM
</td>
<td dir="rtl" align="right">
نسخه عبورکرده از <code dir="ltr">G2</code>، انطباق با دامنه، داده
ساختگی، مخاطب/هدف/زمان.
</td>
<td dir="rtl" align="right">
نمایش مصنوع تأییدنشده یا افشای داده در جلسه بازخورد.
</td>
<td dir="rtl" align="right">
عدم نمایش؛ ثبت علت در <code dir="ltr">A10-S</code> و ارجاع بر اساس نوع
مانع.
</td>
</tr>
<tr>
<td dir="rtl" align="right">
<code dir="ltr">G3</code> پس از <code dir="ltr">A08</code> یا بازخورد
پیش‌نمایش و پیش از <code dir="ltr">A09-F</code>
</td>
<td dir="rtl" align="right">
QA، مدیر درمانگاه، پزشک عمومی و مسئول امنیت
</td>
<td dir="rtl" align="right">
نسخه دقیق، DoD، شواهد آزمون/بازبینی، پذیرش کسب‌وکار، صحت گردش‌کار و
محرمانگی.
</td>
<td dir="rtl" align="right">
تحویل بدون شاهد، گردش‌کار نامعتبر یا دورزدن کنترل برای موعد.
</td>
<td dir="rtl" align="right">
بازکاری <code dir="ltr">A04-R</code> یا تغییر رسمی
<code dir="ltr">CR</code>؛ سپس بازبینی و <code dir="ltr">G3</code>
دوباره.
</td>
</tr>
</tbody>
</table>
<h2 dir="rtl" align="right">
۵. تعریف انجام‌شدن (Definition of Done)
</h2>
<p dir="rtl" align="right">
این فهرست معیار آماده‌بودن یک افزایش برای پذیرش است؛ <strong>گزارش
انجام‌شدن فعلی پروژه نیست.</strong>
</p>
<ul dir="rtl" align="right">
<li>
☐ هر نیاز شناسه، منبع، معیار پذیرش و وضعیت (مصوب/پرسش/فرض) دارد.
</li>
<li>
☐ برش اول در طرح شامل رزرو، تأیید/لغو، رویداد اطلاع‌رسانی و ثبت رخداد
است؛ کانال و گیرنده بدون تصویب فرض نشده‌اند.
</li>
<li>
☐ تعریف «لغو بدون اطلاع»، مخرج، بازه و خط مبنای شاخص با ذی‌نفعان روشن شده
است؛ هدف درصدی یا کاهش واقعی ساختگی نیست.
</li>
<li>
☐ هیچ داده واقعی بیمار، شناسه قابل اتصال، شماره تماس، رمز یا توکن وارد
ورودی/خروجی LLM، پیام نمونه یا شواهد نشده است.
</li>
<li>
☐ مدل تهدید، کمینه‌سازی داده و دسترسی‌ها بررسی و برای همان نسخه
<code dir="ltr">G2</code> ثبت شده است.
</li>
<li>
☐ خروجی Agent توسط انسانی متفاوت از تهیه‌کننده بازبینی شده و درخواست/پاسخ
خام و تصمیم پذیرش/رد قابل بازیابی است.
</li>
<li>
☐ همه معیارهای مصوب به طرح آزمون یا روش بررسی مشخص ردیابی شده‌اند؛ طرح
آزمون با آزمون اجراشده اشتباه نشده است.
</li>
<li>
☐ سناریوهای مالک/غیرمالک، تأیید/لغو تکراری، مرز زمانی، رقابت و شکست
اطلاع‌رسانی در طرح آزمون پوشش دارند.
</li>
<li>
☐ نقص مسدودکننده باز نمانده است؛ افشای داده، نقض مالکیت، فعال‌شدن نوبت
لغوشده و نیاز بدون تصویب مسدودکننده‌اند.
</li>
<li>
☐ برنامه نسبت به موعد ثابت بازبرآورد شده؛ پنجره تأییدها و پنج روز کاری
ذخیره پایانی ثبت شده‌اند.
</li>
<li>
☐ پیش‌نمایش فقط با <code dir="ltr">G3-P</code> و داده ساختگی انجام شده و
به‌عنوان پذیرش رسمی شمرده نشده است.
</li>
<li>
☐ <code dir="ltr">G3</code> فقط با ثبت چهار تأیید حوزه‌ای برای همان نسخه
عبور کرده است؛ نبود پاسخ، عبور نیست.
</li>
<li>
☐ در فاز اول فقط مصنوعات متنی و طرح آزمون تحویل می‌شوند؛ هیچ ادعای کد
محصول، ارسال واقعی پیام یا استقرار عملیاتی وجود ندارد.
</li>
</ul>
<h2 dir="rtl" align="right">
۶. اعمال بازبینی تیم جفت
</h2>
<p dir="rtl" align="right">
فایل <code dir="ltr">review-of-team-01.md</code> دو ریسک را مطرح کرد و
هر دو پذیرفته شدند:
</p>
<ul dir="rtl" align="right">
<li>
<strong>تأخیر G3:</strong> پیش‌نمایش بازخوردی از پذیرش رسمی جدا شد.
<code dir="ltr">G3-P</code> فقط مجوز نمایش محدود با داده ساختگی است؛
<code dir="ltr">G3</code> برای پذیرش رسمی مستقل باقی می‌ماند. PM پنجره
تأییدها را در <code dir="ltr">A04</code> از پیش هماهنگ می‌کند.
</li>
<li>
<strong>نبود بازبرآورد در نمودار:</strong> <code dir="ltr">A04-R</code>
پیش از هر بازکاری درون دامنه افزوده و در مسیرهای رد
<code dir="ltr">G2</code>/<code dir="ltr">G3</code> قرار گرفت. اثر
بازکاری بر ظرفیت، وابستگی و موعد ثبت می‌شود و موعد خودکار جابه‌جا نمی‌شود.
</li>
</ul>

</div>
