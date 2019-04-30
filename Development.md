**การออกแบบหน้าตาGUI**

ขั้นตอนแรกเราได้ทำการศึกษาเกี่ยวกับโปรแกรม Android studio ซึ่งเราใช้ในการออกแบบจากนั้นเราได้ทำการออกแบบหน้าตา GUI ของเราโดยมีลักษณะดังนี้ในตอนแรก

จากนั้นเราได้เพิ่ม code เพื่อควบคุมการทำงานของปุ่มกด ให้ แสดงสถานะ On/Off


**การรับและส่งค่าขึ้นบน Netpie ของ ESP32**

ขั้นตอนแรกเราได้ทำการศึกษาเกี่ยวกับโปรแกรม Arduio ซึ่งเราใช้เป็นตัวกลางในการสื่อสารของตัวซอฟต์แวร์Esp32 กับ Netpie

![](https://sv1.picz.in.th/images/2019/04/27/wko822.png)

จากนั้นเราได้ทำการทดลองว่า code ที่เราใส่เข้าไปนั้น ได้เชื่อมกับ netpie หรือไม่

**Integration1**

1.การสั่งปิดเปิดไฟโดยสามมารถส่งค่ามือถือขึ้นบนNet pie ได้ และทำการรับค่าจากNet pie ได้

![](https://sv1.picz.in.th/images/2019/04/30/wT6QIV.png)

จากรูป เป็นการส่งค่าจากมือถือขึ้นไปบน Net pie โดยการกดปุ่ม togglebutton จากมือถือ

Microgear.chat เป็นการส่งค่าขึ้นไปบน Net pie แล้วทำการกดปุ่มแล้วปรากฎข้อความขึ้นเป็น On1 Off1


**Integration2**

1.ทำการปิดเปิดไฟผ่านESP32ได้

![](https://sv1.picz.in.th/images/2019/04/30/wTn6dE.jpg)

อุปกรณ์ ESP32

![](https://sv1.picz.in.th/images/2019/04/30/wT68Eq.png)

จากรูป เป็นการสร้างเงื่อนไขขึ้นมาเพื่อที่จะทำให้สามารถเปิดปิดไฟได้ โดยเราจะทำการเปิดปิดไฟผ่าน ESP32 เราจะทำการกำหนดคำว่า On มีค่าเป็น Active Low และ Off มีค่าเป็น Active High

เมื่อทำการปิดไฟผ่าน ESP 32
![](https://sv1.picz.in.th/images/2019/04/30/wTnAae.jpg)

เมื่อทำการเปิดไฟผ่าน ESP 32

![](https://www.234.in.th/images/2019/04/30/59301746_2104863896478739_1504918585892405248_n.jpg)


**Integration3**

1.ทำการปิดเปิดไฟโดยสั่งการจากNet pieได้

![](https://sv1.picz.in.th/images/2019/04/30/wTrSUz.png)

จากรูป ทำการสร้างปุ่ม toggle บน freeboard

![](https://sv1.picz.in.th/images/2019/04/30/wTrYr8.png)

ทำการเพิ่ม toggle state ใส่ ONTOGGLEON ACTION และ ONTOGGLEOFF ACTION

**Integration4**

1.ทำการปิดเปิดไฟโดยผ่านมือถือได้

![](https://sv1.picz.in.th/images/2019/04/30/wT6QIV.png)
โดยทำการเชื่อมต่อกับอุปกรณ์ดังรูป

![](https://sv1.picz.in.th/images/2019/04/30/wtZU0N.jpg)