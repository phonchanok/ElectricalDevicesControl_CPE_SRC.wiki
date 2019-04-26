1.การออกแบบหน้าจอ GUI

![](https://sv1.picz.in.th/images/2019/04/27/wkORzq.png)

2.Code
2.1การกำหนดตัวแปร และใส่ข้อมูลต่างๆที่ทำการเชื่อมต่อกับ netpie

![](https://sv1.picz.in.th/images/2019/04/27/wkOAze.png)

2.2 microgear.connect(appid, key, secret); การ Connect สำหรับเริ่มต้นการทำงาน microgear จะต้องทำการเชื่อมต่อไปที่ NETPIE
arguments

microgear.subscribe(topic); การ Subscribe ในการทำงาน microgear อาจจะมีความสนใจ topic ใดเป็นการเฉพาะ เราสามารถใช้ฟังก์ชั่น subscribe() ในการบอกรับ message ของ topic นั้นได้ และหาก topic นั้นเคยมีการ retain ข้อความไว้ microgear จะได้รับข้อความนั้นทุกครั้งที่ subscribe topic

![](https://sv1.picz.in.th/images/2019/04/27/wkOePD.png)
2.3เกิดขึ้นเมื่อ microgear เชื่อมต่อกับ netpie สำเร็จ
![](https://sv1.picz.in.th/images/2019/04/27/wkbn7z.png)

2.4 เมื่อมี message เข้ามา จะเกิด event นี้ขึ้น พร้อมกับส่งผ่านข้อมูลเกี่ยวกับ message นั้นมาทาง argument ของ callback function

![](https://sv1.picz.in.th/images/2019/04/27/wkOmm9.png)


2.5 เมื่อมี microgear ใน appid เดียวกัน online เข้ามาเชื่อมต่อ netpie

![](https://sv1.picz.in.th/images/2019/04/27/wkbd4a.png)

2.6 เกิดขึ้นเมื่อมี microgear ใน appid เดียวกัน offline หายไป

![](https://sv1.picz.in.th/images/2019/04/27/wkbf9Z.png)

2.7 เกิดขึ้นเมื่อมี error ขึ้นภายใน microgear

![](https://sv1.picz.in.th/images/2019/04/27/wkbtrl.png)

2.8 เกิดขึ้นเมื่อมี info ขึ้นภายใน microgear

![](https://sv1.picz.in.th/images/2019/04/27/wkbjsy.png)