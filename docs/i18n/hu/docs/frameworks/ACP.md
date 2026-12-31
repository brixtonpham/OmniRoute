# ACP registry and registered CLI launchers (Magyar)

🌐 **Languages:** 🇺🇸 [English](../../../../frameworks/ACP.md) · 🇪🇹 [am](../../../am/docs/frameworks/ACP.md) · 🇸🇦 [ar](../../../ar/docs/frameworks/ACP.md) · 🇦🇿 [az](../../../az/docs/frameworks/ACP.md) · 🇧🇬 [bg](../../../bg/docs/frameworks/ACP.md) · 🇧🇩 [bn](../../../bn/docs/frameworks/ACP.md) · 🇧🇦 [bs](../../../bs/docs/frameworks/ACP.md) · 🇨🇿 [cs](../../../cs/docs/frameworks/ACP.md) · 🇩🇰 [da](../../../da/docs/frameworks/ACP.md) · 🇩🇪 [de](../../../de/docs/frameworks/ACP.md) · 🇬🇷 [el](../../../el/docs/frameworks/ACP.md) · 🇪🇸 [es](../../../es/docs/frameworks/ACP.md) · 🇪🇪 [et](../../../et/docs/frameworks/ACP.md) · 🇮🇷 [fa](../../../fa/docs/frameworks/ACP.md) · 🇫🇮 [fi](../../../fi/docs/frameworks/ACP.md) · 🇫🇷 [fr](../../../fr/docs/frameworks/ACP.md) · 🇮🇪 [ga](../../../ga/docs/frameworks/ACP.md) · 🇮🇳 [gu](../../../gu/docs/frameworks/ACP.md) · 🇳🇬 [ha](../../../ha/docs/frameworks/ACP.md) · 🇮🇱 [he](../../../he/docs/frameworks/ACP.md) · 🇮🇳 [hi](../../../hi/docs/frameworks/ACP.md) · 🇭🇷 [hr](../../../hr/docs/frameworks/ACP.md) · 🇦🇲 [hy](../../../hy/docs/frameworks/ACP.md) · 🇮🇩 [id](../../../id/docs/frameworks/ACP.md) · 🇳🇬 [ig](../../../ig/docs/frameworks/ACP.md) · 🇮🇹 [it](../../../it/docs/frameworks/ACP.md) · 🇯🇵 [ja](../../../ja/docs/frameworks/ACP.md) · 🇬🇪 [ka](../../../ka/docs/frameworks/ACP.md) · 🇰🇭 [km](../../../km/docs/frameworks/ACP.md) · 🇮🇳 [kn](../../../kn/docs/frameworks/ACP.md) · 🇰🇷 [ko](../../../ko/docs/frameworks/ACP.md) · 🇱🇹 [lt](../../../lt/docs/frameworks/ACP.md) · 🇱🇻 [lv](../../../lv/docs/frameworks/ACP.md) · 🇮🇳 [ml](../../../ml/docs/frameworks/ACP.md) · 🇮🇳 [mr](../../../mr/docs/frameworks/ACP.md) · 🇲🇾 [ms](../../../ms/docs/frameworks/ACP.md) · 🇲🇹 [mt](../../../mt/docs/frameworks/ACP.md) · 🇲🇲 [my](../../../my/docs/frameworks/ACP.md) · 🇳🇵 [ne](../../../ne/docs/frameworks/ACP.md) · 🇳🇱 [nl](../../../nl/docs/frameworks/ACP.md) · 🇳🇴 [no](../../../no/docs/frameworks/ACP.md) · 🇮🇳 [or](../../../or/docs/frameworks/ACP.md) · 🇮🇳 [pa](../../../pa/docs/frameworks/ACP.md) · 🇵🇭 [phi](../../../phi/docs/frameworks/ACP.md) · 🇵🇱 [pl](../../../pl/docs/frameworks/ACP.md) · 🇵🇹 [pt](../../../pt/docs/frameworks/ACP.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/frameworks/ACP.md) · 🇷🇴 [ro](../../../ro/docs/frameworks/ACP.md) · 🇷🇺 [ru](../../../ru/docs/frameworks/ACP.md) · 🇱🇰 [si](../../../si/docs/frameworks/ACP.md) · 🇸🇰 [sk](../../../sk/docs/frameworks/ACP.md) · 🇸🇮 [sl](../../../sl/docs/frameworks/ACP.md) · 🇷🇸 [sr](../../../sr/docs/frameworks/ACP.md) · 🇸🇪 [sv](../../../sv/docs/frameworks/ACP.md) · 🇰🇪 [sw](../../../sw/docs/frameworks/ACP.md) · 🇮🇳 [ta](../../../ta/docs/frameworks/ACP.md) · 🇮🇳 [te](../../../te/docs/frameworks/ACP.md) · 🇹🇭 [th](../../../th/docs/frameworks/ACP.md) · 🇹🇷 [tr](../../../tr/docs/frameworks/ACP.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/frameworks/ACP.md) · 🇵🇰 [ur](../../../ur/docs/frameworks/ACP.md) · 🇺🇿 [uz](../../../uz/docs/frameworks/ACP.md) · 🇻🇳 [vi](../../../vi/docs/frameworks/ACP.md) · 🇳🇬 [yo](../../../yo/docs/frameworks/ACP.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/frameworks/ACP.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/frameworks/ACP.md)

