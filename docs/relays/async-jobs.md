<!--
zdroj: maximhq/bifrost docs/relays/async-jobs.mdx
upstream-commit: 093b91f34c2fb5adbe4eb377f025fe87f2985458
prelozeno: 2026-12-01
-->

# Async Jobs

*Účtujte API, které pracuje na pozadí, jednou za úlohu po jejím dokončení, ne při každém dotazu na stav.*

Některá API neodpovídají výsledkem. Spustí **úlohu**, vrátí její ID a volající se ptá na stav, dokud úloha neskončí. Takhle funguje AWS Textract: `StartDocumentAnalysis` vrátí `JobId` a `GetDocumentAnalysis` hlásí stav a po dokončení i stránky.

Kdyby se takové API účtovalo jako běžná volání, platilo by se za každý dotaz na stav a cena samotné práce (stránek) by byla známá až na konci. **Asynchronní úloha** na trase řeší obojí:

1. Volání, které úlohu spouští, se účtuje jako obvykle, poplatkem trasy.
2. Bifrost přečte z odpovědi ID úlohy a sám se na úlohu dotazuje s přihlašovacími údaji relay, dokud nenahlásí konečný stav.
3. Když úloha uspěje, Bifrost ocení tuto konečnou odpověď (například počet stránek krát cena za stránku) a naúčtuje ji **jednou** na rozpočty, na které se účtovalo spouštěcí volání.
4. Vlastní dotazy volajícího na stav nic nestojí: Bifrost pozná volání, které odpovídá dotazu na stav úlohy, a předá ho zdarma, ať dorazí na kteroukoli trasu.

## Nastavení úlohy

### Webové rozhraní

1. Otevřete **Relays**, vyberte relay a nad jeho trasami zvolte **Add Async Job**.
2. V části **Start Route** nastavte volání, které úlohu spouští: metodu `POST`, cestu `/` a podmínku na hlavičku `X-Amz-Target` = `Textract.StartDocumentAnalysis`. **Fee per Start (USD)** nastavte na `0.01` a **Job ID Path** na `JobId`.
3. V části **Status Check** nastavte, jak se Bifrost na úlohu dotazuje: metodu `POST`, cestu `/`, hlavičku `X-Amz-Target` = `Textract.GetDocumentAnalysis`, tělo `{"JobId":"{{job.id}}","MaxResults":1}` s typem obsahu `application/x-amz-json-1.1`, **Status Path** `JobStatus`, **Succeeded Statuses** `SUCCEEDED, PARTIAL_SUCCESS` a **Failed Statuses** `FAILED`.
4. V části **Job Pricing** nastavte **Price per Unit (USD)** na `0.0015`, **Units Read From** na odpověď, **Measure** na **Number at path** a **Units Path** na `DocumentMetadata.Pages`.
5. Zvolte **Add Async Job**.

Úloha se zobrazí v tabulce tras u své spouštěcí trasy. Když tuto trasu upravíte, asynchronní úloha se znovu otevře.

### config.json

Tento relay pro Textract účtuje 0,01 USD za spuštění analýzy a 0,0015 USD za stránku po jejím dokončení. Dotazy na stav jsou zdarma.

```json
{
  "relays": [
    {
      "name": "textract",
      "base_url": "https://textract.us-east-1.amazonaws.com",
      "auth": { "type": "aws_sigv4", "aws": { "service": "textract" } },
      "credential": { "aws": { "region": "us-east-1", "access_key": "env.AWS_ACCESS_KEY_ID", "secret_key": "env.AWS_SECRET_ACCESS_KEY" } },
      "routes": [
        {
          "method": "POST",
          "path": "/",
          "headers": { "X-Amz-Target": "Textract.StartDocumentAnalysis" },
          "usage": { "cost_per_request": 0.01 },
          "job": {
            "id_path": "JobId",
            "poll": {
              "method": "POST",
              "path": "/",
              "headers": { "X-Amz-Target": "Textract.GetDocumentAnalysis" },
              "body": "{\"JobId\":\"{{job.id}}\",\"MaxResults\":1}",
              "content_type": "application/x-amz-json-1.1"
            },
            "status_path": "JobStatus",
            "succeeded": ["SUCCEEDED", "PARTIAL_SUCCESS"],
            "failed": ["FAILED"],
            "interval_seconds": 30,
            "timeout_seconds": 21600,
            "usage": { "units_path": "DocumentMetadata.Pages", "cost_per_unit": 0.0015 }
          }
        }
      ]
    }
  ]
}
```

### Helm

Stejný relay pod `bifrost.relays`:

```yaml
bifrost:
  relays:
    - name: textract
      base_url: "https://textract.us-east-1.amazonaws.com"
      auth:
        type: aws_sigv4
        aws:
          service: textract
      credential:
        aws:
          region: us-east-1
          access_key: "env.AWS_ACCESS_KEY_ID"
          secret_key: "env.AWS_SECRET_ACCESS_KEY"
      routes:
        - method: POST
          path: /
          headers:
            X-Amz-Target: "Textract.StartDocumentAnalysis"
          usage:
            cost_per_request: 0.01
          job:
            id_path: JobId
            poll:
              method: POST
              path: /
              headers:
                X-Amz-Target: Textract.GetDocumentAnalysis
              body: '{"JobId":"{{job.id}}","MaxResults":1}'
              content_type: application/x-amz-json-1.1
            status_path: JobStatus
            succeeded: [SUCCEEDED, PARTIAL_SUCCESS]
            failed: [FAILED]
            interval_seconds: 30
            timeout_seconds: 21600
            usage:
              units_path: DocumentMetadata.Pages
              cost_per_unit: 0.0015
```

`MaxResults: 1` drží každý dotaz malý: Textract i tak hlásí `JobStatus` a `DocumentMetadata.Pages`, jen bez úplných výsledků.

Spouštěcí trasa uvádí jednu operaci, protože každé spuštění má vlastní dotaz na stav: `StartDocumentAnalysis` se kontroluje přes `GetDocumentAnalysis`, kdežto `StartDocumentTextDetection` potřebuje `GetDocumentTextDetection`. Pokud chcete účtovat i úlohy detekce textu, přidejte druhou spouštěcí trasu pro `Textract.StartDocumentTextDetection` s vlastním `job.poll`.

## Pole

