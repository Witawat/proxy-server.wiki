# Home — proxy-server

ยินดีต้อนรับสู่ wiki ของ **proxy-server** — โปรแกรม proxy ที่เทียบเท่า CCProxy (HTTP/HTTPS/SOCKS5) พร้อม WebUI จัดการทั้งหมด ทำงานเป็น `.exe` เดียว หรือเป็น Windows Service

**v0.5.0** · ภาษาไทยหลัก · รายละเอียดเต็มใน README/CHANGELOG ที่ repo

## เริ่มต้น

- [วิธีติดตั้งและอัปเดต](ติดตั้งและอัปเดต) — โหมด exe / Windows Service / คำสั่ง
- [ตั้งค่าใช้งาน](ตั้งค่าใช้งาน) — config.yaml ทุกช่อง + WebUI + เซิร์ฟเวอร์
- [การแก้ปัญหา (Troubleshooting)](การแก้ปัญหา) — 403/407/429/502, log, port, CA, Connection ถ้าไม่ผ่าน
- [FAQ / คำถามพบบ่อย](FAQ) — auth แบบมีทั้ง user และ IP, หลัง Nginx/Cloudflare, DDNS, MITM vs tunnel

## สถาปัตยกรรมสั้น ๆ

```
proxy-server.exe
├── src/proxy/       # tunnel engine (default) + auth/filter/limiter/cache/dns/...
├── src/webui/       # FastAPI + SPA (ส่วนจัดการ)
├── src/service/     # Windows Service wrapper (pywin32)
├── config.yaml      # ข้าง exe (dev: รากโปรเจกต์)
└── certs/ logs/     # CA + access/error log (สร้างอัตโนมัติ)
```

- **engine tunnel** (default) — HTTPS ผ่าน cert จริง (เหมือน CCProxy, ไม่เห็นเนื้อหา, ใช้ข้ามวงแลน/DDNS)
- **engine mitm** — mitmproxy MITM HTTPS (เห็น domain/activity, ต้องติดตั้ง ca.crt, เหมาะวง LAN)

## แหล่งข้อมูลเพิ่มเติม

- API docs: `docs/CONFIG.md`, `docs/ARCHITECTURE.md` ใน repo
- ตรวจสอบสถานะ: `README.md`, `CHANGELOG.md`
