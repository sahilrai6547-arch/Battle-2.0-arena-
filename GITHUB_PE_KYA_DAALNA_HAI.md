# 📤 GitHub pe kya code daalna hai?

## ✅ Jawab: POORA `battle20` folder daalna hai

Ye jitni files/folders hain — **sab ki sab** GitHub pe upload karni hain.
Kuch bhi chhodna nahi. Folder structure bhi waisa hi rehna chahiye.

---

## 📁 Ye sab daalna hai (folders + files):

```
battle20/
│
├── 📄 pubspec.yaml              ← ZAROORI (packages ki list)
├── 📄 codemagic.yaml           ← ZAROORI (cloud build config)
├── 📄 analysis_options.yaml
├── 📄 firestore.rules
├── 📄 storage.rules
├── 📄 .gitignore
├── 📄 README.md
├── 📄 SETUP_GUIDE.md
├── 📄 BINA_COMPUTER_GUIDE.md
│
├── 📁 lib/                     ← ZAROORI (pura Dart code)
│   ├── main.dart
│   ├── firebase_options.dart
│   ├── models/   (3 files)
│   ├── services/ (4 files)
│   ├── screens/  (login, home, wallet, admin/, etc.)
│   ├── widgets/  (tournament_card.dart)
│   └── utils/    (theme.dart)
│
├── 📁 android/                 ← ZAROORI (APK build ke liye)
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradle.properties
│   ├── gradle/wrapper/...
│   └── app/
│       ├── build.gradle
│       └── src/main/
│           ├── AndroidManifest.xml
│           ├── kotlin/.../MainActivity.kt
│           └── res/  (icon + styles)
│
└── 📁 assets/images/           ← app icon
    └── app_icon.png
```

---

## 🔑 Sabse zaroori files (ye na bhoolo):

| File/Folder | Kyun zaroori |
|-------------|--------------|
| `lib/` | Pura app ka code |
| `android/` | Ye na ho to APK **nahi** banega |
| `pubspec.yaml` | Packages ki list |
| `codemagic.yaml` | Codemagic ko batata hai kaise build karna hai |

---

## 📲 GitHub pe upload kaise karein (phone se):

### Sabse aasan tarika:
1. Is workspace se pura **`battle20` folder download** karo (ZIP me)
2. Phone me ZIP **extract** karo (RAR/ZIP app se)
3. GitHub.com → apni `battle20` repo → **Add file → Upload files**
4. Extract kiya hua folder ki **saari files drag/select** karke upload karo
5. Neeche **Commit changes** dabao

> ⚠️ GitHub website ek baar me bahut files leti hai, par agar dikkat aaye
> to folder-by-folder upload karo (pehle lib/, phir android/, etc.)

---

## ❌ Ye SKIP kar sakte ho (agar dikhe to):
- `build/` folder (agar bana ho)
- `.dart_tool/` folder
- `android/local.properties`

Ye Codemagic khud bana lega — inki zaroorat nahi.

---

## ⏭️ GitHub pe daalne ke baad:
Aage ka kaam **BINA_COMPUTER_GUIDE.md** me hai:
- STEP 2: Firebase project
- STEP 3: config daalo
- STEP 4: Codemagic se APK banao
- STEP 5: install!

---

Bhai koi file upload me atke to bata dena! ⚔️
