**การออกแบบ**

1.การออกแบบหน้า Interface


![](https://sv1.picz.in.th/images/2019/04/16/tM5nC0.png)

1.ปุ่มเปิด-ปิด ไฟภายในห้องนอน

2.ปุ่มเปิด-ปิด ไฟภายในห้องน้ำ

3.ปุ่มเปิด-ปิด บริเวณหน้าตู้เสื้อผ้า

4.ปุ่มเปิด-ปิด พัดลม

5.ปุ่ม แสดงสถานะ




**การเชื่อมต่ออุปกรณ์กับโปรแกรม Arduino**

 เราจะต้องทำการเชื่อมต่ออุปกรณ์ก่อน จึงจะสามารถใช้งานได้ โดยมีวิธีการดังนี้

1.เริ่มต้นด้วยกันเชื่อมต่ออุปกรณ์กับคอมพิวเตอร์

2.เลือก Tools -> Port -> เลือก Port ที่เราใช้เชื่อมกับคอมพิวเตอร์

3.ทำการ upload เมื่อขึ้น done แสดงว่าบอร์ดของเรานั้นสามารถใช้ได้



**การติดตั้ง ESP32**

1.เปิดโปรแกรม Arduino

![](https://sv1.picz.in.th/images/2019/04/17/tMEKYz.png)

2.เลือก File -> Preference

![](https://img.live/images/2019/04/16/esp32.png)

3.จากนั้นจะได้หน้าต่างแบบนี้ขึ้นมา
![](https://img.live/images/2019/04/16/esp321.png)
ในช่อง Additional Borads Manager URLs: ให้ใส่ https://dl.espressif.com/dl/package_esp32_index.json ลงในช่อง แล้วกดปุ่ม OK

4.จากนั้นให้กดปุ่ม Tools -> Board: “…” -> Boards Manager
![](https://sv1.picz.in.th/images/2019/04/17/wWxN8v.png)

5.พอหน้าต่างเด้งขึ้นมา รอให้แทปด้านล่าง Update หรือ Download ให้เสร็จก่อน จากนั้นพิมพ์ตรงช่องค้นหาว่า “esp32” แล้วทำการกด install
![](https://sv1.picz.in.th/images/2019/04/17/tMEcuR.png)

6.วิธีการตรวจสอบว่า ESP32 ติดตั้งเรียบร้อยแล้วให้ไปที่ Tools -> Borads : “…” -> เลือก ThaiEasyElec's ESPino32
![](https://sv1.picz.in.th/images/2019/04/17/wWxtln.png)

7.จากนั้นเลือก Port แล้วทำการ upload เมื่อขึ้น done แสดงว่าทำการ upload เสร็จสิ้นแล้ว



**การติดตั้ง Microgear**

1.Download Microgear จาก Github
![](https://sv1.picz.in.th/images/2019/04/17/tME6Xg.png)

2.เมื่อ download เสร็จแล้ว ทำการแตกไฟล์ลงไปใน libraries ของ Arduino
![](https://sv1.picz.in.th/images/2019/04/17/tMEpA9.png)

3.เข้าโปรแกรม Arduino
เลือก File -> Examples -> เลือก Microgear ที่เราทำการติดตั้งไว้ 
![](https://sv1.picz.in.th/images/2019/04/17/tMb3Ua.png)

4.ทำการ upload เมื่อขึ้น done แสดงว่าทำการ upload เสร็จสิ้นแล้ว

**การเชื่อมต่ออุปกรณ์ ESp32 กับ NETPIE**

1.เข้า NETPIE ทำการ login
![](https://sv1.picz.in.th/images/2019/04/17/tMl2Z2.png)

2.เลือก RESOURCES -> FREEBOARDS
![](https://sv1.picz.in.th/images/2019/04/17/wWxwGg.png)

3.กด ADD PANE -> เลือก toggle -> กด OK
![](https://sv1.picz.in.th/images/2019/04/17/tMAB4Q.png)

4.จากนั้นจะมีหน้าต่างขึ้นมา ทำการใส่ ONTOGGLEON ACTION และ ONTOGGLEOFF ACTION 
![](https://sv1.picz.in.th/images/2019/04/17/tMPiGE.png)
จากนั้นกด SAVE

5.เขียนโปรแกรมในการเปิดปิดไฟ โดยใช้ Arduino แล้วใส่ APP ID,KEY และ SECRET ที่ได้จาก NETPIE พร้อมทั้งใส่ ssid และ password ที่ใช้ในการเชื่อมต่อ เพื่อให้สามารถเชื่อมต่อกันได้ แล้วสามารถทำการเปิด-ปิดไฟได้
![](https://sv1.picz.in.th/images/2019/04/17/tMPIwl.png)
![](https://sv1.picz.in.th/images/2019/04/17/tMsWJv.png)
