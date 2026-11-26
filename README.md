<p align="center"><img src="assets/banner.svg" alt="editPDF — Scan, sign, convert and manage documents" width="100%"/></p>
<p align="center"><a href="https://editpdf.info/"><img src="https://img.shields.io/badge/Website-editpdf.info-0e4a57?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a></p>
<p align="center"><img src="https://img.shields.io/badge/status-in_development-f59e0b?style=flat-square" alt="status"/> <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android"/> <img src="https://img.shields.io/badge/source-private-555?style=flat-square&logo=github" alt="source private"/> <img src="https://img.shields.io/badge/by-Wushang_Labs-111?style=flat-square" alt="Wushang Labs"/></p>
---

## ✨ Overview

editPDF is an Android document toolkit: scan paper into PDFs, e-sign documents, convert and compress images, and manage files with an offline-first file manager that syncs to the cloud. Built on a feature-first clean architecture with BLoC.

> **Status:** in active development. Scanner, eSign, image tools, accounts and file management work today; more PDF tools are on the roadmap.

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top"><h3>📷 Document scanner</h3>Camera capture with B&W, Enhance and Magic Color filters → PDF</td>
<td width="50%" valign="top"><h3>✍️ eSign PDF</h3>Place, drag, rotate and resize a signature at exact PDF coordinates</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>🖼️ Convert & compress images</h3>Batch PNG/WebP/HEIC/BMP/TIFF → JPG in background isolates</td>
<td width="50%" valign="top"><h3>📁 Offline-first files</h3>SQLite + Firestore real-time sync, favourites, recycle bin</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>📊 Create documents</h3>Slides editor with layouts and themes; spreadsheet grid</td>
<td width="50%" valign="top"><h3>🔐 Accounts</h3>Email, Google, Facebook, guest; OTP password reset</td>
</tr>
<tr>
<td width="50%" valign="top"><h3>☁️ Cloud backup</h3>Backup and auto-backup to the cloud</td>
<td width="50%" valign="top"><h3>🌐 20+ languages</h3>Plus dark / light / system themes</td>
</tr>
</table>

## 🧱 Tech stack

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"/>
  <img src="https://img.shields.io/badge/BLoC-1E88E5?style=for-the-badge" alt="BLoC"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase"/>
  <img src="https://img.shields.io/badge/Cloud_Functions-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Functions"/>
  <img src="https://img.shields.io/badge/Syncfusion_PDF-FF6F00?style=for-the-badge" alt="Syncfusion PDF"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/ML_Kit-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="ML Kit"/>
</p>

## 🏗️ Architecture

<p align="center"><img src="assets/architecture.svg" alt="editPDF architecture diagram" width="100%"/></p>

## 🔍 Engineering highlights

- Feature-first **clean architecture**: BLoC + GetIt DI + GoRouter shell routing
- **Offline-first** file manager: SQLite as source of truth, merged with a Firestore real-time stream
- Custom OTP password reset in Cloud Functions: SHA-256-hashed codes, 60s rate limit, 5-attempt cap
- Firestore rules prevent users from self-granting premium or subscription status
- Heavy image work (conversion, compression) runs in background isolates to keep the UI smooth

## 🔒 About this repository

This is a **product showcase**. The source code, credentials and signing keys are private. Happy to walk through the architecture and code in an interview — reach out below.

---

<p align="center">
  Designed & built by <a href="https://github.com/theajay17"><b>Ajay Kumar Saw</b></a> · Wushang Labs<br/><br/>
  <a href="https://www.linkedin.com/in/ajay-kumar-saw-775aa832a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sawajay303@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://play.google.com/store/apps/dev?id=4822433550844528613"><img src="https://img.shields.io/badge/All_apps-Google_Play-34A853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play"/></a>
</p>
