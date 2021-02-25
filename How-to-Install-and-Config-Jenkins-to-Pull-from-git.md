# การติดตั้งและตั้งค่าเพื่อใช้งาน jenkins ร่วมกับ Git
### 1.โหลด Jenkins.war จาก https://www.jenkins.io/download/
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/Screenshot%202021-02-26%20010920.png?raw=true">

### 2.ทำการเรียกใช้ผ่าน cmd ด้วยคำสั่ง java -jar (ที่อยู่ของไฟล์ Jenkins.war) (แนะนำใช้ java version 8 และ 11)
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87.png?raw=true">

### 3.เสร็จแล้วให้เข้าใช้งานผ่าน http://localhost:8080/ (ถ้าพอร์ตไม่ว่าง ให้ปิดส่วนอื่นที่ใช้งานพอร์ตนี้ก่อน) แล้วทำการนำรหัสที่ได้จากการติดตั้งในข้อ 2 มาใส่
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%A3%E0%B8%AB%E0%B8%B1%E0%B8%AA%E0%B8%97%E0%B8%B5%E0%B9%88%E0%B9%84%E0%B8%94%E0%B9%89%E0%B8%88%E0%B8%B2%E0%B8%81%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87.png?raw=true">

### 4.เลือกติดตั้งตามที่มันแนะนำ
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/%E0%B8%81%E0%B8%94%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87.png?raw=true">

### 5.หลังจากนั้นมันจะให้ใส่ Username และ Password เพื่อใช้เข้าสู่ระบบ
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/login.png?raw=true">

### 6.หลังจากเข้าสู่ระบบได้แล้ว จะอยู่ที่หน้าหลักของ Jenkins ให้ไปที่ Manage Jenkins เพื่อลงปลั๊กอิน Robot Framwork
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/หน้าหลัก.png?raw=true">

### 7.เลือกเมนู Manage Plugin ตามภาพ 
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/ลงปลั้กอิน.png?raw=true">

### 8.ค้นหาโดยใช้คีย์เวิรฺ์ด Robot ในหมวด Availble จากนั้นเลือกและกด install without restart
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/robot.png?raw=true">

### 9.ต่อไปเราจะทำการใช้ jenkins ให้ทำงานร่วมกับ Github โดยสร้างโปรเจคและตั้งค่าดังนี้
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/สร้าง1.PNG?raw=true">
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%872.PNG?raw=true">
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%873.PNG?raw=true">
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%874.PNG?raw=true">

## เมื่อทำตามขั้นตอนเสร็จแล้ว ก็รอซักแปปนึงให้เค้าได้ดึงข้อมูลมา โดยจะมีสถานะแจ้งว่าสำเร็จหรือไม่สำเร็จ ก็ถือเป็นอันเสร็จ
<img src="https://github.com/nozamii/Assignment-1/blob/main/image_jenkins/success.png?raw=true">





