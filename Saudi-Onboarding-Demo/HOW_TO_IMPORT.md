# كيفية استيراد المشروع إلى Xcode

## الطريقة 1: إنشاء مشروع جديد ونسخ الملفات (الأسهل)

### الخطوة 1: إنشاء مشروع Xcode جديد
1. افتح **Xcode**
2. اضغط على **File → New → Project**
3. اختر **iOS** → **App**
4. املأ البيانات:
   - **Product Name:** `SaudiOnboardingDemo`
   - **Organization Identifier:** `com.yourcompany` (أو أي identifier تريده)
   - **Interface:** `SwiftUI`
   - **Language:** `Swift`
   - **Minimum Deployments:** `iOS 16.0`
5. احفظ المشروع في مكان معين

### الخطوة 2: حذف الملفات الافتراضية
احذف الملفات التالية من المشروع (Right-click → Delete → Move to Trash):
- `ContentView.swift` (سنستبدله بملفنا)
- `SaudiOnboardingDemoApp.swift` (سنستبدله بملفنا)

### الخطوة 3: إضافة الملفات إلى المشروع
1. في Finder، افتح مجلد `Saudi-Onboarding-Demo/SaudiOnboardingDemo/`
2. اسحب المجلدات التالية إلى Xcode Project Navigator:
   - `Models/`
   - `Services/`
   - `Utilities/`
   - `Views/`
   - `ViewModels/` (إن وُجد)
3. تأكد من تحديد:
   - ✅ **Copy items if needed**
   - ✅ **Create groups**
   - ✅ **Add to targets: SaudiOnboardingDemo**

4. اسحب ملف `SaudiOnboardingDemoApp.swift` إلى المشروع

### الخطوة 4: إضافة Info.plist Permissions
1. افتح `Info.plist` في Xcode
2. أضف المفاتيح التالية:

**للكاميرا:**
- **Key:** `Privacy - Camera Usage Description`
- **Value:** `نحتاج للوصول إلى الكاميرا لتصوير الهوية والتحقق من الوجه`

**للموقع:**
- **Key:** `Privacy - Location When In Use Usage Description`
- **Value:** `نحتاج للوصول إلى موقعك لتحديد عنوان المنزل والعمل على الخريطة`

أو يمكنك نسخ محتوى `Info.plist` من المشروع مباشرة.

### الخطوة 5: ضبط Deployment Target
1. اضغط على اسم المشروع في Project Navigator
2. في **General** tab:
   - **Minimum Deployments:** `iOS 16.0`

### الخطوة 6: Build & Run
1. اختر Simulator (iPhone 14 Pro أو أحدث)
2. اضغط على **Command + R** أو زر **Run** ▶️
3. التطبيق يجب أن يعمل الآن!

---

## الطريقة 2: إنشاء مشروع Xcode من Command Line (للمتقدمين)

إذا كنت تريد إنشاء ملف `.xcodeproj` بشكل يدوي، يمكنك استخدام:

```bash
cd Saudi-Onboarding-Demo
# سيتم إضافة سكريبت لإنشاء .xcodeproj لاحقاً
```

---

## الملاحظات المهمة

### 🚨 اختبار الكاميرا
- **Simulator:** الكاميرا لن تعمل على Simulator
- **جهاز حقيقي:** لاختبار الكاميرا، يجب تشغيل التطبيق على iPhone حقيقي

### 🗺️ اختبار MapKit
- MapKit يعمل على Simulator ولكن أفضل على جهاز حقيقي
- تأكد من إعطاء Location Permission

### 📱 الأجهزة المدعومة
- iPhone (iOS 16.0+)
- iPad (iOS 16.0+)

### 🎨 الألوان
التطبيق يستخدم Light Mode فقط حالياً. لإضافة Dark Mode، يمكنك تطوير ذلك لاحقاً.

---

## الهيكل النهائي في Xcode

بعد إضافة الملفات، يجب أن يكون الهيكل كالتالي:

```
SaudiOnboardingDemo/
├── SaudiOnboardingDemoApp.swift
├── Models/
│   ├── RegistrationData.swift
│   ├── SaudiIdOcrResponse.swift
│   └── Enums.swift
├── Services/
│   ├── OcrService.swift
│   ├── FaceMatchService.swift
│   └── ValidationService.swift
├── Utilities/
│   ├── Constants.swift
│   └── RegexPatterns.swift
├── Views/
│   ├── ContentView.swift
│   ├── SuccessView.swift
│   ├── Components/
│   │   ├── ProgressBar.swift
│   │   ├── CustomButton.swift
│   │   ├── CustomTextField.swift
│   │   ├── CustomPicker.swift
│   │   ├── ImagePicker.swift
│   │   └── MapView.swift
│   └── Steps/
│       ├── Step0_PhoneOTPView.swift
│       ├── Step1_KYCBasicView.swift
│       ├── Step2_IDScanOCRView.swift
│       ├── Step3_NamesView.swift
│       ├── Step4_ContactMaritalView.swift
│       ├── Step5_JobIncomeView.swift
│       ├── Step6_NationalAddressView.swift
│       ├── Step7_AccountDetailsView.swift
│       └── Step8_LoginCredentialsView.swift
├── Assets.xcassets/
└── Info.plist
```

---

## استكشاف الأخطاء

### خطأ: "Cannot find type 'RegistrationData'"
- تأكد من إضافة جميع ملفات `Models/` إلى المشروع
- Clean Build Folder: **Product → Clean Build Folder** (Shift + Command + K)

### خطأ: "Cannot find 'AppColors' in scope"
- تأكد من إضافة `Utilities/Constants.swift`

### خطأ Camera Permissions
- تأكد من إضافة `NSCameraUsageDescription` في Info.plist

---

## التطوير والتخصيص

لتخصيص التطبيق:

1. **تغيير الألوان:** عدّل `Utilities/Constants.swift`
2. **تعديل Regex:** عدّل `Utilities/RegexPatterns.swift`
3. **إضافة حقول جديدة:** عدّل `Models/RegistrationData.swift`
4. **تغيير الخطوات:** عدّل الـ Views المطلوبة

---

**نتمنى لك تجربة ممتعة! 🚀**
