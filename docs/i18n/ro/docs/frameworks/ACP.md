# ACP registry and registered CLI launchers (Română)

🌐 **Languages:** 🇺🇸 [English](../../../../frameworks/ACP.md) · 🇪🇹 [am](../../../am/docs/frameworks/ACP.md) · 🇸🇦 [ar](../../../ar/docs/frameworks/ACP.md) · 🇦🇿 [az](../../../az/docs/frameworks/ACP.md) · 🇧🇬 [bg](../../../bg/docs/frameworks/ACP.md) · 🇧🇩 [bn](../../../bn/docs/frameworks/ACP.md) · 🇧🇦 [bs](../../../bs/docs/frameworks/ACP.md) · 🇨🇿 [cs](../../../cs/docs/frameworks/ACP.md) · 🇩🇰 [da](../../../da/docs/frameworks/ACP.md) · 🇩🇪 [de](../../../de/docs/frameworks/ACP.md) · 🇬🇷 [el](../../../el/docs/frameworks/ACP.md) · 🇪🇸 [es](../../../es/docs/frameworks/ACP.md) · 🇪🇪 [et](../../../et/docs/frameworks/ACP.md) · 🇮🇷 [fa](../../../fa/docs/frameworks/ACP.md) · 🇫🇮 [fi](../../../fi/docs/frameworks/ACP.md) · 🇫🇷 [fr](../../../fr/docs/frameworks/ACP.md) · 🇮🇪 [ga](../../../ga/docs/frameworks/ACP.md) · 🇮🇳 [gu](../../../gu/docs/frameworks/ACP.md) · 🇳🇬 [ha](../../../ha/docs/frameworks/ACP.md) · 🇮🇱 [he](../../../he/docs/frameworks/ACP.md) · 🇮🇳 [hi](../../../hi/docs/frameworks/ACP.md) · 🇭🇷 [hr](../../../hr/docs/frameworks/ACP.md) · 🇭🇺 [hu](../../../hu/docs/frameworks/ACP.md) · 🇦🇲 [hy](../../../hy/docs/frameworks/ACP.md) · 🇮🇩 [id](../../../id/docs/frameworks/ACP.md) · 🇳🇬 [ig](../../../ig/docs/frameworks/ACP.md) · 🇮🇹 [it](../../../it/docs/frameworks/ACP.md) · 🇯🇵 [ja](../../../ja/docs/frameworks/ACP.md) · 🇬🇪 [ka](../../../ka/docs/frameworks/ACP.md) · 🇰🇭 [km](../../../km/docs/frameworks/ACP.md) · 🇮🇳 [kn](../../../kn/docs/frameworks/ACP.md) · 🇰🇷 [ko](../../../ko/docs/frameworks/ACP.md) · 🇱🇹 [lt](../../../lt/docs/frameworks/ACP.md) · 🇱🇻 [lv](../../../lv/docs/frameworks/ACP.md) · 🇮🇳 [ml](../../../ml/docs/frameworks/ACP.md) · 🇮🇳 [mr](../../../mr/docs/frameworks/ACP.md) · 🇲🇾 [ms](../../../ms/docs/frameworks/ACP.md) · 🇲🇹 [mt](../../../mt/docs/frameworks/ACP.md) · 🇲🇲 [my](../../../my/docs/frameworks/ACP.md) · 🇳🇵 [ne](../../../ne/docs/frameworks/ACP.md) · 🇳🇱 [nl](../../../nl/docs/frameworks/ACP.md) · 🇳🇴 [no](../../../no/docs/frameworks/ACP.md) · 🇮🇳 [or](../../../or/docs/frameworks/ACP.md) · 🇮🇳 [pa](../../../pa/docs/frameworks/ACP.md) · 🇵🇭 [phi](../../../phi/docs/frameworks/ACP.md) · 🇵🇱 [pl](../../../pl/docs/frameworks/ACP.md) · 🇵🇹 [pt](../../../pt/docs/frameworks/ACP.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/frameworks/ACP.md) · 🇷🇺 [ru](../../../ru/docs/frameworks/ACP.md) · 🇱🇰 [si](../../../si/docs/frameworks/ACP.md) · 🇸🇰 [sk](../../../sk/docs/frameworks/ACP.md) · 🇸🇮 [sl](../../../sl/docs/frameworks/ACP.md) · 🇷🇸 [sr](../../../sr/docs/frameworks/ACP.md) · 🇸🇪 [sv](../../../sv/docs/frameworks/ACP.md) · 🇰🇪 [sw](../../../sw/docs/frameworks/ACP.md) · 🇮🇳 [ta](../../../ta/docs/frameworks/ACP.md) · 🇮🇳 [te](../../../te/docs/frameworks/ACP.md) · 🇹🇭 [th](../../../th/docs/frameworks/ACP.md) · 🇹🇷 [tr](../../../tr/docs/frameworks/ACP.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/frameworks/ACP.md) · 🇵🇰 [ur](../../../ur/docs/frameworks/ACP.md) · 🇺🇿 [uz](../../../uz/docs/frameworks/ACP.md) · 🇻🇳 [vi](../../../vi/docs/frameworks/ACP.md) · 🇳🇬 [yo](../../../yo/docs/frameworks/ACP.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/frameworks/ACP.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/frameworks/ACP.md)

