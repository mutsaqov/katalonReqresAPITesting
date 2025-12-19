# API Automation Testing using Katalon Studio (Reqres.in)

## 1. Project Overview 
Project ini mendemonstrasikan pengujian API menggunakan Katalon Studio pada endpoint Reqres.in. Sesuai dengan soal test, maka skenario mencakup:
1. **CASE A:** TestCase_01_GetListUsers
2. **CASE B:** TestCase_02_GetSingleUser
3. **CASE C:** TestCase_03_PutUpdateUser
4. **CASE D:** TestCase_04_PostRegisterUser

## 2. Technical Implementation & Global Variables 
Demonstrasi API testing ini memanfaatkan Global Variables sebagai jembatan data antar Test Case dengan catatan sebagai berikut:
1. `${GlobalVariable.baseUrl}`: Ini digunakan sebagai base URL di semua Object Repository agar lebih mudah dimaintain.
2. `${GlobalVariable.extractedEmail}`: Sedangkan Global Variables ini adalah untuk menyimpan hasil parsing email dari CASE B dan digunakan sebagai parameter pada CASE D.

## 3. API Security & Access Strategy
Dalam demonstrasi test ini saya melakukan analisis untuk mekanisme keamanan dari endpoint Redres.in. Ternyata saya menemukan 2 jalur akses:
1. **Public/Unauthorized Access:** API Reqres ini memang free dan bisa diakses langsung tanpa authentikasi oleh public user, tetapi user perlu melewati proses verifikasi **Cloudflare** sehingga ketika di hit via katalon akan memberikan feedback error 403 forbidden.
2. **Authorized Developer Access:** Saya melakukan register ke reqres.in untuk mendapatkan akses developer (free mode). Setelah create project maka secara otomatis reqres memberikan public project key yang saya gunakan untuk authentikasi hit API Reqres
**IMPLEMENTASINYA:** Saya menggunakan **Token-based Auth** pada header untuk setiap request. Dan pendekatan ini harusnya mendekati real case di project atau testing API dalam pekerjaan.

## 4. Test Summary
Seluruh skenario telah dijalankan dalam satu Test Suite dan berhasil mendapatkan status Passed. Berikut ringkasan datanya:


| Case | Deskripsi | Method | Result | Output Utama |
| :--- | :--- | :--- | :--- | :--- |
| **CASE A** | Get List Users | GET | `200 OK` | Verifikasi akses list user |
| **CASE B** | Get Single User | GET | `200 OK` | Parsing email: `janet.weaver@reqres.in` |
| **CASE C** | Update Data | PUT | `200 OK` | Update Nama: `Mariana Jane Lover` |
| **CASE D** | Register User | POST | `200 OK` | Token: `QpwL5tke4Pnpja7X2` |


> **Note:** Dokumentasi eksekusi lengkap dapat dilihat pada folder `Screenshoot/`.


##5. Evidence: If using Public/Unauthorized Access vs Authorized Developer Access

**Using Public/Unauthorized Access:**
![Error 403 Console](Screenshoot/Failed403ForbiddenAccess.jpg)

**Using Authorized Developer Access:**
![Success Console](Screenshoot/SuccessExecutions_UsingTesSuites.jpg)


>**"Note: Untuk memudahkan proses review, API Key saat ini disertakan dalam project profile.**