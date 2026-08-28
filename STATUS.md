# 📍 STATUS — oracle-plus

## ⚠️ RETIRED as source of truth (2026-08-29)

**This app was merged into the MyMoney cockpit as the 👤 ตัวตน zone** (owner 2026-08-28:
*"ว่าจะเอาไป merge เข้า มาย money"* — full-zone option chosen).

- Live home: `mymoney/cockpit/public/oracle.mjs` (generated from this repo's `index.html`,
  one-shot transform 2026-08-29) + `me.mjs` (zone: 🔮 ดูดวง · 🧠 ผลเทสต์ · 📁 เอกสารส่วนตัว).
- **Edit the mymoney copy from now on** — changes here will NOT reach the cockpit.
- Differences in the merged copy: CSS scoped + bridged to cockpit light/dark tokens; the
  never-configured Supabase "ฐานข้อมูลร่วม" replaced by the cockpit's local
  `/api/personal/readings` (data home `_PersonalHub/`); print hides the cockpit shell;
  psy results can be saved into the hub's test history.
- `index.html` here still works standalone (open the file) — kept as the pre-merge original.