---

OmniRoute separă **descoperirea CLI**, **protocolul nativ Agent Client Protocol** și
**adaptoarele stdio moștenite**. Găsirea unui binar instalat nu dovedește
autentificarea, compatibilitatea modelelor sau disponibilitatea acestuia de a procesa un prompt.

Tabloul de bord utilizează `GET /api/acp/agents` și `POST /api/acp/agents` pentru inventariere
și înregistrarea agenților personalizați. Acestea sunt rute de administrare exclusiv locale, nu un
API public pentru pornirea proceselor sau trimiterea prompturilor. Componenta internă
`AcpManager` nu devine automat o alternativă de rezervă pentru furnizorul HTTP.

## Contracte inregistrate

`config/cli-tools-manifest.json` este sursa adevărului pentru binarele de lansare încorporate, argumente și moduri de backend. Registrul își derivă definițiile din acel manifest. Detectarea este stocată în cache timp de 60 de secunde.

- `acp`: contractul Gemini lansează `gemini --acp`. Intrarea separată Antigravity CLI (`agy`) probează `agy --version` și lansează `agy acp`. Ambele folosesc ACP JSON-RPC delimitat de linie nouă prin intermediul TypeScript SDK oficial.
- `stdio-adapter`: alte contracte înregistrate păstrează vechiul adaptor de intrare newline, stdout-output. O perioadă inactivă de ieșire de două secunde își încheie răspunsul. Acest adaptor face** nu** certificați suportul nativ ACP pentru acele CLIs.

