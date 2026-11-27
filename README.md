# เตี๋ยวหน้ามอ POS → APK

## วิธีที่ 1: build ด้วย GitHub Actions (ไม่ต้องติดตั้งอะไร)
1. สร้าง repo ใหม่บน GitHub แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวมโฟลเดอร์ .github)
2. ไปแท็บ Actions → รอ workflow "Build APK" เสร็จ (ราว 3-5 นาที)
3. เปิดงานที่เสร็จ → ดาวน์โหลด Artifact `noodle-pos-apk` → แตก zip จะได้ app-debug.apk
4. ส่งไฟล์เข้ามือถือ เปิดติดตั้ง (อนุญาต "ติดตั้งจากแหล่งที่ไม่รู้จัก")

## วิธีที่ 2: build บนเครื่องเอง
ต้องมี Node 20+, JDK 21, Android Studio/SDK
    npm install
    npx cap sync android
    cd android && ./gradlew assembleDebug
ไฟล์อยู่ที่ android/app/build/outputs/apk/debug/app-debug.apk

## แก้เว็บแล้วอัปเดตแอป
แก้ www/index.html แล้ว build ใหม่ตามขั้นตอนเดิม

หมายเหตุ: เป็น debug APK ใช้ติดตั้งเองได้ ถ้าจะขึ้น Play Store ต้องทำ release + signing (เป็น AAB)
