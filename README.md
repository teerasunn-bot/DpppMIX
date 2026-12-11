# BT Mixer สำหรับ Android

## วิธีที่ 1: สร้าง APK บนคลาวด์ (ไม่ต้องติดตั้งอะไรในเครื่อง)
1. สมัคร GitHub แล้วสร้าง repository ใหม่
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวมโฟลเดอร์ .github) ขึ้นไป
3. เปิดแท็บ Actions รอให้งาน "Build APK" เสร็จ (ประมาณ 5-10 นาที)
4. เปิดงานที่เสร็จแล้ว ดาวน์โหลดไฟล์ bt-mixer-apk จากส่วน Artifacts
5. แตกไฟล์ zip จะได้ app-debug.apk ส่งเข้าโทรศัพท์แล้วเปิดเพื่อติดตั้ง
   (ต้องอนุญาต "ติดตั้งแอปจากแหล่งที่ไม่รู้จัก")

## วิธีที่ 2: สร้างในเครื่อง
ต้องมี Node.js 20+, JDK 17 และ Android Studio
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android
จากนั้นกด Run ใน Android Studio หรือสั่ง cd android && ./gradlew assembleDebug

## แก้ไขโปรแกรม
แก้ที่ www/index.html แล้วสั่ง npx cap sync android ก่อน build ใหม่
