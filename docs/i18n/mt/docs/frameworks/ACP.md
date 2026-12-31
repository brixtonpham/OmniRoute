# ACP registry and registered CLI launchers (Malti)

🌐 **Languages:** 🇺🇸 [English](../../../../frameworks/ACP.md) · 🇪🇹 [am](../../../am/docs/frameworks/ACP.md) · 🇸🇦 [ar](../../../ar/docs/frameworks/ACP.md) · 🇦🇿 [az](../../../az/docs/frameworks/ACP.md) · 🇧🇬 [bg](../../../bg/docs/frameworks/ACP.md) · 🇧🇩 [bn](../../../bn/docs/frameworks/ACP.md) · 🇧🇦 [bs](../../../bs/docs/frameworks/ACP.md) · 🇨🇿 [cs](../../../cs/docs/frameworks/ACP.md) · 🇩🇰 [da](../../../da/docs/frameworks/ACP.md) · 🇩🇪 [de](../../../de/docs/frameworks/ACP.md) · 🇬🇷 [el](../../../el/docs/frameworks/ACP.md) · 🇪🇸 [es](../../../es/docs/frameworks/ACP.md) · 🇪🇪 [et](../../../et/docs/frameworks/ACP.md) · 🇮🇷 [fa](../../../fa/docs/frameworks/ACP.md) · 🇫🇮 [fi](../../../fi/docs/frameworks/ACP.md) · 🇫🇷 [fr](../../../fr/docs/frameworks/ACP.md) · 🇮🇪 [ga](../../../ga/docs/frameworks/ACP.md) · 🇮🇳 [gu](../../../gu/docs/frameworks/ACP.md) · 🇳🇬 [ha](../../../ha/docs/frameworks/ACP.md) · 🇮🇱 [he](../../../he/docs/frameworks/ACP.md) · 🇮🇳 [hi](../../../hi/docs/frameworks/ACP.md) · 🇭🇷 [hr](../../../hr/docs/frameworks/ACP.md) · 🇭🇺 [hu](../../../hu/docs/frameworks/ACP.md) · 🇦🇲 [hy](../../../hy/docs/frameworks/ACP.md) · 🇮🇩 [id](../../../id/docs/frameworks/ACP.md) · 🇳🇬 [ig](../../../ig/docs/frameworks/ACP.md) · 🇮🇹 [it](../../../it/docs/frameworks/ACP.md) · 🇯🇵 [ja](../../../ja/docs/frameworks/ACP.md) · 🇬🇪 [ka](../../../ka/docs/frameworks/ACP.md) · 🇰🇭 [km](../../../km/docs/frameworks/ACP.md) · 🇮🇳 [kn](../../../kn/docs/frameworks/ACP.md) · 🇰🇷 [ko](../../../ko/docs/frameworks/ACP.md) · 🇱🇹 [lt](../../../lt/docs/frameworks/ACP.md) · 🇱🇻 [lv](../../../lv/docs/frameworks/ACP.md) · 🇮🇳 [ml](../../../ml/docs/frameworks/ACP.md) · 🇮🇳 [mr](../../../mr/docs/frameworks/ACP.md) · 🇲🇾 [ms](../../../ms/docs/frameworks/ACP.md) · 🇲🇲 [my](../../../my/docs/frameworks/ACP.md) · 🇳🇵 [ne](../../../ne/docs/frameworks/ACP.md) · 🇳🇱 [nl](../../../nl/docs/frameworks/ACP.md) · 🇳🇴 [no](../../../no/docs/frameworks/ACP.md) · 🇮🇳 [or](../../../or/docs/frameworks/ACP.md) · 🇮🇳 [pa](../../../pa/docs/frameworks/ACP.md) · 🇵🇭 [phi](../../../phi/docs/frameworks/ACP.md) · 🇵🇱 [pl](../../../pl/docs/frameworks/ACP.md) · 🇵🇹 [pt](../../../pt/docs/frameworks/ACP.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/frameworks/ACP.md) · 🇷🇴 [ro](../../../ro/docs/frameworks/ACP.md) · 🇷🇺 [ru](../../../ru/docs/frameworks/ACP.md) · 🇱🇰 [si](../../../si/docs/frameworks/ACP.md) · 🇸🇰 [sk](../../../sk/docs/frameworks/ACP.md) · 🇸🇮 [sl](../../../sl/docs/frameworks/ACP.md) · 🇷🇸 [sr](../../../sr/docs/frameworks/ACP.md) · 🇸🇪 [sv](../../../sv/docs/frameworks/ACP.md) · 🇰🇪 [sw](../../../sw/docs/frameworks/ACP.md) · 🇮🇳 [ta](../../../ta/docs/frameworks/ACP.md) · 🇮🇳 [te](../../../te/docs/frameworks/ACP.md) · 🇹🇭 [th](../../../th/docs/frameworks/ACP.md) · 🇹🇷 [tr](../../../tr/docs/frameworks/ACP.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/frameworks/ACP.md) · 🇵🇰 [ur](../../../ur/docs/frameworks/ACP.md) · 🇺🇿 [uz](../../../uz/docs/frameworks/ACP.md) · 🇻🇳 [vi](../../../vi/docs/frameworks/ACP.md) · 🇳🇬 [yo](../../../yo/docs/frameworks/ACP.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/frameworks/ACP.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/frameworks/ACP.md)