Consultați documentația oficială de lansare pentru [Gemini CLI](https://geminicli.com/docs/cli/cli-reference/) și [Antigravity CLI](https://antigravity.google/docs/ide/extensions/acp/). Clientul folosește [ACP SDK oficial](https://github.com/agentclientprotocol/typescript-sdk) pentru inițializare, crearea sesiunii, solicitări prompte, notificări și anulare.

Definițiile personalizate ale agenților rămân contracte de lansare controlate de administrator. Înregistrarea unui binar și a argumentelor acordă care procesează privilegiile de execuție locale ale utilizatorului de server; înregistrarea nu este un sandbox. Sondele de versiune acceptă numai executabilul înregistrat și un steag de versiune recunoscut.

## Lansare internă API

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

`spawn(agentId, options)` rezolvă executabilul și argumentele din definiția înregistrată și acceptă `cwd` și `env` ca opțiuni de lansare. Codul aplicației de încredere poate transmite un al treilea argument separat cu `httpMcpServers` și un apel invers de actualizare a instrumentului pentru o sesiune nativă. Alocația implicită este goală. Agentul trebuie să facă publicitate suportului HTTP MCP înainte de a primi orice descriptor de server în `session/new`. Managerul captează grantul la lansare și folosește aceleași valori pentru crearea sesiunii. Lansarea lui Antigravity folosește `--process-per-session` pentru o astfel de grant.

Copilul moștenește același sistem de operare, terminal, local și listă permisă de certificate ca și lansatoarele CLI. Secretele Server/provider nu sunt copiate din mediul părinte. Acreditările necesare CLI ales trebuie să fie transmise în mod explicit sau furnizate prin propria autentificare locală a CLI ului respectiv. Copilul are încă permisiunile pentru sistemul de fișiere ale utilizatorului local și poate citi propria sa configurație.

## Ciclul de viață nativ și limitele

1. Generați binarul înregistrat, inițializați ACP și creați o sesiune înrădăcinată în directorul de lucru selectat. Inițializarea are o limită de zece secunde.
2. Trimiteți o solicitare și colectați notificări text numai pentru acea sesiune. `sendPromptResult` returnează textul capturat și motivul raportat în răspunsul nativ prompt RPC. `sendPrompt` returnează text pentru fiecare backend.
3. Utilizați un termen limită prompt, inclusiv orice inițializare neterminată; valoarea implicită este de 120 de secunde. Solicitările concurente în același proces sunt respinse.
4. La expirarea timpului nativ, încercați `session/cancel` și încheiați procesul. O fereastră delimitată de 100 ms permite ștergerea notificării înainte de terminare.
5. Închideți starea de transport și eliminați sesiunea atunci când inițializarea eșuează, conexiunea se închide, procesul iese sau apelantul îl oprește.

Solicitările de permisiuni pentru instrumente sunt refuzate. Nu sunt anunțate capabilități de sistem de fișiere sau client terminal. Aceste restricții nu sandbox-ul în sine și nici nu înlocuiesc setările de autorizare proprii ale unui CLI.

Atât textul nativ, cât și stdout/stderr moștenit păstrează cel mult 1 MiB de caractere, păstrând cea mai nouă ieșire cu o notificare de trunchiere. Un cadru fir nativ individual este limitat la 2 MiB de octeți înainte de analiza SDK. Tamponele se resetează după solicitare.

`kill(sessionId)` trimite SIGTERM, apoi SIGKILL după cinci secunde dacă procesul nu a ieșit. Timpurile vechi ale promptului eliberează ascultătorii și temporizatoarele, dar lasă sesiunea disponibilă pentru un alt prompt; apelanții rămân responsabili pentru `kill()` sau `killAll()` când au terminat.

## Evenimente și inspecție

Managerul emite `stdout`, `stderr` și `exit`, fiecare cu `sessionId`. `sessionError` raportează o eroare de transport igienizat. Evenimentul `error` de compatibilitate este emis numai atunci când are un abonat, astfel încât un binar lipsă nu poate provoca o eroare EventEmitter netratată.

Reapelarea opțională de actualizare a instrumentului observă notificările `tool_call` și `tool_call_update` pentru turnul curent al sesiunii de origine. Fiecare actualizare poartă apelul instrumentului ID și poate include date despre rezultate sau erori. Lucrătorul efectuează apelul instrumentului și primește direct rezultatul acestuia. Tratați toate sarcinile utile observate ca date nede încredere.

- `getSession(sessionId)` returnează o sesiune gestionată sau `undefined`.
- `getActiveSessions()` exclude sesiunile oprite sau oprite.
- `sendInput(sessionId, input)` este disponibil numai pentru un adaptor live vechi; ACP nativ respinge intrarea brută pentru a-și proteja fluxul JSON-RPC.
- `killAll()` încheie fiecare sesiune gestionată de acea instanță.

## Limitele validării

Fixture-urile deterministe acoperă negocierea nativă, ieșirea text, permisiunile
refuzate, anularea, prompturile simultane, inițializarea eșuată, încheierea procesului,
limitele ieșirii și izolarea secretelor. Regresiile existente privind bufferele/ascultătorii
moșteniți rămân acoperite. Aceste teste nu demonstrează o autentificare Gemini reală
sau o inferență reușită a furnizorului; acestea necesită un test de verificare autorizat separat
în mediul țintă.

## Documentație asociată

- [Protocoale pentru agenți](./AGENT_PROTOCOLS_GUIDE.md)
- [Contracte de lansare CLI](../guides/CLI-LAUNCH-CONTRACTS.md)
- [Instrumente CLI](../reference/CLI-TOOLS.md)
- [Server A2A](./A2A-SERVER.md)
- [Agenți cloud](./CLOUD_AGENT.md)
