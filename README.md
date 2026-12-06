# Sorkari Form Autofill

Fills Bangladesh government and bank job application forms for you (English and Bangla labels). Works in Chrome, Edge and Brave.

> ## ⚠️ Remember one thing
> **If you forget your username, and especially your password, your data will be gone forever.**
> Your information is protected with extreme encryption, and your password is the key.
> Once you lose your password, no one can access your information. We cannot reset it or recover your data.
> Keep a backup file (see [Protect your data](#protect-your-data)).

## Install (Chrome / Edge / Brave)

1. Unzip this folder.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the `gov-form-autofill` folder.
4. Pin the extension. Click it and fill your profile once.
5. Open the application form, click the extension, then **Fill this page** (or press `Alt+Shift+F`).

**Updating:** do **not** remove the extension, because that deletes your saved data. Replace the files in the same folder and press the reload button on the extension's card.

## Cloud sync (optional)

Sign in with a username and a password to keep your profiles on all your devices.

1. Open the extension, type a username and a password (at least 8 characters).
2. Press **Create account**. Next time, press **Sign in**.
3. Your profiles, photo and signature sync automatically.

Without cloud sync, your data is saved in this browser only. Text and small copies of your photo and signature may also sync through your Chrome/Google account.

For developers: see `firebase-config.js` for the one-time Firebase setup. After that, users only need a username and password.

## Protect your data

- Write down your username and password and keep them somewhere safe.
- Press **Save backup file** often. Keep the file in a safe place (Google Drive, email to yourself, or a pen drive). The backup keeps your full-quality photo and signature.
- If you lose your password, restore from your backup: create a new account with a new username, then press **Load backup file**.
- If you forget only your username but are still signed in on a device, it is shown at the top of the extension.

## Notes

- CAPTCHA, OTP, passwords, file uploads (except your saved Photo/Signature) and other checkboxes are never touched. The only exception is the Masters "If Applicable" tick, which is ticked when you fill Masters info.
- The declaration checkbox on the final page is never ticked for you.
- Green outline = filled. Orange dashed outline = not recognised, fill it manually.
- Always re-check every field before the final **Submit**.

---

## বাংলায় সংক্ষেপে

**⚠ গুরুত্বপূর্ণ:** আপনি যদি ইউজারনেম, বিশেষ করে পাসওয়ার্ড ভুলে যান, তাহলে আপনার সব তথ্য চিরতরে হারিয়ে যাবে। কারণ আপনার তথ্য অত্যন্ত শক্তিশালী এনক্রিপশন দিয়ে সুরক্ষিত, আর পাসওয়ার্ডই তার চাবি। পাসওয়ার্ড হারালে কেউ, এমনকি আমরাও, আপনার তথ্য খুলতে পারব না।

- ইউজারনেম ও পাসওয়ার্ড লিখে নিরাপদ জায়গায় রাখুন।
- নিয়মিত **Save backup file** চাপুন এবং ফাইলটি Google Drive বা অন্য নিরাপদ জায়গায় রাখুন।
- পাসওয়ার্ড হারালে নতুন ইউজারনেম দিয়ে একাউন্ট খুলে **Load backup file** দিয়ে ব্যাকআপ ফেরত আনতে পারবেন।
