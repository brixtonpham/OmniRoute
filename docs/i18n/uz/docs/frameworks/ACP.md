# ACP registry and registered CLI launchers (Oʻzbekcha)

🌐 **Languages:** 🇺🇸 [English](../../../../frameworks/ACP.md) · 🇪🇹 [am](../../../am/docs/frameworks/ACP.md) · 🇸🇦 [ar](../../../ar/docs/frameworks/ACP.md) · 🇦🇿 [az](../../../az/docs/frameworks/ACP.md) · 🇧🇬 [bg](../../../bg/docs/frameworks/ACP.md) · 🇧🇩 [bn](../../../bn/docs/frameworks/ACP.md) · 🇧🇦 [bs](../../../bs/docs/frameworks/ACP.md) · 🇨🇿 [cs](../../../cs/docs/frameworks/ACP.md) · 🇩🇰 [da](../../../da/docs/frameworks/ACP.md) · 🇩🇪 [de](../../../de/docs/frameworks/ACP.md) · 🇬🇷 [el](../../../el/docs/frameworks/ACP.md) · 🇪🇸 [es](../../../es/docs/frameworks/ACP.md) · 🇪🇪 [et](../../../et/docs/frameworks/ACP.md) · 🇮🇷 [fa](../../../fa/docs/frameworks/ACP.md) · 🇫🇮 [fi](../../../fi/docs/frameworks/ACP.md) · 🇫🇷 [fr](../../../fr/docs/frameworks/ACP.md) · 🇮🇪 [ga](../../../ga/docs/frameworks/ACP.md) · 🇮🇳 [gu](../../../gu/docs/frameworks/ACP.md) · 🇳🇬 [ha](../../../ha/docs/frameworks/ACP.md) · 🇮🇱 [he](../../../he/docs/frameworks/ACP.md) · 🇮🇳 [hi](../../../hi/docs/frameworks/ACP.md) · 🇭🇷 [hr](../../../hr/docs/frameworks/ACP.md) · 🇭🇺 [hu](../../../hu/docs/frameworks/ACP.md) · 🇦🇲 [hy](../../../hy/docs/frameworks/ACP.md) · 🇮🇩 [id](../../../id/docs/frameworks/ACP.md) · 🇳🇬 [ig](../../../ig/docs/frameworks/ACP.md) · 🇮🇹 [it](../../../it/docs/frameworks/ACP.md) · 🇯🇵 [ja](../../../ja/docs/frameworks/ACP.md) · 🇬🇪 [ka](../../../ka/docs/frameworks/ACP.md) · 🇰🇭 [km](../../../km/docs/frameworks/ACP.md) · 🇮🇳 [kn](../../../kn/docs/frameworks/ACP.md) · 🇰🇷 [ko](../../../ko/docs/frameworks/ACP.md) · 🇱🇹 [lt](../../../lt/docs/frameworks/ACP.md) · 🇱🇻 [lv](../../../lv/docs/frameworks/ACP.md) · 🇮🇳 [ml](../../../ml/docs/frameworks/ACP.md) · 🇮🇳 [mr](../../../mr/docs/frameworks/ACP.md) · 🇲🇾 [ms](../../../ms/docs/frameworks/ACP.md) · 🇲🇹 [mt](../../../mt/docs/frameworks/ACP.md) · 🇲🇲 [my](../../../my/docs/frameworks/ACP.md) · 🇳🇵 [ne](../../../ne/docs/frameworks/ACP.md) · 🇳🇱 [nl](../../../nl/docs/frameworks/ACP.md) · 🇳🇴 [no](../../../no/docs/frameworks/ACP.md) · 🇮🇳 [or](../../../or/docs/frameworks/ACP.md) · 🇮🇳 [pa](../../../pa/docs/frameworks/ACP.md) · 🇵🇭 [phi](../../../phi/docs/frameworks/ACP.md) · 🇵🇱 [pl](../../../pl/docs/frameworks/ACP.md) · 🇵🇹 [pt](../../../pt/docs/frameworks/ACP.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/frameworks/ACP.md) · 🇷🇴 [ro](../../../ro/docs/frameworks/ACP.md) · 🇷🇺 [ru](../../../ru/docs/frameworks/ACP.md) · 🇱🇰 [si](../../../si/docs/frameworks/ACP.md) · 🇸🇰 [sk](../../../sk/docs/frameworks/ACP.md) · 🇸🇮 [sl](../../../sl/docs/frameworks/ACP.md) · 🇷🇸 [sr](../../../sr/docs/frameworks/ACP.md) · 🇸🇪 [sv](../../../sv/docs/frameworks/ACP.md) · 🇰🇪 [sw](../../../sw/docs/frameworks/ACP.md) · 🇮🇳 [ta](../../../ta/docs/frameworks/ACP.md) · 🇮🇳 [te](../../../te/docs/frameworks/ACP.md) · 🇹🇭 [th](../../../th/docs/frameworks/ACP.md) · 🇹🇷 [tr](../../../tr/docs/frameworks/ACP.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/frameworks/ACP.md) · 🇵🇰 [ur](../../../ur/docs/frameworks/ACP.md) · 🇻🇳 [vi](../../../vi/docs/frameworks/ACP.md) · 🇳🇬 [yo](../../../yo/docs/frameworks/ACP.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/frameworks/ACP.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/frameworks/ACP.md)