---

OmniRoute jissepara **l-iskoperta tas-CLI**, il-**protokoll nattiv Agent Client Protocol**, u
l-**adapters stdio tradizzjonali**. Is-sejba ta' binarju installat ma tipprovax
l-awtentikazzjoni tiegħu, il-kompatibbiltà tal-mudell, jew kemm hu lest biex jipproċessa prompt.

Id-dashboard juża `GET /api/acp/agents` u `POST /api/acp/agents` għall-inventarju
u r-reġistrazzjoni ta' aġenti personalizzati. Dawn huma rotot ta' ġestjoni lokali biss, mhux
API pubblika biex jitnedew proċessi jew jintbagħtu prompts. L-`AcpManager` intern
ma jsirx awtomatikament alternattiva ta' fornitur HTTP.

## Kuntratti reġistrati

`config/cli-tools-manifest.json` huwa s-sors tal-verità għal binarji tat-tnedija, argumenti u modi ta 'backend integrati. Ir-reġistru joħroġ id-definizzjonijiet tiegħu minn dak il-manifest. Is-sejbien huwa cache għal 60 sekonda.

- `acp`: il-kuntratt Gemini iniedi `gemini --acp`. L-entrata separata Antigravity CLI (`agy`) tinvestiga `agy --version` u tniedi `agy acp`. It-tnejn jużaw ACP JSON-RPC delimitat minn linja ġdida permezz tal- TypeScript SDK uffiċjali.
- `stdio-adapter`: kuntratti reġistrati oħra jżommu l-adapter newline-input, stdout-output legacy. Perjodu inattiv tal-output ta' żewġ sekondi jispiċċa r-rispons tiegħu. Dan l-adapter jagħmel** le** jiċċertifika appoġġ nattiv ACP għal dawk CLIs.