| Pole | Povinné | Co dělá |
| --- | --- | --- |
| `id_path` | Ano | Kde je ID úlohy v odpovědi na spouštěcí volání, například `JobId`. |
| `poll.method` | Ne | Metoda dotazu na stav. Výchozí `POST`. |
| `poll.path` | Ano | Cesta dotazu na stav pod základní URL. `{{job.id}}` se nahradí ID úlohy, například `/jobs/{{job.id}}`. `{{job.id}}` musí být v cestě, v hlavičce nebo v těle. Parametr dotazu, který nese přihlašovací údaj, se odmítne. |
| `poll.headers` | Ne | Hlavičky dotazu na stav. Hodnoty mohou obsahovat `{{job.id}}`. Hlavičky s přihlašovacími údaji se odmítnou: relay přidá své vlastní. |
| `poll.body` | Ne | Tělo dotazu na stav. `{{job.id}}` se nahradí a escapuje podle typu těla: JSON, formulář nebo XML. |
| `poll.content_type` | Ne | Typ obsahu těla. Výchozí `application/json`. |
| `status_path` | Ano | Kde je stav v odpovědi na dotaz na stav, například `JobStatus`. |
| `succeeded` | Ano | Stavy, které úlohu ukončí a naúčtují. Na velikosti písmen nezáleží. |
| `failed` | Ne | Stavy, které úlohu ukončí bez poplatku. |
| `interval_seconds` | Ne | Počet sekund mezi dotazy. Výchozí `30` a musí být kratší než časový limit (počítá se i výchozí). První dotaz proběhne jeden interval po spuštění. Při časovém limitu blízkém intervalu může proběhnout těsně po termínu a pak se stále počítá jako poslední dotaz úlohy. Bifrost hledá úlohy k dotazu každých 10 sekund a po mnoha pokusech se dotazuje méně často. |
| `timeout_seconds` | Ne | Po této době se dotazování zastaví. Výchozí `3600`, nejvýše 7 dní. V termínu se na úlohu zeptá ještě jednou. |
| `reused_id_is_new_job` | Ne | `true`, když API může pro novou práci vrátit ID, které už použilo, například ID úlohy, které volí volající. Pak spuštění, které vrátí ID už naúčtované úlohy, zahájí novou úlohu. Výchozí `false`: takové spuštění je opakování a znovu se neúčtuje. |
| `usage` | Ne | Jak se ocení konečná odpověď, nad rámec [cen](https://docs.getbifrost.ai/relays/pricing) trasy a relay. Znovu se účtuje jen `cost_per_request` nastavený tady: poplatek trasy se naúčtoval už při spuštění úlohy. |

Trasa, která spouští úlohu, musí být zpoplatněná a nikdy se nestreamuje, protože Bifrost z její odpovědi čte ID úlohy.

## Co se účtuje

| Úloha | Účtuje se |
| --- | --- |
| Spuštěna | Poplatek spouštěcí trasy, jako u každého volání. |
| Nahlásí stav ze `succeeded` | Její konečná odpověď oceněná podle `usage` úlohy, jednou. |
| Nahlásí stav z `failed` | Nic dalšího. |
| Uspěje, ale v odpovědi chybí to, co `usage` čte (jednotky, `cost_path` nebo tokeny, když úloha nečte ani jedno) | Nic dalšího. Zkontrolujte cesty v `usage`. Cesty k tokenům zděděné z relay se u úlohy oceňované podle jednotek nebo cesty k ceně nepočítají. |
| Při posledním dotazu po `timeout_seconds` stále běží | Nic dalšího. |
| Dotaz selže: API úlohu nezná (`404`), přihlašovací údaj je odmítnut (`401`, `403`), jiná chyba `4xx`, omezení rychlosti nebo `5xx` | Zatím nic. Bifrost to zkouší znovu až do `timeout_seconds`, protože tyto chyby bývají dočasné (úloha ještě není vidět, klíč se právě mění). Pokud selže i poslední dotaz, nic dalšího. |

Volající, který spuštění zopakuje a dostane zpět stejné ID úlohy (Textract to dělá při opakovaném `ClientRequestToken`), zaplatí poplatek za spuštění znovu, ale úloha se naúčtuje jen jednou, i když opakování přijde až po jejím skončení. `reused_id_is_new_job` nastavte jen u API, které ID znovu používá pro novou práci.

> [!NOTE]
> Pokud uzel brány naúčtuje rozpočet a pak se mu nepodaří uložit, že to udělal, může jiný uzel tutéž úlohu započítat do rozpočtu podruhé. Řádek úlohy v Relay Logs se přesto zapíše jen jednou.

Konečný poplatek jde na rozpočty virtuálního klíče, týmu a zákazníka, kteří úlohu spustili, i když se mezitím změnili. Do limitů požadavků se nepočítá žádný další požadavek.

## Dotazy na stav jsou zdarma

Vlastní dotaz volajícího na stav se nikdy neúčtuje a nepotřebuje vlastní trasu. Bifrost porovná každé volání s dotazem na stav úlohy: metodu, cestu, pole dotazu, pevné hlavičky a pevná pole těla, s jakýmkoli ID úlohy na místě `{{job.id}}`. Volání, které odpovídá a uvádí úlohu, kterou Bifrost s tímto dotazem na stav spustil (ještě běžící nebo už vyúčtovanou, aby volající mohl dál číst výsledky dokončené úlohy), se předá zdarma na jakékoli trase. Vymyšlené ID není dotaz na stav, takové volání tedy jde přes trasy relay a ty ho ocení. Vypnutá trasa dál odpovídá `404` a nepočítá se ani ID úlohy, které Bifrost nesleduje (viz níže).

Pole, která dotaz na stav nezmiňuje, mohou obsahovat cokoli, takže volající může přidat vlastní token stránkování. Číslo v poli pro stránkování (`MaxResults`, `limit`, `page_size`, `offset` a podobné názvy) může být jakékoli, takže `MaxResults: 1` v dotazu na stav odpovídá i volajícímu, který chce 1000. Každé jiné číslo se musí shodovat přesně, stejně jako text, aby se číselný kód operace, například `"Action": 1`, nedal zaměnit za jiný. Seznam musí mít stejný počet položek, aby dávkové volání nemohlo nést operaci navíc.

Porovnávání po polích platí pro těla JSON a formulářů. Tělo XML nebo prostý text je dotazem na stav jen tehdy, když se přesně shoduje s tělem dotazu na stav a toto tělo neobsahuje `{{job.id}}`. Jinak volání jde přes trasy relay a ty ho ocení.

## Úprava trasy za běhu úloh

Úlohy se evidují podle dotazu na stav, ne podle trasy, která je spustila:

- Úprava spouštěcí trasy (její cesty, hlaviček, ceny nebo vynucených polí) běžící úlohy neovlivní. Dotazy volajících na jejich stav zůstanou zdarma a spuštění zopakované po úpravě je stále tatáž úloha, naúčtovaná jednou.
- Úprava samotného dotazu na stav z něj udělá jiné volání. Úlohy spuštěné před úpravou se i tak vyúčtují, ale dotazy volajících na ně jdou přes trasy a spuštění zopakované po úpravě se počítá jako nová úloha.
- Smazání trasy nechá její běžící úlohy vyúčtovat samostatně. Dotazy volajících na ně jdou přes trasy.
- Trasy, které sdílejí jeden dotaz na stav, sdílejí i své úlohy: spuštění, které vrátí ID, jež už má otevřená úloha jiné trasy, je tou úlohou a naúčtuje se jednou za její cenu.

## V Relay Logs

Spouštěcí volání je řádek jako každý jiný, s ID úlohy a stavem `started`. Když úloha skončí, přibude řádek **job** s konečným stavem, jednotkami a poplatkem. Odkazuje na řádek spouštěcího volání a nese jeho model, trasu a názvy virtuálního klíče, uživatele, týmu a projektu, přečtené z řádku spouštěcího volání stejně jako u řádku úlohy LLM. Spouštěcí řádky se zapisují v dávkách, takže úloha, kterou dotaz volajícího na stav vyúčtuje během několika sekund od spuštění, na tento řádek počká a vyúčtuje se při dalším dotazu. Po minutě se vyúčtuje i bez něj. S úlohou se ukládají jen hodnoty `x-bf-dim-*` spouštěcího volání, takže si její poplatek v metrikách zachová své [vlastní štítky](https://docs.getbifrost.ai/features/observability/prometheus). Úloha, kterou Bifrost nedokázal ocenit, svůj řádek dostane i tak, s důvodem a prázdnou cenou, a nic se neúčtuje. Úloha, jejíž relay byl smazán dřív, než skončila, se dál dotazuje až do svého časového limitu, protože relay může při opětovném načtení na chvíli chybět, a pak skončí jako *relay deleted or could not be loaded*.

Pokud odpověď na spouštěcí volání neobsahuje ID úlohy, které Bifrost může použít (prázdná odpověď, tělo, které není JSON, chybějící nebo prázdné ID nebo ID, které Bifrost nesleduje), naúčtuje se volání obvyklý poplatek a jeho řádek se označí **Job not tracked** s důvodem.

Řádek úlohy také ukazuje, jak se úloha sledovala: kolik dotazů na stav Bifrost poslal (průchod, který úlohu přeskočí, protože ji vyúčtovává jiný uzel, nic neposílá, takže se nepočítá), poslední stav úlohy, který přečetl, stav HTTP dotazu, který ji ukončil, a kdy byla vyúčtována. Odpovědi na tyto dotazy se neukládají.

Čekání může ukončit i vlastní dotaz volajícího na stav. Když jeho odpověď ukáže, že úloha skončila, a Bifrost tuto odpověď přečetl celou a nestreamoval ji zpět (stream událostí, trasa vynucující streamování nebo odpověď nad prahem velké odpovědi se streamuje a její úlohu vyúčtuje vlastní dotazování Bifrostu za stejnou cenu), Bifrost se na úlohu okamžitě zeptá sám, uloženým dotazem na stav úlohy, a naúčtuje ji z této odpovědi, nikdy z odpovědi volajícího. Zkrácená nebo upravená odpověď tak poplatek změnit nemůže. Řádek úlohy uvádí dotaz, který to spustil. Pokud dotaz Bifrostu selže nebo úloha stále běží, dotaz volajícího nic nevyúčtuje a rozhodne vlastní dotazování Bifrostu. Úloha, kterou upstream hlásí jako dokončenou, se takto vyúčtuje i po svém časovém limitu. Vlastní dotazování Bifrostu zůstává pojistkou a úloha se naúčtuje jednou, ať ji jako dokončenou najde dřív kterýkoli dotaz.

> [!NOTE]
> Úlohy zaznamenává logování požadavků. Když je logování vypnuté, spouštěcí volání se stále účtuje poplatkem, ale žádná úloha se nesleduje ani neúčtuje.

## ID úloh, které Bifrost nesleduje

ID úlohy pochází z odpovědi API a vkládá se do cesty dotazu na stav. Aby se s přihlašovacími údaji relay nedostalo na jinou cestu v API, Bifrost sleduje jen ID z tisknutelných znaků bez mezer, `\`, `?`, `#`, segmentů cesty `.` nebo `..` (ani s `;params` za nimi, jako `..;x`) o délce nejvýše 160 bajtů. Odpověď s jakýmkoli jiným ID se účtuje jako běžné volání a úloha se nesleduje.

---

<sub>Přeloženo z oficiální dokumentace Bifrostu (Apache 2.0), soubor `docs/relays/async-jobs.mdx`, commit `093b91f`. Změny: překlad do češtiny, převod z MDX do Markdownu. Originál: https://docs.getbifrost.ai/relays/async-jobs</sub>
