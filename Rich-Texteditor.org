* 1.วิธีการติดตั้ง Rich Texteditor
1.1 ติดตั้ง assembly
เริ่มโดยการที่ copy ไฟล์ด้านล่างนี้ไปยัง bin ในโฟล์เดอร์โปรแกรม
- richtexteditor.dll
- NetSpell.SpellChecker.dll
- richtexteditor.lic
ควรจะใช้ "richtexteditor" ในโฟลเดอร์และแฟ้มทั้งหมดที่ประกอบด้วยไดเรกทอรีของเว็บไซต์ MVC

1.2 เพิ่ม Uploader httpModule ของ web.config httpModules รายการเพื่อให้ RichTextEditor เพื่ออัปโหลดแฟ้มขนาดใหญ่ คุณต้องเพิ่ม Uploader HttpModule โปรแกรมประยุกต์ของคุณ
IIS 5.0, 6.0 and IIS 7.0 Classic mode


* 2.วิธีการใช้ Editor in a MVC page (.cshtml)
 	a. เข้าระบบของโปรแกรม RichTextEditor control in MVC controller และ Editor.LoadFormData method to เพื่อดึงเนื้อหาจาก the RTE
Editor Editor1 = new Editor(System.Web.HttpContext.Current, "Editor1");
Editor1.LoadFormData("Type here...");
Editor1.MvcInit();
ViewBag.Editor = Editor1.MvcGetString();
 	b. แทรก a RTE instance ลงบนหน้า
@Html.Raw(ViewBag.Editor


* 3.หน้าจอการแสดงผลลัพธ์


* 4. Sample Code
Editor Editor1 = new Editor(System.Web.HttpContext.Current, "Editor1");
Editor1.LoadFormData("Type here...");
Editor1.MvcInit();
ViewBag.Editor = Editor1.MvcGetString();
 