---

OmniRoute **CLI aniqlash**, **mahalliy Agent Client Protocol** va
**eskirgan stdio adapterlari**ni bir-biridan ajratadi. Oʻrnatilgan bajariladigan faylning topilishi uning
autentifikatsiyasi, model bilan mosligi yoki soʻrovni qayta ishlashga tayyorligini isbotlamaydi.

Boshqaruv paneli inventarizatsiya va maxsus agentlarni roʻyxatdan oʻtkazish uchun
`GET /api/acp/agents` va `POST /api/acp/agents` dan foydalanadi. Bular faqat mahalliy boshqaruv
marshrutlari boʻlib, jarayonlarni ishga tushirish yoki soʻrovlarni yuborish uchun moʻljallangan
ommaviy API emas. Ichki `AcpManager` avtomatik ravishda HTTP provayderining zaxira variantiga aylanmaydi.

## Ro'yxatdan o'tgan shartnomalar

`config/cli-tools-manifest.json` o'rnatilgan ishga tushirish ikkiliklari, argumentlar va backend rejimlari uchun haqiqat manbai hisoblanadi. Ro'yxatga olish kitobi o'z ta'riflarini ushbu manifestdan oladi. Aniqlash 60 soniya davomida keshlanadi.

- `acp`: Gemini shartnomasi `gemini --acp` ishga tushiradi. Alohida Antigravity CLI yozuvi (`agy`) `agy --version` tekshiradi va `agy acp` ni ishga tushiradi. Ikkalasi ham rasmiy TypeScript SDK orqali yangi qator bilan ajratilgan ACP JSON-RPC dan foydalanadi.
- `stdio-adapter`: boshqa ro'yxatdan o'tgan shartnomalar eski yangi qator-kirish, stdout-chiqish adapterini saqlab qoladi. Ikki soniyali chiqish bo'sh davri uning javobini tugatadi. Bu adapter qiladi** emas** ushbu CLIs uchun mahalliy ACP yordamini tasdiqlang.

