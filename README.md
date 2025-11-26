<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تاسیسات مکانیکی سیالات - نسخه نهایی و ویرایش شده</title>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* --- General Layout and Typography (RTL) --- */
        body {
            font-family: 'Vazirmatn', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #ebebeb; /* تغییر: پس‌زمینه خاکستری ملایم */
            color: #2c3e50;
            line-height: 1.8;
            scroll-behavior: smooth;
            direction: rtl;
        }

        /* --- Main Content Wrapper and Border --- */
        .page-container-wrapper {
            max-width: 1280px; 
            margin: 20px auto; 
            padding: 5px; 
            background-color: #1a2c42; 
            border-radius: 15px; 
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
        }

        .page-container {
            background-color: #f7f9fc;
            padding: 10px; 
            border-radius: 12px;
            overflow: hidden; 
        }
        
        @media (max-width: 768px) {
            .page-container-wrapper { margin: 10px; border-radius: 8px; }
            .page-container { padding: 5px; border-radius: 6px; }
        }
        
        /* --- General Styles --- */
        header { background-color: #1a2c42; color: white; padding: 40px 20px 30px; text-align: center; border-radius: 8px 8px 0 0; }
        h1 { font-weight: 800; font-size: 2.2em; margin-bottom: 5px; }
        h2, h3 { color: #0077b6; padding-bottom: 8px; border-bottom: 2px solid #ff9933; margin-top: 35px; font-weight: 700; }
        nav { background-color: #0077b6; position: sticky; top: 0; z-index: 1000; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        nav .nav-container { max-width: 1200px; margin: 0 auto; padding: 8px 15px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; }
        nav a { color: white; margin: 0 8px; text-decoration: none; font-weight: 500; font-size: 0.9em; }
        section { margin: 25px auto; padding: 30px; background-color: white; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); border-right: 4px solid #0077b6; }
        .content-block { margin-bottom: 20px; padding: 10px; border-right: 3px solid #f0f4f8; }
        .content-block p { margin-bottom: 12px; text-align: justify; }
        .maintenance-list li { list-style-type: '✅ '; }
        
        /* --- Images Placeholder (Modified for 586x565 ratio) --- */
        .images { display: flex; flex-wrap: wrap; justify-content: space-around; margin-top: 20px; border-top: 1px dashed #ccc; padding-top: 15px; }
        .image-placeholder {
            width: 30%; /* 33.3% برای سه تصویر */
            padding-top: 30%; /* ایجاد نسبت تقریبی (مثلاً 1:1) */
            height: 0; 
            background-color: #cccccc; /* رنگ خاکستری برای جای خالی تصویر */
            margin: 8px; 
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1); 
            display: flex; 
            flex-direction: column;
            justify-content: center; 
            align-items: center; 
            color: #1a2c42; 
            font-size: 0.8em;
            text-align: center;
            position: relative;
            overflow: hidden; /* اگر تگ تصویر اضافه شود، بیرون نزند */
        }
        .image-placeholder img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover; /* مطمئن شدن از پوشش کامل Placeholder */
        }

        /* --- Floating Robot & Back to Top Button --- */
        .floating-robot {
            position: fixed; bottom: 80px; right: 20px; width: 50px; height: 50px;
            background-color: #ff9933; border: 3px solid #1a2c42; border-radius: 50%;
            box-shadow: 0 4px 10px rgba(0,0,0,0.4); display: flex; justify-content: center;
            align-items: center; cursor: pointer; z-index: 1000; transition: transform 0.3s;
        }
        .floating-robot:hover { transform: scale(1.1); }
        .robot-icon { font-size: 25px; color: #1a2c42; }

        .back-to-top {
            position: fixed; /* دکمه ثابت */
            bottom: 20px; /* بالای فوتو و بالای ربات */
            right: 20px;
            width: 50px;
            height: 50px;
            background-color: #0077b6; /* رنگ آبی منو */
            color: white;
            border: none;
            border-radius: 50%;
            cursor: pointer;
            font-size: 24px;
            line-height: 50px;
            text-align: center;
            z-index: 1000;
            display: none; /* در ابتدا پنهان است */
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
            transition: background-color 0.3s;
        }
        .back-to-top:hover {
            background-color: #ff9933; /* تغییر رنگ در هاور */
        }

        footer { background-color: #1a2c42; color: #f7f9fc; text-align: center; padding: 20px; margin-top: 25px; font-size: 0.85em; border-radius: 0 0 8px 8px; }
    </style>
</head>
<body>

<button class="back-to-top" onclick="window.scrollTo({ top: 0, behavior: 'smooth' })">
    <i class="fas fa-arrow-up"></i>
</button>

<div class="floating-robot" title="پشتیبانی سریع">
    <i class="fas fa-robot robot-icon"></i>
</div>

<div class="page-container-wrapper">
    <div class="page-container">

        <header>
            <h1>سیستم‌های سیالات و تاسیسات مکانیکی</h1>
            <p>راهنمای جامع و پیشرفته شما برای تجهیزات مکانیکی سیالات در کاربردهای مسکونی و صنعتی.</p>
        </header>

        <nav>
            <div class="nav-container">
                <div>
                    <a href="#pumps">پمپ‌ها</a>
                    <a href="#burners">مشعل‌ها</a>
                    <a href="#boilers">دیگ‌ها</a>
                    <a href="#valves">شیرآلات</a>
                    <a href="#pipes-fittings">لوله‌کشی</a>
                    <a href="#insulation">عایق‌کاری</a>
                    <a href="#heat-exchangers">مبدل‌ها</a>
                    <a href="#chillers">چیلرها</a>
                    <a href="#cooling-towers">برج‌ها</a>
                    <a href="#fan-coils">فن‌کویل‌ها</a>
                </div>
                <a href="#" class="language-toggle">Switch to English</a>
            </div>
        </nav>

        <section id="pumps">
            <h2>۱. پمپ‌ها: قلب تپنده انتقال سیالات</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>پمپ‌ها **تجهیزات مکانیکی حیاتی** هستند که برای جابجایی مایعاتی مانند آب در سیستم‌های گرمایشی، سرمایشی، آبرسانی و فاضلاب استفاده می‌شوند. انتخاب پمپ مناسب کاملاً به فاکتورهایی نظیر **دبی مورد نیاز، فشار هد و ماهیت سیال** وابسته است.</p>
                <p>آن‌ها با تبدیل انرژی الکتریکی یا مکانیکی به انرژی جنبشی سیال (از طریق چرخش **پروانه**) کار می‌کنند و اختلاف فشار لازم را برای گردش حیاتی سیال فراهم می‌سازند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>رایج‌ترین نوع، **پمپ سانتریفیوژ (گریز از مرکز)** است. انواع دیگر شامل **پمپ‌های جابجایی مثبت** و **پمپ‌های سیرکولاسیون** هستند. مشخصات کلیدی شامل **هد مکش مثبت خالص (NPSH)** و **رتبه بازدهی** است.</p>
                <p>نگهداری صحیح، از جمله **روغن‌کاری منظم بلبرینگ‌ها و تمیز کردن فیلترها**، برای جلوگیری از خرابی‌های رایج ضروری است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** بلبرینگ‌ها را ماهانه بررسی کنید، فیلترها را تمیز نمایید و تراز بودن پمپ را چک کنید.</li>
                <li>**عیب‌یابی:** صدای بلند معمولاً نشان‌دهنده آسیب دیدن بلبرینگ است؛ افت ناگهانی فشار به معنی فرسودگی پروانه یا وجود هوا در سیستم است.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱ (با رزولوشن ۵۸۶ در ۵۶۵) - پمپ سانتریفیوژ</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲ - نقشه شماتیک پمپاژ</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۳ - پروانه پمپ</p></div>
            </div>
        </section>

        <section id="burners">
            <h2>۲. مشعل‌ها: کنترل فرآیند احتراق</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>مشعل‌ها اجزای اساسی در تأسیسات حرارت مرکزی هستند که مسئول **مخلوط کردن سوخت با هوا** و اشتعال این مخلوط برای تولید حرارت کنترل‌شده جهت دیگ‌ها می‌باشند. انتخاب مشعل بر اساس منبع سوخت و **ظرفیت حرارتی مورد نیاز** سیستم تعیین می‌شود.</p>
                <p>عملکرد اصلی شامل تأمین هوای لازم توسط فن، ترکیب دقیق با سوخت و ایجاد جرقه توسط کنترل‌کننده الکترونیکی است. **سنسور شعله** نیز حضور شعله را برای تضمین ایمنی و انتقال حرارت پایدار به دیگ، نظارت می‌کند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>**مشعل‌های گازی** محبوب هستند، در حالی که **مشعل‌های گازوئیلی** قدرت بالایی برای کاربردهای صنعتی دارند. **مشعل‌های مدولار** بالاترین سطح بازدهی را ارائه می‌دهند. مشخصات فنی با **نسبت افت ظرفیت (Turndown Ratio)** و **نسبت هوا به سوخت** تعیین می‌شود.</p>
                <p>سرویس سالانه توسط متخصص، شامل **تمیز کردن نازل و بازرسی الکترودها**، برای حفظ حداکثر بازدهی و عمر مفید سیستم حیاتی است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** تنظیم سالانه نسبت هوا/سوخت را انجام دهید، نازل را تمیز و الکترودها را چک کنید.</li>
                <li>**عیب‌یابی:** روشن نشدن ممکن است به دلیل خرابی جرقه‌زن باشد؛ دود زیاد نشانه عدم تعادل هوا/سوخت است.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۴ - مشعل گازی</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۵ - نمودار نسبت هوا به سوخت</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۶ - سنسور شعله</p></div>
            </div>
        </section>

        <section id="boilers">
            <h2>۳. دیگ‌ها (بویلرها): مرکز تولید حرارت</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>دیگ‌ها مخازن تحت فشار هستند که برای **تولید آب گرم یا بخار** جهت استفاده در سیستم‌های گرمایشی مرکزی طراحی شده‌اند و گرمای مشعل را به طور مؤثر به سیال منتقل می‌کنند. اندازه‌گیری صحیح دیگ بر اساس بار حرارتی ساختمان برای کارایی بسیار مهم است.</p>
                <p>در دیگ‌های لوله‌آتش، گازهای داغ از داخل لوله‌های غوطه‌ور در آب عبور کرده و انرژی حرارتی را منتقل می‌کنند. یک کنترل‌کننده الکترونیکی پیچیده، دما و فشار تنظیم‌شده را حفظ کرده و با ادغام ویژگی‌های ایمنی مانند **شیرهای اطمینان فشار**، عملکرد ایمن را تضمین می‌کند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>**دیگ‌های چدنی** در محیط‌های تجاری کوچک و **دیگ‌های فولادی** در فشارهای بالا ترجیح داده می‌شوند. **دیگ‌های چگالشی (Condensing)** بالاترین سطح بازدهی را دارند.</p>
                <p>**رسوب‌زدایی منظم** و بررسی شیمی آب از وظایف ضروری نگهداری است، زیرا تجمع رسوب به شدت بازدهی انتقال حرارت را کاهش می‌دهد.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** سالانه رسوب‌زدایی شیمیایی را انجام دهید، تمام شیرهای ایمنی را بررسی کنید و خوردگی داخلی را بازرسی نمایید.</li>
                <li>**عیب‌یابی:** نشتی آب اغلب نشان‌دهنده خوردگی داخلی است؛ حرارت کم می‌تواند ناشی از رسوب بیش از حد باشد.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۷ - دیگ چگالشی</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۸ - دیاگرام گردش آب</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۹ - گیج‌های فشار</p></div>
            </div>
        </section>

        <section id="valves">
            <h2>۴. شیرآلات: کنترل جریان سیال</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>شیرآلات اجزای حیاتی خط لوله هستند که برای **آغاز، توقف، تنظیم یا انحراف جریان** سیالات استفاده می‌شوند. انتخاب صحیح جنس و نوع شیر به عواملی چون فشار کاری، دمای عملیاتی و ماهیت خورنده سیال بستگی دارد.</p>
                <p>عملکرد شیر با حرکت یک مانع مکانیکی در داخل بدنه شیر حاصل می‌شود که این حرکت می‌تواند به صورت دستی یا خودکار توسط یک **عملگر (Actuator)** انجام گیرد. نصب صحیح، شامل جهت جریان درست و تست نشتی، عملکرد ایمن را تضمین می‌کند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>انواع اصلی شامل **شیرهای توپی (Ball Valves)**، **شیرهای دروازه‌ای (Gate Valves)**، و **شیرهای کروی (Globe Valves)** هستند. **شیرهای یک‌طرفه (Check Valves)** نیز برای جلوگیری از بازگشت خطرناک جریان استفاده می‌شوند.</p>
                <p>مشخصات فنی بر **رتبه فشار-دما (P-T Rating)** و نوع اتصال تمرکز دارد. نگهداری شامل **روغن‌کاری دوره‌ای ساقه شیر و تنظیم پکینگ** برای جلوگیری از نشتی است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** ساقه و پکینگ شیر را سالانه روغن‌کاری کنید؛ در طول عملکرد سیستم نشتی‌ها را بررسی کنید.</li>
                <li>**عیب‌یابی:** نشتی خارجی معمولاً نیاز به تعویض پکینگ دارد؛ شیری که کاملاً بسته نمی‌شود، احتمالاً نشیمن‌گاه آسیب‌دیده دارد.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۰ - انواع شیرآلات</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۱ - نقشه شماتیک شیرآلات</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۲ - جدول مشخصات</p></div>
            </div>
        </section>

        <section id="pipes-fittings">
            <h2>۵. لوله‌کشی و اتصالات: شریان‌های سیستم</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>لوله‌ها و اتصالات به عنوان **شریان‌های سیستم‌های تأسیساتی**، وظیفه انتقال امن، مؤثر و با دوام سیالات (آب، بخار، گاز) را بر عهده دارند. انتخاب جنس لوله (فولاد، مس، PPR) باید بر اساس **فشار کاری، دمای عملیاتی و نوع سیال** انجام شود.</p>
                <p>لوله‌کشی باید **افت فشار اصطکاکی** را به حداقل برساند. اتصالات (زانو، سه‌راهی، فلنج) باید مقاومت مکانیکی و آب‌بندی مشابه لوله‌ها را داشته باشند. **نقشه‌کشی ایزومتریک دقیق** برای محاسبه مواد مورد نیاز ضروری است.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>**لوله‌های فولادی کربنی** برای دماهای بالا، **لوله‌های مسی** برای آبرسانی بهداشتی و برودتی، و **لوله‌های پلیمری** برای آبرسانی گرم و سرد رایج هستند. اتصالات به دو دسته اصلی **جوشی/چسبی** و **رزوه‌ای/فلنجی** تقسیم می‌شوند.</p>
                <p>مشخصات فنی حیاتی شامل **جدول ضخامت لوله (Schedule)** و **قطر اسمی** است. **ساپورت‌گذاری مناسب** برای تحمل وزن و کنترل انبساط حرارتی جهت جلوگیری از نشتی ضروری است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** ساپورت‌ها و آویزها را برای تحمل بار بررسی کنید؛ نقاط اتصال را از نظر نشتی و خوردگی بازرسی کنید.</li>
                <li>**عیب‌یابی:** نشتی مکرر در اتصالات رزوه‌ای نشان‌دهنده نصب ضعیف است؛ سروصدای لوله (واترهمر) نیاز به تنظیم سرعت جریان دارد.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۳ - انواع لوله‌ها</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۴ - اتصالات فلنجی و جوشی</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۵ - ساپورت‌گذاری</p></div>
            </div>
        </section>
        
        <section id="insulation">
            <h2>۶. عایق‌کاری: حفظ انرژی و کنترل دما</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>عایق‌کاری حرارتی و برودتی برای **حفظ دمای سیال داخل لوله**، **جلوگیری از اتلاف یا جذب گرما** و **کنترل چگالش (Condensation)** در سطوح سرد، حیاتی است. عایق‌کاری مناسب مستقیماً به کاهش هزینه‌های انرژی و بهبود راندمان کلی سیستم کمک می‌کند.</p>
                <p>عایق‌ها با ایجاد یک لایه با **هدایت حرارتی پایین**، سرعت انتقال گرما به محیط اطراف را کاهش می‌دهند. ضخامت عایق باید بر اساس دمای سیال، دمای محیط و رطوبت نسبی تعیین شود تا از یخ‌زدگی یا تشکیل شبنم جلوگیری کند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>انواع اصلی شامل **پشم شیشه/سنگ** برای دماهای بالا، **الاستومریک فوم** برای خطوط سرمایشی و برودتی (کنترل چگالش)، و **پلی‌اورتان** برای عایق‌کاری مخازن هستند. انتخاب نوع بر اساس **مقاومت در برابر آتش و رطوبت** انجام می‌شود.</p>
                <p>مشخصات فنی کلیدی شامل **ضریب رسانایی حرارتی ($k$)** و **مانع بخار (Vapor Barrier)** است. در خطوط سرد، وجود مانع بخار برای جلوگیری از نفوذ رطوبت به داخل عایق حیاتی است. نگهداری شامل بازرسی منظم برای یافتن نقاط آسیب‌دیده یا پارگی روکش عایق است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** عایق‌کاری در نقاط خمیدگی و اتصال را چک کنید؛ از عدم وجود پارگی در روکش (مانع بخار) خطوط سرد مطمئن شوید.</li>
                <li>**عیب‌یابی:** وجود قطرات آب روی عایق خطوط سرد، نشانه نفوذ رطوبت و کاهش بازدهی عایق است.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۶ - انواع عایق لوله</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۷ - دیاگرام مانع بخار</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۸ - جدول تعیین ضخامت</p></div>
            </div>
        </section>

        <section id="heat-exchangers">
            <h2>۷. مبدل‌های حرارتی: انتقال بهینه انرژی</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>مبدل‌های حرارتی دستگاه‌هایی هستند که به‌طور خاص برای **انتقال انرژی حرارتی** بین دو سیال با دماهای متفاوت **بدون مخلوط شدن آن‌ها** طراحی شده‌اند. این تجهیزات برای جداسازی سیالات ناسازگار یا بازیابی گرمای اتلاف‌شده حیاتی هستند. 

[Image of a Plate Heat Exchanger diagram]
</p>
                <p>انتقال حرارت از طریق دیواره فلزی جامد (لوله‌ها یا صفحات) اتفاق می‌افتد. بازدهی زمانی به حداکثر می‌رسد که سیالات در یک الگوی **جریان مخالف** حرکت کنند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>**مبدل پوسته و لوله (Shell and Tube)** رایج در محیط‌های صنعتی با فشار بالا است، در حالی که **مبدل صفحه‌ای (Plate Exchanger)** فشرده و کارآمد است و برای کاربردهای تأسیساتی ساختمان ایده‌آل می‌باشد.</p>
                <p>عملکرد مبدل به شدت به **رسوب‌گرفتگی (Fouling)** بر روی سطوح انتقال حرارت حساس است. **تمیزکاری شیمیایی سالانه** و بازرسی صفحات/لوله‌ها، نگهداری حیاتی برای حفظ بازدهی هستند.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** سالانه رسوب‌زدایی/تمیزکاری شیمیایی انجام دهید و علائم خوردگی لوله/صفحه را بررسی کنید.</li>
                <li>**عیب‌یابی:** کاهش تغییر دما بین سیال ورودی و خروجی، نشانه اصلی رسوب‌گرفتگی سطوح و کاهش بازدهی است.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۱۹ - نمودار مبدل صفحه‌ای</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۰ - نقشه اتصالات</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۱ - تمیزکاری شیمیایی</p></div>
            </div>
        </section>

        <section id="chillers">
            <h2>۸. چیلرها: تولید سرما در مقیاس بزرگ</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>چیلرها دستگاه‌های اصلی در سیستم‌های سرمایشی مرکزی هستند که وظیفه **تولید آب سرد** برای تهویه مطبوع ساختمان‌های بزرگ را بر عهده دارند. این تجهیزات با حذف گرما از سیال و انتقال آن به محیط خارج، نقشی حیاتی در حفظ دمای مطلوب ایفا می‌کنند.</p>
                <p>عملکرد آن‌ها بر اساس یک **سیکل تبرید** استوار است: **کمپرسور** مبرد را فشرده می‌کند، **کندانسور** حرارت مبرد را دفع می‌کند، و **اواپراتور** با تبخیر مبرد، آب سیستم را سرد می‌کند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>انواع اصلی شامل **چیلرهای تراکمی (Vapor Compression)** و **چیلرهای جذبی (Absorption)** هستند. چیلرهای تراکمی به دو نوع **هوا خنک (Air-Cooled)** و **آب خنک (Water-Cooled)** تقسیم می‌شوند.</p>
                <p>مشخصات فنی شامل **ظرفیت سرمایشی (Tons of Refrigeration)** و **ضریب عملکرد (COP)** است. نگهداری شامل بررسی سالانه سطح مبرد، تست روغن کمپرسور و تمیز کردن کویل‌های کندانسور است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** سالانه سطح مبرد و روغن کمپرسور را چک کنید؛ کویل‌های کندانسور (در نوع هوا خنک) را تمیز کنید.</li>
                <li>**عیب‌یابی:** عدم سرمایش کافی اغلب به دلیل کمبود مبرد یا خرابی کمپرسور است؛ صدای بلند ممکن است نشانه مشکلات بلبرینگ کمپرسور باشد.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۲ - چیلر تراکمی</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۳ - دیاگرام سیکل تبرید</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۴ - کمپرسور</p></div>
            </div>
        </section>

        <section id="cooling-towers">
            <h2>۹. برج‌های خنک‌کننده: دفع حرارت مازاد</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>برج‌های خنک‌کننده برای **دفع حرارت مازاد** در سیستم‌های سرمایشی بزرگ (چیلرهای آب خنک) و فرآیندهای صنعتی استفاده می‌شوند. آن‌ها با خنک کردن آب داغ برگشتی از کندانسور چیلر، اجازه می‌دهند که فرآیند تبرید به صورت مستمر و با راندمان بالا ادامه یابد.</p>
                <p>اصول کار بر مبنای **تبخیر** است: آب گرم ورودی در تماس با هوای محیط قرار می‌گیرد و تبخیر بخش کوچکی از آب، منجر به دفع مقدار قابل توجهی حرارت می‌شود. یک فن بزرگ برای تأمین جریان هوای لازم، این فرآیند خنک‌سازی را تسهیل می‌کند.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>انواع اصلی بر اساس نحوه جریان هوا شامل **برج‌های جریان مخالف (Counter-flow)** (کارایی بالا) و **برج‌های جریان متقاطع (Cross-flow)** هستند. همچنین برج‌ها می‌توانند از نوع **مدار باز** یا **مدار بسته** باشند.</p>
                <p>مشخصات فنی حیاتی شامل **نرخ جریان آب (GPM)**، **دمای حباب تر** و مواد پرکننده (Packing) است. نگهداری منظم شامل **کنترل کیفیت شیمیایی آب** برای جلوگیری از رسوب و **تمیز کردن پکینگ‌ها** است.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** کیفیت آب را به طور مستمر کنترل کنید (ضد رسوب و ضد خوردگی)؛ پکینگ‌ها و فیلترها را تمیز کنید.</li>
                <li>**عیب‌یابی:** کاهش بازدهی خنک‌کاری اغلب به دلیل رسوب روی پکینگ‌ها یا سرعت نامناسب فن است؛ لرزش زیاد می‌تواند ناشی از عدم تعادل فن باشد.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۵ - برج خنک‌کننده</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۶ - نمودار عملکرد برج</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۷ - فن و نازل‌ها</p></div>
            </div>
        </section>

        <section id="fan-coils">
            <h2>۱۰. فن‌کویل‌ها: توزیع حرارت و برودت منطقه‌ای</h2>
            <div class="content-block">
                <h3>عملکرد و کاربرد</h3>
                <p>فن‌کویل‌ها (Fan Coils) واحدهای ترمینال در سیستم‌های HVAC هستند که وظیفه **توزیع گرمایش و سرمایش** در فضای مشخص اتاق را بر عهده دارند. این دستگاه‌ها آب گرم یا آب سرد را دریافت کرده و با دمیدن هوا از روی کویل‌های حاوی این آب، دمای مطلوب را مستقیماً منتقل می‌کنند.</p>
                <p>مزیت اصلی فن‌کویل‌ها، امکان **کنترل مستقل دمای هر منطقه** است. عملکرد این واحدها شامل یک فن، یک کویل حرارتی، و یک فیلتر هوا است که به صورت محلی تهویه مطبوع را فراهم می‌آورد.</p>
            </div>
            <div class="content-block">
                <h3>انواع و مشخصات فنی</h3>
                <p>انواع فن‌کویل‌ها بر اساس محل نصب شامل **سقفی توکار**، **سقفی کاستی**، **دیواری** و **کانالی** هستند. مشخصات فنی شامل **ظرفیت سرمایشی/گرمایشی (BTU/hr)** و **حجم هوای خروجی (CFM)** است.</p>
                <p>**تمیز کردن ماهانه فیلترها** و سرویس فصلی کویل‌ها از الزامات نگهداری است. فیلتر کثیف یا خط تخلیه آب (درین) مسدود شده، می‌تواند کارایی را به شدت کاهش داده یا منجر به چکه کردن آب شود.</p>
            </div>
            <ul class="maintenance-list">
                <li>**نکات نگهداری:** فیلتر هوا را ماهانه تمیز یا تعویض کنید؛ خط تخلیه آب (درین) را به صورت دوره‌ای برای جلوگیری از گرفتگی بررسی کنید.</li>
                <li>**عیب‌یابی:** عدم خنک‌کاری یا گرمایش کافی ممکن است به دلیل گرفتگی کویل‌ها یا خرابی موتور فن باشد؛ چکه کردن آب نشانه مسدود شدن درین است.</li>
            </ul>
            <div class="images">
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۸ - فن‌کویل کاستی</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۲۹ - موتور فن و کویل</p></div>
                <div class="image-placeholder"><p>محل قرارگیری عکس ۳۰ - نقشه محل نصب</p></div>
            </div>
        </section>

        <footer>
            <p>&#169; ۲۰۲۵ سیستم‌های سیالات و تاسیسات. طراحی شده با هدف شفافیت، عملکرد و نوآوری.</p>
        </footer>

    </div> </div> <script>
    // جاوااسکریپت برای نمایش/پنهان کردن دکمه "بازگشت به بالا"
    window.onscroll = function() {
        scrollFunction();
    };

    function scrollFunction() {
        var backToTopButton = document.querySelector(".back-to-top");
        // اگر بیشتر از 300 پیکسل پیمایش کرد، دکمه را نشان بده
        if (document.body.scrollTop > 300 || document.documentElement.scrollTop > 300) {
            backToTopButton.style.display = "block";
        } else {
            backToTopButton.style.display = "none";
        }
    }
</script>

</body>
</html>
