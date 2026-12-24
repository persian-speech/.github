<p align="center"><img src="https://raw.githubusercontent.com/persian-speech/.github/main/profile/nevisa-logo.svg" alt="Nevisa · نویسا" height="72"></p>

<div dir="rtl">

# نویسا

نویسا پلتفرم گفتار و متن فارسی، ساختهٔ شرکت عصر گویش پرداز است: گفتار را به متن، متن را به گفتار و تصویر را به نوشته تبدیل می‌کند و متن را ویرایش می‌کند. آن را در مرورگر، ویندوز، اوبونتو، اندروید، Word، ربات تلگرام و بله، API و روی سرور سازمان خودتان می‌توانید به کار ببرید.

**[ورود به پلتفرم](https://persianspeech.com) · [راهنمای توسعه‌دهندگان](https://github.com/persian-speech/nevisa-developers/blob/main/docs/fa/README.md) · [آزمایش API](https://persianspeech.com/dashboard/developers) · [English](#nevisa)**

## سرویس‌ها

| سرویس | چه می‌کند |
|---|---|
| **نویسا لایو** | تایپ گفتاری زنده با میکروفون. گفتار به ۹۴ زبان پشتیبانی می‌شود و تمرکز اصلی روی فارسی است. مدل‌های فارسی سبک‌تر هم هست |
| **نویسا فایل** | پیاده‌سازی فایل صوتی و ویدئویی با زمان هر کلمه و تشخیص گوینده‌ها؛ بازبینی متن همگام با صدا و خروجی Word، TXT، SRT و JSON |
| **نویسا فیوژن** | ترکیب نتیجهٔ مدل‌های لایو و فایل، برای گفتار زنده و فایل |
| **آریانا** | تبدیل متن به گفتار با صداهای نوا، آوا، ندا، لایت و مینی؛ ساخت صدا از روی نمونه در مدل‌هایی که این قابلیت را دارند |
| **Bina** | استخراج متن از تصویر و PDF |
| **مدل زبانی و ویرایشگر هوشمند** | گفت‌وگو، خلاصه‌سازی، ویرایش و بازنویسی متن |

## کجا می‌توانید از نویسا استفاده کنید

| محصول | نسخه | توضیح |
|---|---|---|
| **پلتفرم آنلاین** | <span dir="ltr">1.22.0</span> | همهٔ سرویس‌ها در مرورگر. پس از تأیید شمارهٔ موبایل، بستهٔ رایگان یک‌هفته‌ای فعال می‌شود |
| **نویسا دسکتاپ** | <span dir="ltr">2.10.4</span> | ویندوز و اوبونتو. در هر برنامه‌ای که باز است تایپ گفتاری می‌کند، آنلاین یا با اشتراک آفلاین |
| **نویسا موبایل** | <span dir="ltr">0.6.2</span> | اندروید، آنلاین و آفلاین |
| **افزونهٔ Word** | <span dir="ltr">0.5.0</span> | تایپ گفتاری، بررسی املا و نیم‌فاصله و نشانه‌گذاری، پیشنهاد ویرایشی، معادل‌های مصوب فرهنگستان و تبدیل عدد و تاریخ ([راهنما](https://github.com/persian-speech/nevisa-developers/blob/main/docs/word-addin/README.md)) |
| **ربات تلگرام و بله** | - | استفاده از نویسا درون پیام‌رسان، با همان حساب پلتفرم |
| **نویسا سازمانی** | <span dir="ltr">2.2.0</span> | نصب روی سرور سازمان، بدون نیاز به اینترنت |

برنامه‌ها و راهنمای نصب در بخش دانلود [پلتفرم](https://persianspeech.com) هستند.

## نویسا سازمانی

- صدا، متن و مدل‌ها روی سرور خود سازمان می‌مانند و کار روزمره به اینترنت نیاز ندارد.
- دو نسخه دارد: CPU، و GPU برای سرعت و ظرفیت بیشتر.
- ماژول‌های گفتار به متن، متن به گفتار، OCR و مدل زبانی بر اساس نیاز سازمان انتخاب می‌شوند.
- با نصب‌کنندهٔ لینوکس نصب می‌شود. نسخهٔ CPU به شکل ماشین مجازی آماده (OVA) هم عرضه می‌شود.
- مجوز به قفل سخت‌افزاری UniKey وابسته است.

## برای توسعه‌دهندگان

با کلید API شخصی می‌توانید گفتار به متن (فایل و زنده)، متن به گفتار، OCR و مدل زبانی را در برنامهٔ خود به کار ببرید. API مدل زبانی با OpenAI سازگار است. سقف درخواست در دقیقه به بستهٔ حساب بستگی دارد.

۱. [کلید API بسازید](https://persianspeech.com/dashboard/account/api-keys).<br>
۲. درخواست‌ها را در [صفحهٔ آزمایش](https://persianspeech.com/dashboard/developers) امتحان کنید.<br>
۳. از [راهنما و نمونه‌کدهای Python، JavaScript و cURL](https://github.com/persian-speech/nevisa-developers) شروع کنید.

## پشتیبانی

برای مسائل حساب، فایل‌ها و مجوز سازمانی از داخل پلتفرم تیکت بفرستید یا با <span dir="ltr">۰۲۱-۶۱۹۳۱۱۱۲</span> تماس بگیرید. پرسش‌های API و نمونه‌کد را در [Issues](https://github.com/persian-speech/nevisa-developers/issues) مطرح کنید. گزارش امنیتی را طبق [SECURITY.md](https://github.com/persian-speech/.github/blob/main/SECURITY.md) بفرستید.

</div>

---

# Nevisa

Nevisa is a Persian speech and text platform by ASR Gooyesh Pardaz. It turns speech into text, text into speech and images into text, and it edits what you write. Use it in the browser, on Windows, Ubuntu and Android, in Word, in Telegram and Bale, through an API, or on your organization's own server.

**[Open the platform](https://persianspeech.com) · [Developer guide](https://github.com/persian-speech/nevisa-developers/blob/main/docs/en/README.md) · [API playground](https://persianspeech.com/dashboard/developers)**

## Services

| Service | What it does |
|---|---|
| **Nevisa Live** | Live voice typing from the microphone. Speech in 94 languages, with Persian as the main focus; lighter Persian models are available |
| **Nevisa File** | Audio and video transcription with word times and speaker detection, review in sync with the audio, and export to Word, TXT, SRT and JSON |
| **Nevisa Fusion** | Combines the results of the live and file models, for live speech and files |
| **Ariana** | Text to speech with the Nava, Ava, Neda, Lite and Mini voices; voice cloning from a sample in the models that support it |
| **Bina** | Text extraction from images and PDF |
| **Language model and smart editor** | Chat, summarizing, editing and rewriting |

## Where you can use it

| Product | Version | Notes |
|---|---|---|
| **Online platform** | 1.22.0 | Every service in the browser. A free one-week package starts once you verify your mobile number |
| **Nevisa Desktop** | 2.10.4 | Windows and Ubuntu. Voice typing into any open application, online or with an offline subscription |
| **Nevisa Mobile** | 0.6.2 | Android, online and offline |
| **Word add-in** | 0.5.0 | Dictation, checks for spelling, half-spaces and punctuation, editing suggestions, Persian Academy terms, number and date conversion ([guide, in Persian](https://github.com/persian-speech/nevisa-developers/blob/main/docs/word-addin/README.md)) |
| **Telegram and Bale bots** | - | Nevisa inside the messenger, with the same platform account |
| **Nevisa Enterprise** | 2.2.0 | Installed on your organization's server, no internet needed |

Apps and installation guides are in the downloads section of [the platform](https://persianspeech.com).

## Nevisa Enterprise

- Audio, text and models stay on your own server, and daily work needs no internet connection.
- It comes in a CPU edition and a GPU edition, the latter for more speed and capacity.
- Choose the modules you need: speech to text, text to speech, OCR and the language model.
- It is installed with a Linux installer. The CPU edition is also available as a ready virtual machine (OVA).
- The licence is tied to a UniKey hardware key.

## For developers

A personal API key gives your application speech to text (files and live), text to speech, OCR and the language model. The language model API is OpenAI-compatible. The number of requests per minute depends on your account's package.

1. [Create an API key](https://persianspeech.com/dashboard/account/api-keys).
2. Try requests in the [playground](https://persianspeech.com/dashboard/developers).
3. Start from the [guide and the Python, JavaScript and cURL examples](https://github.com/persian-speech/nevisa-developers).

## Support

For accounts, files and enterprise licences, open a ticket inside [the platform](https://persianspeech.com) or call +98 21 6193 1112. For API and sample-code questions, use [Issues](https://github.com/persian-speech/nevisa-developers/issues). Report vulnerabilities as described in [SECURITY.md](https://github.com/persian-speech/.github/blob/main/SECURITY.md).
