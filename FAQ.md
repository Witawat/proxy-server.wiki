# FAQ

## Q. proxy ตอบ 403 ทั้งที่ user/pass “ถูกต้อง”?

user/pass ที่ถูกต้องจะได้ผ่าน (ไม่ใช่ 403) — 403 หมายถึงตัว **IP หรือ domain** ถูกบล็อก:

- IP ไม่อยู่ใน `ip_whitelist` / อยู่ใน `ip_blacklist` / โดน rule deny → เปิด `mode: auto` ทั้ง whitelist + users = OR (v0.5.0) หรือเพิ่ม IP เข้า whitelist
- domain ถูก filter block (`block_domains`/adblock)
- ดู `logs/error.log` ตรง `[proxy-deny] ... reason:`

## Q. ทำไม “เชื่อมต่อผ่าน proxy ได้เฉพาะบาง IP”

ตรวจ `ip_whitelist` — ต้องเพิ่ม IP/ช่วงที่ต้องการ (“210.1.61.160-210.1.61.170” เป็นรูปแบบช่วง) · เปิด WebUI → ผู้ใช้และสิทธิ์ → IP whitelist/blacklist

## Q. ใช้ IP จริง (หลัง Nginx/Cloudflare) ไม่ได้

เปิด `proxy.trust_forwarded_for: true` — เรื่องนี้จะให้ proxy เกลี้ยง IP จาก X-Forwarded-For · เตือน: เปิดเฉพาะเมื่อ front บังคับ XFF เท่านั้น

## Q. อยากดูว่าใครใช้ / ดาวน์โหลดเท่าไหร่

- WebUI → “การจราจร” — realtime (SSE 1 วิ) + ตารางต่อเครื่อง (rx/tx แยก) + คลิก “ส่งออก CSV”
- “กิจกรรมล่าสุด” แสดงเมื่อ IP เปิด host ไหน / status อะไร
- “ลูกค้าที่ใช้งานมากที่สุด” — top 10 + บล็อก IP

## Q. MITM กับ tunnel เลือกไหน

| | tunnel (default) | mitm |
|---|---|---|
| HTTPS | ผ่าน cert จริง (เหมือน CCProxy) | ดักดูเนื้อหา (ต้องติดตั้ง ca.crt) |
| ยอมSSL pinning | ✅ | ❌ |
| เหมาะกับ | ข้ามวงแลน/DDNS/เครื่องลูกไม่คุม | วง LAN / คุมเครื่องได้ |
| เห็น content | ❌ | ✅ (ดารา domain/URL) |

สลับได้ที่ WebUI → ตั้งค่า → Proxy → Engine (เปลี่ยนแล้ว restart อัตโนมัติ)

## Q. user ให้ใช้พร้อมกันกี่คน / จำกัดความเร็ว

- ต่อ user: `max_connections`, `bandwidth_kbps` (ใน “ผู้ใช้และสิทธิ์”)
- ต่อ IP: `limits.per_ip_connections` / `per_ip_bandwidth_kbps`
- รายวัน: `quota.daily_mb_per_ip/user` (เกิน 429 + แจ้งเตือน webhook/Telegram ได้)

## Q. อยากเปิดให้ LAN เข้าอินเทอร์เน็ต

1. config: `webui.host: "0.0.0.0"` + เปิดพอร์ต WebUI + proxy 18081/socks 1080 ในไฟร์วอลล์/เราเตอร์
2. เครื่องลูก: ตั้ง proxy “manual” → host = IP ของเครื่องรัน, port 18081 (HTTP) / 1080 (SOCKS5)

## Q. ใช้ DDNS/จากเน็ตนอก

เลือก engine **tunnel** + port forward (18081/1080) บน router → เปิด DDNS — proxy เห็น content ไม่ได้ (ยังเห็น host/กิจกรรม) ตามการออกแบบ (เหมือน CCProxy)

## Q. proxy ทำงานเป็น service แต่ WebUI ไม่เข้า

เช็ค service state: `.\proxy-server.exe status` · port fallback: อ่าน `logs/error.log` (WebUI ไปพอร์ตสำรองถ้าชน เช่น 8082) · host ต้อง 0.0.0.0 ถ้าเข้าแบบ remote

## Q. ค่า config ที่พิมพ์ผิดแล้ว “โปรแกรมเงียบ”

ตอนนี้ schedule/regex/user ซ้ำ จะ error ตอนโหลด config (v0.5.0: fail-closed) — เปิด WebUI จะเห็นข้อผิดหรือ `config.yaml` ตรวจสอบใหม่ บันทึกจาก WebUI ได้อัตโนมัติ (validate ทุกครั้ง)
- ถ้า proxy ยังรันไม่ขึ้น: เช็ค error.log เริ่มต้น หรือรัน exe ที่ console (build เป็น console=True — เห็น traceback)

## Q. เปิดพอร์ต proxy ห้าม IP ต่างประเทศ/ลีสต์อะไรเพิ่ม

มี 2 ทาง: `ip_blacklist` (CIDR/เดี่ยว/ช่วง) + หน้า rules (deny/allow ตาม user/IP + schedule) — เก็บไว้หัวข้อ “ตั้งค่าใช้งาน”
