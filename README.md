

````markdown
# 🚀 Expo EAS → Google Play Store Deployment Guide

Production-ready automated pipeline using Expo EAS + Google Play Console.

---

## 📦 Architecture Overview

Your Code → Expo Build Servers → Google Play API → Play Console

---

## 🏗 Step 1: Google Cloud Setup

### 1️⃣ Create Project
Go to: https://console.cloud.google.com/  
Create a new project (use your app name).

### 2️⃣ Create Service Account
IAM & Admin → Service Accounts

- Create Service Account
- Name: `eas-deploy-manager`
- Role: Editor

### 3️⃣ Generate JSON Key

- Open Service Account
- Keys → Add Key → Create New Key
- Select JSON
- Download securely (DO NOT COMMIT)

---

## 🎮 Step 2: Play Console Authorization

Go to: https://play.google.com/console/

Users & Permissions → Invite New User

- Add Service Account email
- Grant:
  - Admin
  - OR App-level:
    - Create and edit apps
    - Manage store listings

---

## ⚙ Step 3: Expo Integration

Run:

```bash
eas credentials
````

Select:

* Android
* Production
* Google Service Account Key
* Upload JSON file

---

## 🚀 Deployment

### Full Automation

```bash
eas build --platform android --auto-submit
```

### Manual Submission

```bash
eas submit --platform android
```

---

## 📦 Package Identity

Ensure app.json:

```json
"android": {
  "package": "com.yourdomain.appname"
}
```

---

## 🔐 Security

Add to `.gitignore`:

```
*.json
!app.json
!package.json
```

---

## ❗ Common Errors

* Enable Google Play Developer API
* Play account must be verified ($25 fee paid)
* App must exist in Play Console before first submission

---

## 🏁 Recommended Workflow

1. Update version
2. Commit code
3. Run:
   eas build --platform android --auto-submit
4. Test in Internal Track
5. Promote to Production

---

## 📊 Deployment Summary

| Step | Platform     | Action                 |
| ---- | ------------ | ---------------------- |
| 1    | Google Cloud | Create Service Account |
| 2    | Play Console | Grant Permissions      |
| 3    | Expo         | Upload JSON Key        |
| 4    | EAS CLI      | Build + Submit         |

---

Made with ❤️ using Expo EAS

````

---

# 📘 2️⃣ Notion-Style Documentation (Clean + Structured)

---

# 🚀 Expo EAS → Google Play Store

## 🎯 Goal
Automate Android app deployment using:
- Expo EAS
- Google Cloud Service Account
- Google Play Console

---

# 🧠 System Architecture

> Code → Expo Servers → Google Play API → Play Store

---

# 🏗 Google Cloud Setup

### ✅ Create Project
- Visit Google Cloud Console
- Create new project

---

### ✅ Create Service Account
Location:
> IAM & Admin → Service Accounts

Settings:
- Name: eas-deploy-manager
- Role: Editor

---

### ✅ Generate JSON Key
Steps:
1. Open Service Account
2. Go to Keys
3. Create JSON key
4. Download securely

⚠️ Never commit this file.

---

# 🎮 Play Console Setup

### Invite Service Account

Location:
> Users & Permissions

Add email and grant:
- Admin  
OR  
- App-level permissions

---

# ⚙ Expo Integration

Run:

```bash
eas credentials
````

Follow:

* Android
* Production
* Upload JSON key

---

# 🚀 Deployment Options

### 🔥 Automatic Build + Submit

```bash
eas build --platform android --auto-submit
```

### 📤 Manual Submit

```bash
eas submit --platform android
```

---

# 🔐 Security Checklist

* Google Play Developer API enabled
* Play account verified
* App created in console
* JSON key in `.gitignore`

---

# 🏁 Production Workflow

1. Update version
2. Commit
3. Build
4. Internal Test
5. Promote to Production

---

# 🧠 3️⃣ Visual Architecture Diagram

Here’s a clean professional diagram you can use:

```
┌───────────────────┐
│   Your Local Code │
└─────────┬─────────┘
          │ git push
          ▼
┌───────────────────┐
│  Expo EAS Build   │
│   (Cloud Servers) │
└─────────┬─────────┘
          │ Uses
          │ Service Account JSON
          ▼
┌───────────────────┐
│ Google Play API   │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Play Console      │
│ Internal Testing  │
│ Production Track  │
└───────────────────┘
```

---

# 🔥 Ultra Clean Diagram (Presentation Ready)

```
Developer
   ↓
Expo CLI
   ↓
EAS Cloud Build
   ↓
Google Service Account
   ↓
Google Play Developer API
   ↓
Play Console
```

---