[Gemini CLI](https://geminicli.com/docs/cli/cli-reference/) va [Antigravity CLI](https://antigravity.google/docs/ide/extensions/acp/) uchun rasmiy ishga tushirish hujjatlariga qarang. Mijoz ishga tushirish, sessiya yaratish, tezkor so'rovlar, bildirishnomalar va bekor qilish uchun [rasmiy ACP SDK](https://github.com/agentclientprotocol/typescript-sdk) foydalanadi.

Maxsus agent ta'riflari administrator tomonidan boshqariladigan ishga tushirish shartnomalari bo'lib qoladi. Server foydalanuvchisining mahalliy bajarish imtiyozlarini qayta ishlovchi ikkilik va argumentlarni ro'yxatdan o'tkazish; ro'yxatdan o'tish qum qutisi emas. Versiya problari faqat ro'yxatdan o'tgan bajariladigan faylni va tan olingan versiya bayrog'ini qabul qiladi.

## Ichki ishga tushirish API

```typescript
import { acpManager } from "@/lib/acp";

const session = acpManager.spawn("gemini", {
  cwd: process.cwd(),
  // Pass only the provider variables deliberately assigned to this agent.
  env: {
    GEMINI_API_KEY: process.env.GEMINI_API_KEY,
  },
});

try {
  const response = await acpManager.sendPrompt(session.id, "Explain this project", 120_000);
  // Consume response in the calling application.
} finally {
  acpManager.kill(session.id);
}
```

`spawn(agentId, options)` ro'yxatdan o'tgan ta'rifdan bajariladigan va argumentlarni hal qiladi va `cwd` va `env` ishga tushirish variantlari sifatida qabul qiladi. Ishonchli dastur kodi `httpMcpServers` bilan alohida uchinchi argumentni va mahalliy seans uchun asbobni yangilash uchun qayta qo'ng'iroqni o'tkazishi mumkin. Standart grant boʻsh. Agent `session/new` da har qanday server identifikatorlarini olishdan oldin HTTP MCP yordamini reklama qilishi kerak. Menejer ishga tushganda grantni oladi va sessiya yaratish uchun bir xil qiymatlardan foydalanadi. Antigravity ning ishga tushirilishi bunday grant uchun `--process-per-session` foydalanadi.

Bola CLI ishga tushirgichlari bilan bir xil operatsion tizim, terminal, mahalliy parametr va ruxsat etilgan sertifikatlar roʻyxatini meros qilib oladi. Server/provider sirlari ota-ona muhitidan ko'chirilmaydi. Tanlangan CLI uchun zarur boʻlgan hisob maʼlumotlari aniq uzatilishi yoki ushbu CLI ning mahalliy autentifikatsiyasi orqali taqdim etilishi kerak. Bola hali ham mahalliy foydalanuvchining fayl tizimi ruxsatlariga ega va o'z konfiguratsiyasini o'qishi mumkin.

## Mahalliy hayot aylanishi va chegaralar

1. Ro'yxatdan o'tgan ikkilik faylni yarating, ACP ishga tushiring va tanlangan ishchi katalogga asoslangan sessiya yarating. Initializatsiya o'n soniya chegarasiga ega.
2. Soʻrov yuboring va faqat shu sessiya uchun matnli bildirishnomalarni toʻplang. `sendPromptResult` olingan matnni va mahalliy tezkor RPC javobida xabar qilingan sababni qaytaradi. `sendPrompt` har ikkala backend uchun matnni qaytaradi.
3. Tugallanmagan ishga tushirishni o'z ichiga olgan bitta tezkor muddatdan foydalaning; standart 120 soniya. Xuddi shu jarayonda bir vaqtda yuborilgan so'rovlar rad etiladi.
4. Mahalliy vaqt tugashi bilan `session/cancel` urinib ko'ring va jarayonni to'xtating. Cheklangan 100 ms oynasi bildirishnomani tugatishdan oldin o'chirishga imkon beradi.
5. Tashish holatini yoping va ishga tushirish muvaffaqiyatsiz bo'lganda, ulanish yopilganda, jarayon tugasa yoki qo'ng'iroq qiluvchi uni o'ldirganda sessiyani olib tashlang.

Asbobga ruxsat soʻrovlari rad etildi. Hech qanday fayl tizimi yoki terminal mijoz imkoniyatlari e'lon qilinmaydi. Ushbu cheklovlar bolaning ikkilik faylini sinovdan o'tkazmaydi yoki CLI ning avtorizatsiya sozlamalarini almashtirmaydi.

Ham mahalliy matn, ham eski stdout/stderr eng ko‘pi bilan 1 MiB belgilarni saqlaydi va eng yangi chiqishni qisqartirish xabari bilan saqlaydi. Individual mahalliy simli ramka SDK tahlilidan oldin 2 MiB bayt bilan cheklangan. Buferlar har bir so'rov uchun tiklanadi.

`kill(sessionId)` SIGTERM yuboradi, keyin besh soniyadan keyin SIGKILL agar jarayon chiqmagan bo'lsa. Eski soʻrovlar taym-autlari tinglovchilar va taymerlarni boʻshatadi, lekin seansni boshqa soʻrov uchun ochiq qoldiradi; qo'ng'iroq qiluvchilar tugagach `kill()` yoki `killAll()` uchun javobgar bo'lib qoladilar.

## Hodisalar va tekshirish

Menejer `stdout`, `stderr` va `exit` chiqaradi, har biri `sessionId` bilan. `sessionError` tozalangan transport xatosi haqida xabar beradi. Muvofiqlik `error` hodisasi faqat abonentga ega bo'lganda chiqariladi, shuning uchun etishmayotgan ikkilik ishlov berilmagan EventEmitter xatosini keltirib chiqara olmaydi.

Ixtiyoriy yangilanish vositasi qayta qo'ng'iroq qilish boshlang'ich seansning joriy navbati uchun `tool_call` va `tool_call_update` bildirishnomalarini kuzatadi. Har bir yangilanish ID asbob chaqiruvini o'z ichiga oladi va natija yoki xato ma'lumotlarini o'z ichiga olishi mumkin. Ishchi asbob chaqiruvini bajaradi va uning natijasini bevosita oladi. Barcha kuzatilgan foydali yuklarni ishonchsiz ma'lumotlar sifatida ko'rib chiqing.

- `getSession(sessionId)` boshqariladigan sessiya yoki `undefined` ni qaytaradi.
- `getActiveSessions()` to'xtatilgan yoki to'xtatilgan seanslarni o'z ichiga olmaydi.
- `sendInput(sessionId, input)` faqat jonli eski adapter uchun mavjud; mahalliy ACP o'zining JSON-RPC oqimini himoya qilish uchun xom kiritishni rad etadi.
- `killAll()` ushbu misol tomonidan boshqariladigan har bir sessiyani tugatadi.

## Validatsiya chegaralari

Deterministik sinov moslamalari mahalliy kelishuv jarayoni, matnli chiqish, rad etilgan
ruxsatlar, bekor qilish, bir vaqtdagi soʻrovlar, muvaffaqiyatsiz initsializatsiya, jarayonning
yakunlanishi, chiqish cheklovlari va sirlarning izolyatsiyasini qamrab oladi. Mavjud eski bufer/tinglovchi
regressiyalari ham qamrab olingan. Bu testlar amaldagi Gemini tizimiga kirish yoki provayder orqali
muvaffaqiyatli inferensiyani namoyish etmaydi; bular maqsadli muhitda alohida avtorizatsiya qilingan smoke
testini talab qiladi.

## Tegishli hujjatlar

- [Agent protokollari](./AGENT_PROTOCOLS_GUIDE.md)
- [CLI ishga tushirish shartnomalari](../guides/CLI-LAUNCH-CONTRACTS.md)
- [CLI vositalari](../reference/CLI-TOOLS.md)
- [A2A serveri](./A2A-SERVER.md)
- [Bulut agentlari](./CLOUD_AGENT.md)
