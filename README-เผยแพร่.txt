เว็บโรงเรียนเมืองแคนวิทยาคม — ชุดไฟล์เว็บ static (ข้อมูล ณ 8 ธ.ค. 2569)
============================================================
ในโฟลเดอร์นี้ index.html คือหน้าเว็บทั้งหมด, photos/ และ files/ คือรูปและเอกสาร
ต้องอัปโหลดทั้งโฟลเดอร์ (ไม่ใช่ไฟล์เดียว) และ index.html ต้องอยู่ชั้นนอกสุด

ข้อควรรู้
- เป็นแบบอ่านอย่างเดียว: ปุ่มแก้ไข/เพิ่ม/ลบ ในหน้าเว็บจะไม่ปรากฏ
- ฟอร์มร้องเรียน/ลิงก์ Google Apps Script ยังใช้ได้ตามเดิม (เป็นลิงก์ภายนอก)
- ต้องการแก้เนื้อหา: แจ้งให้ Claude แก้ในเว็บต้นฉบับ แล้วขอส่งออกชุดใหม่ นำไปอัปโหลดทับ
  (หรือแก้ข้อความใน index.html ตรงบล็อก window.BAKED ด้วยตนเอง)

วิธีที่ 1: Cloudflare Pages (ง่ายสุด ไม่ต้องใช้ Git)
 1. สมัคร dash.cloudflare.com > Workers & Pages > Create > Pages > Upload assets
 2. ตั้งชื่อโปรเจกต์ เช่น mkw-school > ลากโฟลเดอร์ site-static ลงไป > Deploy
 3. ได้ที่อยู่ mkw-school.pages.dev
 4. โดเมนของโรงเรียน: แท็บ Custom domains > ใส่ mkw.ssk.in.th แล้วทำตามที่แจ้ง

วิธีที่ 2: Netlify (ลากวางได้เช่นกัน)
 1. สมัคร app.netlify.com > Add new site > Deploy manually
 2. ลากโฟลเดอร์ site-static ลงช่อง > ได้ที่อยู่ xxxx.netlify.app
 3. โดเมนเอง: Domain management > Add a domain

วิธีที่ 3: GitHub Pages (เหมาะถ้าจะอัปเดตบ่อย)
 1. สมัคร github.com > New repository ชื่อ mkw-school (Public)
 2. Add file > Upload files > ลากไฟล์และโฟลเดอร์ "ข้างใน" site-static ทั้งหมด > Commit
 3. Settings > Pages > Source: Deploy from a branch > Branch: main / (root) > Save
 4. รอ 1-2 นาที ได้ที่อยู่ https://ชื่อผู้ใช้.github.io/mkw-school/
 5. โดเมนเอง: ช่อง Custom domain ใส่ mkw.ssk.in.th

ใช้โดเมน mkw.ssk.in.th
- ตอนนี้โดเมนนี้ชี้ไปที่ WordPress เดิม ถ้าจะย้ายมาใช้โฮสต์ฟรี ต้องไปแก้ DNS ที่ผู้ให้บริการโดเมน .in.th
  โดยเพิ่มระเบียน CNAME ของ mkw ชี้ไปที่: (Cloudflare) mkw-school.pages.dev / (Netlify) xxxx.netlify.app /
  (GitHub) ชื่อผู้ใช้.github.io — และต้องมีสิทธิ์จัดการ DNS ของ ssk.in.th (อาจต้องขอผู้ดูแลโดเมน)
- ถ้าทำ DNS ไม่ได้ ใช้ที่อยู่ .pages.dev / .netlify.app / .github.io ไปก่อนได้