---

Az OmniRoute elkülöníti a **CLI-felderítést**, a **natív Agent Client Protocolt** és a
**régi stdio-adaptereket**. Egy telepített bináris megtalálása nem igazolja annak
hitelesítését, modellkompatibilitását vagy arra való készenlétét, hogy feldolgozzon egy promptot.

Az irányítópult a `GET /api/acp/agents` és a `POST /api/acp/agents` végpontokat használja a leltárhoz
és az egyéni ügynökök regisztrálásához. Ezek kizárólag helyi felügyeleti útvonalak, nem pedig
folyamatok indítására vagy promptok beküldésére szolgáló nyilvános API-k. A belső
`AcpManager` nem válik automatikusan tartalék HTTP-szolgáltatóvá.

## Regisztrált szerződések

`config/cli-tools-manifest.json` az igazság forrása a beépített indítási binárisok, argumentumok és háttérmódok esetében. A nyilvántartó a definícióit ebből a jegyzékből származtatja. Az észlelés 60 másodpercig gyorsítótárban van.

- `acp`: a Gemini szerződés elindítja `gemini --acp`. A különálló Antigravity CLI bejegyzés (`agy`) megvizsgálja `agy --version` és elindítja `agy acp`. Mindkettő újsorokkal tagolt ACP JSON-RPC-t használ a hivatalos TypeScript SDK-n keresztül.
- `stdio-adapter`: a többi regisztrált szerződés megtartja a régi újsor-bemeneti, stdout-kimeneti adaptert. A két másodperces kimeneti üresjárati periódus befejezi a válaszadást. Ez az adapter megteszi** nem** natív ACP támogatás tanúsítása ezekhez CLIs.