Ara d-dokumentazzjoni tat-tnedija uffiċjali għal [Gemini CLI](https://geminicli.com/docs/cli/cli-reference/) u [Antigravity CLI](https://antigravity.google/docs/ide/extensions/acp/). Il-klijent juża l- [ACP SDK uffiċjali](https://github.com/agentclientprotocol/typescript-sdk) għall-inizjalizzazzjoni, il-ħolqien ta 'sessjoni, talbiet fil-pront, notifiki, u kanċellazzjoni.

Id-definizzjonijiet tad-dwana tal-aġent jibqgħu kuntratti tat-tnedija kkontrollati mill-amministratur. Ir-reġistrazzjoni ta 'binarju u argumenti għotjiet li jipproċessaw il-privileġġi ta' eżekuzzjoni lokali tal-utent tas-server; ir-reġistrazzjoni mhix sandbox. Is-sondi tal-verżjoni jaċċettaw biss l-eżekutibbli reġistrat u l-marka tal-verżjoni rikonoxxuta.

## Tnedija interna API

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

`spawn(agentId, options)` issolvi l-eżekutibbli u l-argumenti mid-definizzjoni reġistrata u jaċċetta `cwd` u `env` bħala l-għażliet ta 'tnedija tiegħu. Kodiċi tal-applikazzjoni affidabbli jista 'jgħaddi t-tielet argument separat `httpMcpServers` u callback tal-aġġornament tal-għodda għal sessjoni nattiva. L-għotja awtomatika hija vojta. L-aġent għandu jirreklama l-appoġġ HTTP MCP qabel ma jirċievi xi deskritturi tas-server `session/new`. Il-maniġer jaqbad l-għotja fit-tnedija u juża l-istess valuri għall-ħolqien tas-sessjoni. It-tnedija ta ' Antigravity tuża `--process-per-session` għal għotja bħal din.

It-tifel jiret l-istess sistema operattiva, terminali, lokali, u lista ta' permessi taċ-ċertifikati bħall-lanċjaturi CLI. sigrieti Server/provider mhumiex ikkupjati mill-ambjent ġenitur. Il-kredenzjali meħtieġa mill- CLI magħżul għandhom jiġu mgħoddija b'mod espliċitu jew ipprovduti permezz tal-awtentikazzjoni lokali ta' dak CLI stess. It-tifel għad għandu l-permessi tas-sistema tal-fajls tal-utent lokali u jista' jaqra l-konfigurazzjoni tiegħu stess.

## Ċiklu tal-ħajja indiġeni u limiti

1. Spawn il-binarju reġistrat, inizjalizza ACP, u oħloq sessjoni msejsa fid-direttorju tax-xogħol magħżul. L-inizjalizzazzjoni għandha limitu ta' għaxar sekondi.
2. Ibgħat notifiki fil-pront u iġbor test għal dik is-sessjoni biss. `sendPromptResult` jirritorna t-test maqbud u r-raġuni rapportata fir-rispons RPC fil-pront nattiv. `sendPrompt` jirritorna test għal kwalunkwe backend.
3. Uża skadenza waħda fil-pront, inkluż kwalunkwe inizjalizzazzjoni mhux mitmuma; l-inadempjenza hija 120 sekonda. Promps konkorrenti fl-istess proċess huma miċħuda.
4. Fuq native timeout, ipprova `session/cancel` u ittemm il-proċess. Tieqa delimitata ta' 100 ms tħalli n-notifika titlaħlaħ qabel it-terminazzjoni.
5. Agħlaq l-istat tat-trasport u neħħi s-sessjoni meta l-inizjalizzazzjoni tfalli, il-konnessjoni tagħlaq, il-proċess joħroġ, jew min iċempel joqtolha.

It-talbiet għal permess għall-għodda huma miċħuda. L-ebda sistema ta 'fajls jew kapaċitajiet ta' klijent terminali huma reklamati. Dawn ir-restrizzjonijiet ma sandbox il-binarju tat-tfal innifsu jew jissostitwixxu s-settings ta 'awtorizzazzjoni ta' CLI stess.

Kemm it-test nattiv kif ukoll stdout/stderr -legat iżommu l-iktar 1 MiB ta’ karattri, u jżommu l-aktar output ġdid b’avviż ta’ truncation. Qafas tal-wajer indiġenu individwali huwa limitat għal 2 MiB ta 'bytes qabel SDK parsing. Buffers reset kull pront.

`kill(sessionId)` jibgħat SIGTERM, imbagħad SIGKILL wara ħames sekondi jekk il-proċess ma jkunx ħareġ. Il-timeouts fil-pront tal-wirt jirrilaxxaw lis-semmiegħa u t-tajmers iżda jħallu s-sessjoni disponibbli għal pront ieħor; min iċempel jibqa' responsabbli għal `kill()` jew `killAll()` meta jkun lest.

## Avvenimenti u spezzjoni

Il-maniġer jarmi `stdout`, `stderr`, u `exit`, kull wieħed bi `sessionId`. `sessionError` jirrapporta żball tat-trasport sanitizzat. L-avveniment `error` tal-kompatibilità jiġi emess biss meta jkollu abbonat, għalhekk binarju nieqes ma jistax jikkawża żball EventEmitter mhux immaniġġjat.

Is-callback tal-aġġornament tal-għodda fakultattiva josserva notifiki `tool_call` u `tool_call_update` għad-dawran attwali tas-sessjoni ta' oriġini. Kull aġġornament iġorr is-sejħa ta' l-għodda ID u jista' jinkludi data dwar ir-riżultat jew l-iżball. Il-ħaddiem iwettaq is-sejħa tal-għodda u jirċievi r-riżultat tiegħu direttament. Ittratta t-tagħbija kollha osservata bħala dejta mhux fdata.

- `getSession(sessionId)` jirritorna sessjoni ġestita jew `undefined`.
- `getActiveSessions()` jeskludi sessjonijiet imwaqqaf jew waqfien.
- `sendInput(sessionId, input)` huwa disponibbli biss għal adapter wirt ħaj; ACP nattiv jirrifjuta l-input mhux ipproċessat biex jipproteġi n-nixxiegħa JSON-RPC tiegħu.
- `killAll()` itemm kull sessjoni mmexxija minn dik l-istanza.

## Limiti tal-validazzjoni

Fixtures deterministiċi jkopru l-handshake nattiv, l-output testwali, il-permessi
miċħuda, il-kanċellazzjoni, il-prompts konkorrenti, l-inizjalizzazzjoni falluta, it-tmiem tal-
proċess, il-limiti tal-output, u l-iżolament tas-sigrieti. Ir-rigressjonijiet eżistenti tal-buffer/listener
tradizzjonali jibqgħu koperti. Dawn it-testijiet ma jurux login attiv ma' Gemini
jew inferenza b'suċċess mill-fornitur; dawn jeħtieġu smoke test awtorizzat separatament
fl-ambjent fil-mira.

## Dokumentazzjoni relatata

- [Protokolli tal-aġenti](./AGENT_PROTOCOLS_GUIDE.md)
- [Kuntratti tat-tnedija tas-CLI](../guides/CLI-LAUNCH-CONTRACTS.md)
- [Għodod tas-CLI](../reference/CLI-TOOLS.md)
- [Server A2A](./A2A-SERVER.md)
- [Aġenti tal-cloud](./CLOUD_AGENT.md)
