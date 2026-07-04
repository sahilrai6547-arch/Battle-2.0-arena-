# 📱 BATTLE 2.0 — Sirf Android Phone se App Banao (Bina Computer)

Bhai tumhare paas computer nahi hai koi baat nahi! Hum **cloud (internet)** ka use karke,
sirf phone se APK bana lenge. Neeche har step follow karo. 🎉

> ⏱️ Time: pehli baar ~1 ghanta lagega (Firebase + GitHub setup). Baad me har APK 5 min me.

---

## 🎯 Poora Plan (5 steps)

```
STEP 1: GitHub account + code upload   (phone se)
STEP 2: Firebase project banao          (phone browser se)
STEP 3: Firebase config code me daalo
STEP 4: Codemagic se APK build          (cloud pe banega)
STEP 5: APK phone me install            (ho gaya!)
```

---

## 🟢 STEP 1 — GitHub pe code daalo

GitHub = free jagah jahan code online rakhte hain (Codemagic yahin se code uthayega).

1. Phone browser me jao: **https://github.com** → **Sign up** (free account banao)
2. Login ke baad → **"+"** (upar right) → **New repository**
   - Name: `battle20`
   - **Private** select karo (taaki tumhara code secret rahe)
   - **Create repository**
3. Ab code upload karna hai. Do tarike:

   **Option A — GitHub website se (aasan):**
   - Repo page pe **"uploading an existing file"** link pe tap
   - Is `battle20` folder ki **saari files** select karke upload kar do
   - (folder structure maintain rehna chahiye — lib/, pubspec.yaml, etc.)

   **Option B — GitHub Mobile app + "Acode/Termux":**
   - Thoda technical, Option A hi use karo.

> 💡 Files bhejne ke liye: is workspace se pura `battle20` folder download karo,
> phir GitHub pe upload kar do.

---

## 🔥 STEP 2 — Firebase project banao (phone browser se)

1. Phone browser: **https://console.firebase.google.com**
2. Google account se login → **Add Project** → naam: `battle20` → Create
3. Project khulne ke baad ye 3 cheezein enable karo:
   - **Build → Authentication** → Get started → **Email/Password** → Enable → Save
   - **Build → Firestore Database** → Create database → *Production mode* → location chuno → Enable
   - **Build → Storage** → Get started → Next → Done

4. **Android app add karo:**
   - Project overview me **Android icon (</>)** ya "Add app" → Android
   - **Android package name**: `com.battle20.app` (ya jo chaaho, yaad rakhna)
   - **Register app**
   - **google-services.json** file download karo → ye important hai!
   - Baaki steps SKIP kar do (Codemagic sambhal lega)

---

## 🔗 STEP 3 — Firebase config code me daalo

Yahan thoda dhyaan se bhai:

### 3a. google-services.json
- Jo `google-services.json` download ki, usko GitHub repo me
  **`android/app/`** folder ke andar upload karo.

### 3b. firebase_options.dart
Normally ye `flutterfire configure` command banati hai (jo computer maangti hai).
Bina computer ke, ye values **manually** bharni hongi:

1. Firebase Console → **Project Settings** (⚙️ gear icon) → **General** tab
2. Neeche "Your apps" me apni Android app pe values milengi:
   - `apiKey`, `appId`, `messagingSenderId` (= Project number), `projectId`, `storageBucket`
3. In values ko `lib/firebase_options.dart` me `android` section me bhar do
   (GitHub pe file edit kar sakte ho — file pe tap → pencil ✏️ icon → edit → commit)

Example (apni values daalo):
```dart
static const FirebaseOptions android = FirebaseOptions(
  apiKey: 'AIzaSy...your-key',
  appId: '1:123456789:android:abc123',
  messagingSenderId: '123456789',
  projectId: 'battle20-xxxxx',
  storageBucket: 'battle20-xxxxx.appspot.com',
);
```

### 3c. Security Rules
- Firestore → Rules tab → `firestore.rules` file ka content paste → Publish
- Storage → Rules tab → `storage.rules` file ka content paste → Publish

---

## ☁️ STEP 4 — Codemagic se APK banao (cloud pe!)

Codemagic tumhare liye APK bana dega — computer ki zaroorat nahi.

1. Phone browser: **https://codemagic.io** → **Sign up with GitHub**
2. GitHub se login → apni `battle20` repo ko **authorize/connect** karo
3. Repo select → **Set up build**
4. Framework: **Flutter** select karo
5. Build type: **Android** → **APK** (release ya debug — pehli baar **debug** aasan)
6. **Start new build** dabao
7. 10-15 min wait karo (cloud pe build ho raha hai) ☕
8. Ho jaane pe **APK download link** milega → phone me download karo

> Codemagic free plan me har mahine kuch free build minutes milte hain — kaafi hai.

### Agar Codemagic me `codemagic.yaml` maange:
Neeche wali file repo me daal do (naam: `codemagic.yaml`, root me):

```yaml
workflows:
  android-build:
    name: BATTLE 2.0 Android
    environment:
      flutter: stable
    scripts:
      - flutter pub get
      - flutter build apk --debug
    artifacts:
      - build/**/outputs/**/*.apk
```

---

## 📲 STEP 5 — APK phone me install karo

1. Downloaded APK file pe tap
2. "Unknown sources / unknown apps install" allow karo (Settings me maangega)
3. Install → Open → **BATTLE 2.0 chal padi!** 🎉

---

## 👑 Pehla kaam app chalne ke baad

1. **Sabse pehle TUM signup karo** → tum automatic **ADMIN** ban jaoge
2. Profile → Admin Panel → code: **`BATTLE 2.00`**
3. Payments me apna QR upload karo
4. Tournament create karo → dosto ko APK bhejo → wo khelenge!

---

## ❓ Common dikkat

| Problem | Solution |
|---------|----------|
| Build fail — firebase_options error | Step 3b sahi se bhara? values check karo |
| Build fail — google-services.json | android/app/ me file daali? package name match karta hai? |
| Login nahi ho raha | Firebase me Email/Password enable kiya? |
| Deposit QR upload error | Storage enable + rules publish kiye? |
| APK install nahi ho raha | "Unknown sources" allow karo |

---

## 🤔 Doosra option: Termux (agar Codemagic na chale)

Termux se phone me hi Flutter chala sakte ho, par ye **slow + technical** hai:
1. F-Droid se **Termux** install karo (Play Store wala purana hai)
2. `pkg install git openjdk-17 wget` etc.
3. Flutter manually download + PATH set
4. `flutter build apk`

> Ye mushkil hai, isliye **Codemagic hi try karo pehle**. Bahut aasan hai.

---

Bhai koi bhi step pe atko to screenshot bhej dena / bata dena — main us step ka
aur detail me bata dunga! ⚔️
