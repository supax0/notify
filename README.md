<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# مراقبة الملفات

**مراقبة تغيرات الملفات والأدلة**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تبلغ الحزمة عن الملفات التي أنشئت أو عدلت أو حذفت منذ آخر فحص. وتقارن لقطات من شجرة الأدلة، فسلوكها واحد على كل نظام.

## الميزات

- مراقبة ملف أو دليل أو شجرة كاملة
- الفحص عند الطلب، أو انتظار التغيرات بحد زمني
- لكل تغير نوعه ومساره ونوع مدخله

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add notify
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `مراقبة_الملفات.مراقبة` | `notify.watch` | المراقب |

## ملاحظات

- لا يرى التغير الذي يلغى بين فحصين.
- يقرأ كل فحص الشجرة المراقبة كلها، فاختر فترة أطول للأشجار الكبيرة.

## الاعتماديات

تثبت تلقائيا: [fnv](https://github.com/supax0/fnv)، [walkdir](https://github.com/supax0/walkdir)

## الترخيص

[MIT](LICENSE)

</div>
