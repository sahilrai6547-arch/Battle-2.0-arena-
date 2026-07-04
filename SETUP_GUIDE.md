# ⚔️ BATTLE 2.0 — Flutter + Firebase Setup Guide

Ye real Android app hai (Flutter) jisme Firebase se **real login, database, wallet, deposit/withdraw** sab chalega. Neeche step-by-step follow karo.

---

## ✅ Kya-kya bana hai (features)

| Feature | Status |
|--------|--------|
| Login / Signup (email + password) | ✅ |
| **Pehla user = Admin** (automatic) | ✅ |
| Home, Tournaments, Leaderboard, Wallet, Profile | ✅ |
| Tournament join (wallet se entry fee kate) | ✅ |
| **2 tarah ke tournament** — 💥 Per Kill & 🏆 Rank Prize (Top 10) | ✅ |
| Admin Panel (code `BATTLE 2.00` se lock) | ✅ |
| Create / Delete tournaments | ✅ |
| Users list + Ban | ✅ |
| **Deposit QR upload + UPI id** | ✅ |
| Deposit approve / reject | ✅ |
| **⚡ Auto-approve deposits toggle** | ✅ |
| Withdrawal approve / reject (with refund) | ✅ |

---

## 🧰 STEP 1 — Zaroori tools install karo (ek baar)

1. **Flutter SDK** install karo: https://docs.flutter.dev/get-started/install
   - Install ke baad check: `flutter doctor`
2. **Android Studio** (ya VS Code + Flutter extension)
3. Node.js (Firebase CLI ke liye): https://nodejs.org

---

## 🔥 STEP 2 — Firebase project banao

1. https://console.firebase.google.com pe jao → **Add Project** → naam do (e.g. `battle20`)
2. Left menu se ye 3 cheezein enable karo:
   - **Authentication** → Sign-in method → **Email/Password** ko **Enable** karo
   - **Firestore Database** → Create database → *Start in production mode*
   - **Storage** → Get started (QR / screenshots ke liye)

---

## 🔗 STEP 3 — App ko Firebase se jodo (FlutterFire CLI)

Terminal me `battle20` folder ke andar chalao:

```bash
# firebase CLI (ek baar)
npm install -g firebase-tools
firebase login

# flutterfire CLI (ek baar)
dart pub global activate flutterfire_cli

# ye command app ko tumhare firebase project se jod degi
# aur lib/firebase_options.dart ko REAL keys se bhar degi
flutterfire configure
```

- Jo project list aaye usme apna `battle20` chuno.
- Android (aur chaaho to iOS) select karo.
- Ye `android/app/google-services.json` aur `lib/firebase_options.dart` khud bana dega.

> ⚠️ `lib/firebase_options.dart` abhi placeholder hai — `flutterfire configure` isko automatically overwrite kar dega. Manually kuch mat bharo.

---

## 📦 STEP 4 — Packages install + Run

```bash
flutter pub get
flutter run
```

Phone (USB debugging ON) ya emulator pe app khul jaayegi. 🎉

---

## 🔐 STEP 5 — Security Rules lagao (important!)

Firebase Console me:

- **Firestore → Rules** tab me `firestore.rules` file ka content paste karo → Publish
- **Storage → Rules** tab me `storage.rules` file ka content paste karo → Publish

Ye rules ye ensure karte hain:
- Sirf admin tournaments bana/delete kar sake
- Sirf admin deposit/withdraw approve kar sake
- User apna hi data edit kar sake

---

## 👑 STEP 6 — Admin kaise banega?

- App me **sabse pehla jo signup karega wo automatic ADMIN ban jaayega** (code me handle hai — `AuthService.signUp`).
- To sabse pehle **tum apna account banao** → tum admin ho jaoge.
- Admin Panel kholne ke liye: Profile → **Admin Panel** → code daalo: **`BATTLE 2.00`**
  - Code galat = access nahi
  - Code sahi + admin flag = panel khulega

> Admin code badalna ho to `lib/utils/theme.dart` me `adminCode` change karo.

---

## 💳 STEP 7 — Payments kaise chalega (real)

1. Admin → Admin Panel → **💳 Payments**
2. **QR upload** karo (apna UPI QR) + UPI id likho → Save
3. User jab **Add Money** karega → usko tumhara QR dikhega → paisa bhejega → screenshot upload karega
4. Tumhare paas **Deposit Request** aayegi → **Approve** karte hi user ke wallet me paisa add ho jaayega
5. **⚡ Auto-Approve toggle** ON kar do to har deposit apne aap approve ho jaayega
6. **Withdrawal**: user request bhejega (paisa hold ho jaayega) → tum **Approve & Pay** (manually UPI se bhejo) ya **Reject** (paisa wapas)

---

## 📁 Project Structure

```
battle20/
├── lib/
│   ├── main.dart                 # app entry + auth gate
│   ├── firebase_options.dart     # (flutterfire configure se banega)
│   ├── models/                   # AppUser, Tournament, PaymentRequest
│   ├── services/                 # auth, tournament, payment, admin
│   ├── screens/
│   │   ├── auth/                 # login, signup
│   │   ├── home / tournaments / wallet / leaderboard / profile
│   │   └── admin/                # panel + create/matches/payments/users tabs
│   ├── widgets/                  # tournament card
│   └── utils/theme.dart          # colors + admin code
├── firestore.rules               # database security
├── storage.rules                 # storage security
└── pubspec.yaml
```

---

## ❓ Common problems

- **`firebase_options.dart` errors** → tumne `flutterfire configure` nahi chalaya. Step 3 dobara karo.
- **Gradle / minSdk error** → `android/app/build.gradle` me `minSdkVersion 21` (ya 23) kar do.
- **Image upload nahi ho raha** → Storage enable kiya? storage.rules publish kiye?
- **Login nahi ho raha** → Authentication me Email/Password enable kiya?

---

## 🚀 APK banana (dosto ko bhejne ke liye)

```bash
flutter build apk --release
```
APK milega yahan: `build/app/outputs/flutter-apk/app-release.apk`

---

Koi dikkat aaye to bata dena bhai — main help kar dunga! ⚔️
```
