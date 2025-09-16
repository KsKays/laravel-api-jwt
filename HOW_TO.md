
### สิ่งที่ต้องมี

  * **XAMPP:** สำหรับจำลอง web server (Apache, MySQL) และ PHP
  * **Composer:** สำหรับจัดการ package ของ PHP
  * **Git:** สำหรับโคลนโปรเจกต์จาก GitHub
  * **Visual Studio Code (VS Code):** โปรแกรมแก้ไขโค้ด
  * **VS Code Extensions:**
      * **SQLite:** สำหรับจัดการฐานข้อมูล SQLite (ถ้าโปรเจกต์ใช้)
      * **Markdown All in One:** ช่วยในการเขียนไฟล์ Markdown

### ขั้นตอนการทำงาน

1.  **โคลนโปรเจกต์ (Clone Project):**

      * เปิด **Terminal** หรือ **Command Prompt**
      * ใช้คำสั่ง `git` เพื่อดาวน์โหลดโปรเจกต์:
        ```bash
        git clone https://github.com/naruapon/laravel-api.git
        ```

2.  **ตั้งค่า PHP Extensions ใน XAMPP:**

      * ไปที่โฟลเดอร์ **XAMPP** แล้วเปิดไฟล์ **`php.ini`**
      * ค้นหาบรรทัดที่มี `;extension=gd` และ `;extension=zip`
      * ลบเครื่องหมาย `;` หน้าบรรทัดทั้งสองออก เพื่อเปิดใช้งาน Extensions:
        ```ini
        extension=gd
        extension=zip
        ```
      * **Save** ไฟล์และ **Restart XAMPP Apache**

3.  **ติดตั้ง Dependencies ของโปรเจกต์:**

      * เข้าไปในโฟลเดอร์โปรเจกต์ที่โคลนมา
      * รันคำสั่ง `composer` เพื่อติดตั้ง library ที่จำเป็น:
        ```bash
        composer update
        ```

4.  **ตั้งค่าไฟล์ `.env`:**

      * เปลี่ยนชื่อไฟล์ **`.env.example`** ให้เป็น **`.env`**
      * สร้าง Application Key และ JWT Secret:
        ```bash
        php artisan key:generate
        php artisan jwt:secret
        ```

5.  **สร้างฐานข้อมูล (Run Migrations และ Seeders):**

      * รันคำสั่งเพื่อสร้างตารางและใส่ข้อมูลเริ่มต้นลงในฐานข้อมูล:
        ```bash
        php artisan migrate
        php artisan db:seed
        ```

6.  **เริ่มใช้งานเซิร์ฟเวอร์:**

      * รันคำสั่งเพื่อเปิดเซิร์ฟเวอร์จำลองของ Laravel:
        ```bash
        php artisan serve
        ```
      * เมื่อเซิร์ฟเวอร์ทำงานแล้ว จะมีข้อความแสดง URL เช่น `http://127.0.0.1:8000`

7.  **ทดสอบ API ด้วย Swagger UI:**

      * เปิดเบราว์เซอร์และไปที่ URL สำหรับดูเอกสาร API:

        ```
        http://127.0.0.1:8000/api/documentation
        ```

      * **ขั้นตอนการรับ Token:**

          * คลิกที่ EndPoint **`/api/register`** เพื่อลงทะเบียนผู้ใช้ใหม่
          * คลิก **Try it out** และใส่ข้อมูลแล้วกด **Execute**
          * จากนั้นไปที่ EndPoint **`/api/login`** เพื่อเข้าสู่ระบบ
          * คลิก **Try it out**, ใส่ข้อมูลที่ลงทะเบียนไว้ แล้วกด **Execute**
          * คัดลอกค่า **`token`** ที่ได้จาก Response

      * **ขั้นตอนการใช้งาน Token:**

          * คลิกปุ่ม **Authorize** ที่ด้านบนของหน้าจอ
          * วางค่า **`token`** ที่คัดลอกมาลงในช่อง **Value**
          * คลิก **Authorize** เพื่อยืนยันการใช้งาน
          * หลังจากนี้ คุณจะสามารถทดสอบ EndPoint อื่นๆ ที่ต้องใช้การยืนยันตัวตนได้แล้ว


     * **เอกสารประกอบการสอน:**
           https://drive.google.com/drive/folders/1RJTG34dQXxsXNyYl7lh5Q233ZxFIux79