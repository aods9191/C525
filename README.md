# OMODA C5 EV Dashboard
Android 8.0+ | Kotlin + Jetpack Compose | Simulator only

## วิธี Build APK ผ่าน GitHub
1. แตก ZIP และสร้าง repository ใหม่บน GitHub (ตั้งชื่อได้ตามต้องการ)
2. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดจาก ZIP ไปยัง root ของ repository โดยคงโครงสร้างเดิม โดยเฉพาะ `.github/workflows/build-apk.yml` หากอัปโหลดผ่านเว็บแล้วโฟลเดอร์ซ่อนหาย ให้สร้างไฟล์นี้ด้วย Add file > Create new file และคัดลอกเนื้อหาจากต้นฉบับ
3. Commit ไปยัง branch main
4. เปิด Actions > Build Android APK > Run workflow > Run workflow (หาก push เริ่มงานแล้ว ให้เปิดงานนั้นได้เลย)
5. เมื่อสำเร็จ เปิดหน้ารันงานและดาวน์โหลด artifact OMODA-C5-EV-Dashboard-APK
6. แตก ZIP ของ artifact จะพบ app-debug.apk นำไปติดตั้งบน Android โดยอนุญาตการติดตั้งจากแหล่งที่ใช้เปิด APK หากระบบถาม

## Build configuration
JDK 17, Gradle 8.7, AGP 8.5.2, Kotlin 1.9.24, Compose compiler 1.5.14, Android SDK 34.
Workflow installs Gradle directly; no Gradle wrapper required for CI.
Debug APK is signed automatically with a debug key; not a production release.
This project displays simulated vehicle data, not real vehicle telemetry.
Build has not been executed in the preparation environment; check GitHub Actions logs for actual build results.
