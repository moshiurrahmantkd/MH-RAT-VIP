# MH RAT — Full Source

## Structure

```
mh-rat/
├── android/          → Android client (YouTube disguise)
├── server/           → Admin Panel (Termux ready)
└── .github/workflows → Auto APK build
```

## Termux এ Admin Panel চালানো

```bash
# Termux এ ঢুকে
pkg update && pkg install nodejs git -y

# server ফোল্ডারে যাও
cd server

# dependency ইনস্টল
npm install

# চালু করো
node server.js
```

Panel খুলবে: `http://127.0.0.1:3000`

## Android Client

1. `android/` ফোল্ডার Android Studio তে Open করো
2. `RatService.kt` এ C2 URL বদলাও (Termux IP বা public server)
3. Build → Generate Signed Bundle / APK

## Important

- AES key client ও server দুই জায়গায় একই রাখো
- Termux localhost এর জন্য emulator/same device লাগবে
- Real device থেকে hit করতে চাইলে public IP বা ngrok ব্যবহার করো
