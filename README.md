Last updated: 2026-12-02

# مكتبة configparser للغة APL

كلمات عربية إضافية للغة APL (configparser).

## التثبيت

```
عمار مكتبة تحميل configparser
```

أو من داخل مشروعك:

```apl
استورد configparser
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مُكوِّن_إعدادات` | `configparser.ConfigParser` | دالة |
| `افتراضي_إعدادات` | `config.defaults` | دالة |
| `تكوين_افتراضي` | `configparser.DEFAULTSECT` | دالة |
| `اقرأ_إعداد` | `config.read` | دالة |
| `اقرأ_ملف` | `config.read_file` | دالة |
| `اقرأ_سلسلة` | `config.read_string` | دالة |
| `اقرأ_قاموس_إعدادات` | `config.read_dict` | دالة |
| `اكتب_إعداد` | `config.write` | دالة |
| `اكتب_ملف` | `config.write` | دالة |
| `أضف_قسم` | `config.add_section` | دالة |
| `أزل_قسم` | `config.remove_section` | دالة |
| `يوجد_قسم` | `config.has_section` | دالة |
| `الأقسام` | `config.sections` | دالة |
| `ضع` | `config.set` | دالة |
| `احصل` | `config.get` | دالة |
| `أزل_خيار` | `config.remove_option` | دالة |
| `يوجد_خيار` | `config.has_option` | دالة |
| `الخيارات` | `config.options` | دالة |
| `احصل_عدد_صحيح` | `config.getint` | دالة |
| `احصل_عدد_عشري` | `config.getfloat` | دالة |
| `احصل_منطقي` | `config.getboolean` | دالة |
| `items` | `config.items` | دالة |
| `احصل_كل` | `config.items` | دالة |
| `BasicInterpolation` | `configparser.BasicInterpolation` | دالة |
| `ExtendedInterpolation` | `configparser.ExtendedInterpolation` | دالة |
| `RawConfigParser` | `configparser.RawConfigParser` | دالة |
| `مفاتيح_افتراضية` | `config.defaults` | دالة |
| `بادئة_تعليق` | `config._comment_prefixes` | دالة |
| `DEFAULT` | `configparser.DEFAULTSECT` | دالة |
| `الافتراضي` | `configparser.DEFAULTSECT` | دالة |
| `أنشئ_مُكوِّن` | `configparser.ConfigParser` | دالة |
| `محلل_إعدادات` | `configparser.ConfigParser` | دالة |
| `مُكوِّن` | `configparser.ConfigParser` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `configparser_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
