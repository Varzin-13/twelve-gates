# مدل دوازده‌گیت — راهنمای اجرای پژوهش v0.32

## محیط پیشنهادی

از محیط مجازی Python استفاده کنید؛ از نصب سراسری با --break-system-packages خودداری کنید.

```bash
cd twelve-gates
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip numpy
```

## آزمون‌های اصلی

```bash
cd simulations
python3 test_model.py
python3 test_institutional_interfaces.py
python3 validate_calibration_registry.py
python3 validate_parameter_usage_registry.py
python3 validate_frozen_artifacts.py
python3 audit_schedule.py
cd ..
python3 formal/abstract_model_check.py
```

## فایل‌های اصلی

| فایل | نقش |
|---|---|
| twelve_gates_model.py | هستهٔ ABM؛ عامل‌های گیت و منطق مرحله‌ای |
| run_model.py | اجرای مدل از config و خط فرمان |
| results/baseline_config.json | پیکربندی پایه و فرضیات رفتاری |
| calibration_registry.json | منشأ و وضعیت نگاشت‌های تجربی |
| parameter_usage_registry.json | پارامترهای فعال، جزئی و غیرفعال |
| results/FROZEN_ARTIFACT_MANIFEST.json | hash artifactهای فریز‌شده |

## مرز صداقت

مدل با Python و NumPy اجرا می‌شود و به پکیج Mesa وابسته نیست. «قابل‌اجرا» به معنای «قابل‌اعتماد برای پیش‌بینی واقعی» نیست. رجیستری کالیبراسیون v0.32 دارای **۰ نگاشت تجربی پذیرفته‌شده** است. خروجی‌ها فقط پیامد پیکربندی‌ها و فرضیات مدل‌اند.

برای مرجع کامل به README.md، docs/FINAL_RESEARCH_STATUS_v0.32.md و docs/ABM_V2_ODD_SPEC.md مراجعه کنید.
