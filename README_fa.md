# ترجمه فارسی Lichii

فایل ترجمه: `lichii_fa.ts`
زبان: فارسی (`fa`) — ۳۳۳۷ رشته، همه ترجمه‌شده.

## دانلود فایل ترجمه

`lichii_fa.ts` را در پوشه `dist/languages` مخزن Lichii بگذارید.

## افزودن به build

کار دیگری لازم نیست. فایل `src/lichii/CMakeLists.txt` همه فایل‌های `dist/languages/*.ts` را با glob پیدا می‌کند:

```cmake
file(GLOB_RECURSE LANGUAGES_TS ${LICHII_QT_LANGUAGES}/*.ts)
```

این glob هنگام configure اجرا می‌شود. پس بعد از گذاشتن فایل، CMake را دوباره configure کنید:

```bash
cmake -B build -DENABLE_QT_TRANSLATION=ON
cmake --build build
```

`lrelease` فایل را به `fa.qm` تبدیل می‌کند و داخل برنامه بسته‌بندی می‌شود. برای بررسی سریع خود فایل:

```bash
lrelease dist/languages/lichii_fa.ts -qm /tmp/lichii_fa.qm
```

## اجرای برنامه با فارسی

- در برنامه: `Settings` → `Interface` → `Launcher language` → `فارسی`.
- یا در `qt-config.ini`: `language=fa`.
- یا سیستم‌عامل را روی فارسی بگذارید و گزینه `<System>` را انتخاب کنید.

## راست‌به‌چپ

این فایل فقط متن‌ها را ترجمه می‌کند. چیدمان راست‌به‌چپ کار جداگانه‌ای است:

- `QApplication::setLayoutDirection(Qt::RightToLeft)` یا `translator.setLanguage` با `fa`.
- `main_window.cpp` و ویجت‌های Spotlight ممکن است به آینه‌کردن چیدمان نیاز داشته باشند.
- تا آن زمان، متن فارسی در چیدمان چپ‌به‌راست نشان داده می‌شود.

## بروزرسانی ترجمه

بعد از تغییر متن‌ها در کد:

```bash
lupdate -recursive -locations relative -no-obsolete -source-language en_US \
  -target-language fa -I src/lichii -I src src/lichii -ts dist/languages/lichii_fa.ts
```

سپس رشته‌های تازه را در Qt Linguist ترجمه کنید.