Tekintse meg a [Gemini CLI](https://geminicli.com/docs/cli/cli-reference/) és [Antigravity CLI](https://antigravity.google/docs/ide/extensions/acp/) hivatalos bevezetési dokumentációját. Az ügyfél a [hivatalos ACP SDK](https://github.com/agentclientprotocol/typescript-sdk) használja az inicializáláshoz, a munkamenet-létrehozáshoz, az azonnali kérésekhez, az értesítésekhez és a törléshez.

Az egyéni ügynök definíciói továbbra is a rendszergazda által felügyelt indítási szerződések maradnak. Bináris és argumentumok regisztrálása, amelyek feldolgozzák a szerver felhasználó helyi végrehajtási jogosultságait; a regisztráció nem homokozó. A verziópróbák csak a regisztrált végrehajtható fájlt és a felismert verziójelzőt fogadják el.

## Belső indító API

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

`spawn(agentId, options)` feloldja a végrehajtható fájlt és az argumentumokat a regisztrált definícióból, és elfogadja `cwd` és `env` indítási opcióit. A megbízható alkalmazáskód átadhat egy külön harmadik argumentumot `httpMcpServers` vel és egy eszközfrissítési visszahívást a natív munkamenethez. Az alapértelmezett támogatás üres. Az ügynöknek hirdetnie kell HTTP MCP támogatást, mielőtt bármilyen szerverleírót kapna `session/new` ben. A menedzser rögzíti a támogatást indításkor, és ugyanazokat az értékeket használja a munkamenet létrehozásához. Antigravity elindítása `--process-per-session` használja egy ilyen támogatáshoz.

A gyermek ugyanazt az operációs rendszert, terminált, területi beállítást és tanúsítványlistát örökli, mint a CLI indítók. Server/provider titkait a rendszer nem másolja a szülő környezetből. A kiválasztott CLI hez szükséges hitelesítő adatokat kifejezetten át kell adni, vagy a CLI saját helyi hitelesítésén keresztül kell megadni. A gyermek továbbra is rendelkezik a helyi felhasználó fájlrendszer-engedélyeivel, és beolvashatja a saját konfigurációját.

## Natív életciklus és korlátok

1. Hozza létre a regisztrált bináris fájlt, inicializálja ACP, és hozzon létre egy szekciót, amely a kiválasztott munkakönyvtárban gyökerezik. Az inicializálásnak tíz másodperces korlátja van.
2. Küldjön be felszólítást, és csak az adott munkamenethez gyűjtsön szöveges értesítéseket. `sendPromptResult` a rögzített szöveget és a natív prompt RPC válaszban közölt okot adja vissza. `sendPrompt` szöveget ad vissza bármelyik háttérprogramhoz.
3. Használjon egy azonnali határidőt, beleértve a befejezetlen inicializálást is; az alapértelmezett 120 másodperc. Ugyanabban a folyamatban az egyidejű promptokat a rendszer elutasítja.
4. A natív időtúllépéskor próbálkozzon `session/cancel`, és fejezze be a folyamatot. A korlátos 100 ms-os ablak lehetővé teszi az értesítés kiürítését a befejezés előtt.
5. Zárja be a szállítási állapotot, és távolítsa el a munkamenetet, ha az inicializálás sikertelen, a kapcsolat bezárul, a folyamat kilép, vagy a hívó fél megszakítja azt.

Az eszközengedély-kérelmek elutasítva. Nem hirdetnek fájlrendszer- vagy terminálkliens-képességeket. Ezek a korlátozások nem helyezik homokozóba magát a gyermek bináris fájlt, és nem helyettesítik a CLI saját engedélyezési beállításait.

Mind a natív szöveg, mind a régi stdout/stderr legfeljebb 1 MiB karaktert tart meg, a legújabb kimenetet pedig csonkítási megjegyzéssel. Egy egyedi natív vezetékkeret 2 MiB bájtra korlátozódik SDK elemzés előtt. A pufferek visszaállítása promptonként.

`kill(sessionId)` elküldi SIGTERM, majd öt másodperc múlva SIGKILL ha a folyamat nem fejeződött be. A korábbi prompt időtúllépések felszabadítják a figyelőket és az időzítőket, de a munkamenetet elérhetővé teszik egy másik prompt számára; A hívók továbbra is felelősek `kill()` ért vagy `killAll()`, ha befejezték.

## Események és ellenőrzés

A menedzser `stdout`, `stderr` és `exit` bocsát ki , mindegyik `sessionId` vel . A `sessionError` fertőtlenített szállítási hibát jelez. A kompatibilitási `error` esemény csak akkor kerül kiadásra, ha van előfizetője, így a hiányzó bináris nem okozhat kezeletlen EventEmitter hibát.

Az opcionális eszközfrissítési visszahívás figyeli `tool_call` és `tool_call_update` értesítéseket a kiinduló munkamenet aktuális fordulójára vonatkozóan. Minden frissítés tartalmazza a ID eszközhívást, és tartalmazhat eredmény- vagy hibaadatokat. A dolgozó végrehajtja a szerszámhívást, és közvetlenül megkapja annak eredményét. Az összes megfigyelt hasznos terhet nem megbízható adatként kezelje.

- `getSession(sessionId)` felügyelt munkamenetet vagy `undefined` ad vissza.
- `getActiveSessions()` nem tartalmazza a leállított vagy leállított munkameneteket.
- `sendInput(sessionId, input)` csak élő örökölt adapterhez érhető el; A natív ACP elutasítja a nyers bevitelt a JSON-RPC adatfolyam védelme érdekében.
- `killAll()` leállít minden, az adott példány által kezelt munkamenetet.

## Ellenőrzési határok

A determinisztikus tesztkörnyezetek lefedik a natív kézfogást, a szövegkimenetet, a megtagadott
engedélyeket, a megszakítást, a párhuzamos promptokat, a sikertelen inicializálást, a folyamat
kilépését, a kimeneti korlátokat és a titkos adatok elkülönítését. A meglévő régi puffer-/figyelő-
regressziók lefedettsége is megmarad. Ezek a tesztek nem igazolnak élő Gemini-bejelentkezést
vagy sikeres szolgáltatói következtetést; ezekhez külön engedélyezett füstteszt szükséges
a célkörnyezetben.

## Kapcsolódó dokumentáció

- [Ügynökprotokollok](./AGENT_PROTOCOLS_GUIDE.md)
- [CLI-indítási szerződések](../guides/CLI-LAUNCH-CONTRACTS.md)
- [CLI-eszközök](../reference/CLI-TOOLS.md)
- [A2A-kiszolgáló](./A2A-SERVER.md)
- [Felhőalapú ügynökök](./CLOUD_AGENT.md)
