<!--
zdroj: maximhq/bifrost docs/integrations/genai-sdk/interactions.mdx
upstream-commit: 093b91f34c2fb5adbe4eb377f025fe87f2985458
prelozeno: 2026-12-01
-->

# Interactions API

*Volejte Interactions API od Googlu přes Bifrost, na Gemini a Vertexu nebo na kterémkoli jiném poskytovateli, s uloženými tahy, během na pozadí a agenty.*

## Přehled

Interactions API od Googlu uchovává konverzaci na straně Googlu. Pošlete jeden tah, dostanete zpět `id` interakce a v dalším tahu ho uvedete jako `previous_interaction_id`, místo abyste znovu posílali celou historii. API také spouští dlouhé úlohy na pozadí a obsluhuje agenty, například Deep Research.

Bifrost ho obsluhuje jako typovanou trasu pod `/genai`. Na každé volání se uplatní governance, logování, sledování nákladů a fallbacky.

| Operace | Cesta Gemini | Cesta Vertex |
|---|---|---|
| Vytvoření | `POST /genai/v1beta/interactions` | `POST /genai/v1beta1/projects/{project}/locations/{location}/interactions` |
| Načtení (`?stream=true` ho přehraje znovu) | `GET /genai/v1beta/interactions/{id}` | `GET .../interactions/{id}` |
| Zrušení běhu na pozadí | `POST /genai/v1beta/interactions/{id}/cancel` | `POST .../interactions/{id}/cancel` |
| Smazání | `DELETE /genai/v1beta/interactions/{id}` | `DELETE .../interactions/{id}` |

Kromě `/v1beta` se přijímá i `/genai/v1/interactions`.

## Který poskytovatel požadavek zpracuje

Bifrost vybírá poskytovatele stejně jako u `generateContent`:

1. Prefix `provider/model` v poli `model` (nebo `agent`), například `openai/gpt-4o-mini`.
2. Hlavička `x-model-provider`.
3. Vertex, když cesta uvádí projekt a lokalitu nebo když je token OAuth token Googlu (`Bearer ya29...`).
4. Jinak Gemini.

Načtení, zrušení a smazání žádný model nenesou. Pokud běh nepochází z Gemini, přidejte k nim `?provider=<name>`.

**Gemini a Vertex.** Patří sem i vlastní poskytovatel postavený na jednom z nich. Bifrost předá vaše tělo Googlu tak, jak jste ho poslali, a vrátí odpověď Googlu bajt po bajtu, takže funguje každé pole Interactions: agenti, `agent_config`, `environment`, `webhook_config`, kroky vestavěných nástrojů i thought signatures. Bifrost jen odstraní prefix poskytovatele z pole `model` (nebo `agent`), odebere své vlastní pole `fallbacks` a u streamovaného požadavku, který ho vynechal, nastaví `stream: true`. Když fallback přepne mezi agentem a modelem, pole se přejmenuje, aby odpovídalo, a `agent_config` nemůže přejít na model. Agent, kterého hostujete pod vlastním jménem, běží jako agent, protože ho vaše tělo uvádí v poli `agent`. Nástroje a kroky, které nemají podobu v Responses, například `google_maps` nebo typ kroku, který Bifrost nemodeluje, se ke Googlu dostanou také. Bifrost je vynechá jen z kopie, kterou používá pro směrování, governance a logování. Stream je stream událostí Googlu a končí `event: done`.

**Kterýkoli jiný poskytovatel.** Požadavek, který obsahuje něco, co obsluhuje jen Google, například agenta nebo obrázkový `response_format`, vrátí u jiného poskytovatele 400, a to i tehdy, když ho vybere pravidlo směrování nebo fallback. Jinak Bifrost převede požadavek na Responses API, spustí ho u daného poskytovatele a odpověď vykreslí jako Interaction: text modelu jako krok `model_output` s citacemi jako anotacemi, uvažování jako krok `thought` a volání nástrojů jako kroky `function_call` se stavem `requires_action`. Webové vyhledávání, spuštění kódu, načtení webu, vyhledávání v souborech nebo volání MCP, které poskytovatel spustil sám, se vrátí jako odpovídající kroky volání a výsledku (`google_search_call` a `google_search_result` a tak dále) a počet jeho vyhledávání jako `grounding_tool_count`. Stream se vrátí jako události `interaction.created`, `step.start`, `step.delta`, `step.stop` a `interaction.completed`. Pole, kterým rozumí jen Google (`agent`, `agent_config`, `environment`, `environment_id`, `webhook_config`, `max_total_tokens` a `response_format` s jakoukoli položkou, která není text, například zvuk nebo seznam textu a zvuku), na této cestě vrátí 400, místo aby se zahodila. Fallback z Gemini na jiného poskytovatele jde touto cestou automaticky. Protože by je takový pokus zahodil, požadavek na Gemini nebo Vertex se seznamem fallbacků mimo rodinu Googlu se odmítne předem, ještě před prvním pokusem, pokud nese tato pole jen pro Google, deklaruje nástroj, který jiný poskytovatel neumí spustit (například `google_maps`), nebo přehrává kroky vestavěných nástrojů Googlu (`google_search_call`, `code_execution_result` a tak dále). Fallbacků, které zůstávají na Gemini a Vertexu, se to netýká. Fallback zapsaný bez prefixu poskytovatele běží u poskytovatele, kterého uvádí `model` požadavku, takže `openai/gpt-4o-mini` s `fallbacks: ["gpt-4o"]` přejde na `openai/gpt-4o`. Když ani `model` prefix nemá, fallback běží u poskytovatele, kterého pro požadavek vybere výše uvedený seznam. V případě pochybností prefix vypište.

## Příklady

### Python

```python
from google import genai
from google.genai.types import HttpOptions

client = genai.Client(
    api_key="<YOUR-BIFROST-VIRTUAL-KEY>",
    http_options=HttpOptions(base_url="http://localhost:8080/genai"),
)

first = client.interactions.create(model="gemini-3-flash-preview", input="Remember the number 42.")
second = client.interactions.create(
    model="gemini-3-flash-preview",
    input="Which number did I ask you to remember?",
    previous_interaction_id=first.id,
)
print(second.output_text)

# The same call on another provider, through the same SDK
other = client.interactions.create(model="openai/gpt-4o-mini", input="Say hi")
```

### cURL

```bash
curl http://localhost:8080/genai/v1beta/interactions \
  -H "Content-Type: application/json" \
  -H "x-bf-vk: <YOUR-BIFROST-VIRTUAL-KEY>" \
  -d '{"model": "gemini-3-flash-preview", "input": "Remember the number 42."}'

# Background Deep Research run, then poll it
curl http://localhost:8080/genai/v1beta/interactions \
  -H "Content-Type: application/json" \
  -H "x-bf-vk: <YOUR-BIFROST-VIRTUAL-KEY>" \
  -d '{"agent": "deep-research-preview-04-2026", "input": "Survey river restoration projects in Europe.", "background": true}'
curl http://localhost:8080/genai/v1beta/interactions/<id> \
  -H "x-bf-vk: <YOUR-BIFROST-VIRTUAL-KEY>"
```

Hlavička klienta `Api-Revision` jde k poskytovateli beze změny.

## Z Responses API

`POST /v1/responses` s modelem `gemini/` nebo `vertex/` běží místo `generateContent` na Interactions, když požadavek potřebuje něco, co má jen Interactions:

- `previous_response_id`, které se pošle jako `previous_interaction_id`,
- `background: true`,
- agent jako model, například `gemini/deep-research-preview-04-2026`. U agenta, kterého hostujete pod vlastním jménem, zopakujte jméno v poli `agent` na nejvyšší úrovni: `{"model": "gemini/data-analyst", "agent": "data-analyst"}`. Pole `agent`, které neodpovídá modelu, se ignoruje,
- nástroj `tool_search`, který spouští Google (viz [Vyhledávání nástrojů](#vyhledávání-nástrojů)).

Všechny ostatní požadavky Responses dál používají `generateContent`. `id` odpovědi je id interakce, takže `GET`, `DELETE` a `POST .../cancel` na `/v1/responses/{id}?provider=gemini` běh načtou, smažou a zruší. Vstupní položky pocházejí z vlastních vstupních kroků běhu. Trasa OpenAI SDK (`/openai/v1/responses`) a Responses přes WebSocket procházejí stejnou kontrolou.

Google spouští vestavěné nástroje sám a každé spuštění hlásí jako krok volání a krok výsledku. Bifrost každou dvojici převede na položku Responses pro daný nástroj, takže výstup vypadá stejně jako vyhledávání nebo spuštění kódu u kteréhokoli jiného poskytovatele:

| Kroky Interactions | Položka Responses |
|---|---|
| `google_search_call` + `google_search_result` | `web_search_call` s dotazy |
| `code_execution_call` + `code_execution_result` | `code_interpreter_call` s kódem a jeho výstupem jako `logs` |
| `url_context_call` + `url_context_result` | jedno `web_fetch_call` pro každou URL, `failed` u URL, kterou Google nedokázal přečíst |
| `mcp_server_tool_call` + `mcp_server_tool_result` | `mcp_call` s popiskem serveru, názvem nástroje, argumenty a výstupem |
| `file_search_call` + `file_search_result` | `file_search_call` |

Anotace `url_citation` a `file_citation` v textu od Googlu se stanou anotacemi Responses a stream je posílá jako události `response.output_text.annotation.added`. Mluvený výstup je blok `input_audio`, stejně jako u `generateContent`. Kroky `google_maps` a `processing` nemají položku Responses a zůstávají pod `provider_extra_fields.steps`.

Nástroj Responses `mcp` se stane nástrojem Googlu `mcp_server`. Google spouští nástroje serveru sám bez kroku schválení, takže nástroj musí nastavit `require_approval: "never"` (výchozí hodnota v Responses je `always`) a jeho `allowed_tools` musí nástroje vyjmenovat, ne filtrovat. Cokoli jiného vrátí 400. `tool_choice` s `allowed_tools` musí vyjmenovat každý nástroj, takže položka vestavěného nástroje, například `{"type": "web_search"}`, vrátí 400, místo aby omezení zrušila. `tool_choice`, které vynucuje vestavěný nástroj, například `{"type": "file_search"}`, vrátí 400 ze stejného důvodu. `search_content_types` nástroje `web_search` (`text`, `image`) se stane polem Googlu `search_types`.

Token `authorization` nástroje Responses `mcp` se k serveru dostane jako hlavička `Authorization: Bearer`, pokud `headers` už `Authorization` nenastavuje.

Nástroj `file_search` posílá své `vector_store_ids` jako `file_search_store_names` Googlu a `max_num_results` jako `top_k`. Google nemá obdobu `filters` ani `ranking_options`, takže nástroj, který nastaví kterékoli z nich, vrátí 400, místo aby prohledal dokumenty, které by filtr vyloučil. Položky `file_search_result` se vrátí jako `results` položky `file_search_call` a každá nativní položka je celá zachovaná pod `attributes`.

Omezení, které Google nedokáže uplatnit, vrátí 400, místo aby se zahodilo: filtry domén u `web_search` a `web_fetch` a prázdný seznam `allowed_tools` u nástroje `mcp`. Značkování vyhledávacího widgetu Googlu je pod `provider_extra_fields.search_suggestions`.

Nástroj Responses `computer_use_preview` se stane nástrojem Googlu `computer_use`. Jeho prostředí se mapuje na `browser`, `mobile` nebo `desktop`.

Když přehráváte bezstavovou konverzaci, položky vestavěných nástrojů z dřívějšího tahu se ze vstupu vynechají. Spustil je Google a nemá z čeho je přehrát.

### Vyhledávání nástrojů

[Tool retrieval](https://aistudio.google.com/docs/tool-retrieval) od Googlu umožňuje modelu prohledat velký seznam nástrojů a načíst jen definice, které potřebuje. Běží jen na Interactions, na Gemini 3.6 a novějších. Požadavek Responses ho používá stejně jako hostované vyhledávání nástrojů od OpenAI:

```json
{
  "model": "gemini/gemini-3.8-flash",
  "input": "What is 100 USD in EUR?",
  "tools": [
    {"type": "tool_search"},
    {"type": "function", "name": "convert_currency", "description": "Convert an amount from one currency to another.", "defer_loading": true, "parameters": {"type": "object", "properties": {"amount": {"type": "number"}, "from": {"type": "string"}, "to": {"type": "string"}}}},
    {"type": "mcp", "server_label": "weather", "server_url": "https://example.com/mcp", "require_approval": "never", "defer_loading": true}
  ]
}
```

`defer_loading` se ke Googlu dostane u nástrojů `function` a `mcp`. Vyhledávání Googlu se ve výstupu objeví jako položka `tool_search_call`, která uvádí, co model hledal, a položka `tool_search_output`, která vypisuje načtené definice. Obě mají `execution: "server"`. Jeden tah může obsahovat několik vyhledávání a po vyhledávání bez shody může následovat text, proto kontrolujte `type` každé položky a spouštějte jen položky `function_call`. Každá položka vyhledávání nese podpis Googlu jako `encrypted_content`. Při přehrávání bezstavové konverzace (`store: false`) pošlete položky zpět beze změny, protože Google odmítne volání odloženého nástroje, jehož vyhledávání nedokáže ověřit. `tool_search_call` bez `encrypted_content`, například takový, který spustil OpenAI, se ze vstupu vynechá.

Požadavek, který odkládá nástroje bez `tool_search`, ho u modelu podporujícího tool retrieval dostane přidaný, protože Google samotné `defer_loading` odmítá. Bez `previous_response_id` takový požadavek zůstane na `generateContent`, kde vyhledávání spustí sám Bifrost. U modelu staršího než Gemini 3.6 se odložené nástroje načtou předem.

Pro vyhledávání, které spouští vaše aplikace, pošlete `{"type": "tool_search", "execution": "client", "name": "...", "description": "...", "parameters": {...}}`. Bifrost ho pošle Googlu s jeho jménem, a pokud jméno vynecháte, se jménem `tool_search`. Volání modelu na toto vyhledávání se vrátí jako položka `tool_search_call` s `execution: "client"`. Odpovězte položkou `tool_search_output` se stejným `call_id`, `execution: "client"` a definicemi k načtení v `tools` a Bifrost ji Googlu pošle jako `function_result`. Google odmítá `defer_loading` vedle klientského vyhledávání, takže s ním se odložené nástroje načtou předem. Samotné klientské vyhledávání požadavek na Interactions nepřesune. Pošlete ho s `previous_response_id` nebo na trase `/genai`.

Google odmítne `tool_choice`, které uvádí funkci, jež není v seznamu `tools`. Proto se funkce načtená vaším vyhledáváním deklaruje i tehdy, když ji `tool_choice` vynucuje nebo uvádí v `allowed_tools`. Pojmenujte ji tak, jak ji vaše vyhledávání vrátilo: funkci jmenného prostoru jejím vlastním jménem. Pokud funkci s tímto jménem mají dva načtené jmenné prostory, vrátí se 400. Vertex nepřijímá seznam funkcí jako výsledek vyhledávání. Tam se deklaruje každá funkce, kterou vaše vyhledávání načetlo, a výsledek jde do Vertexu jako text.

Každé vyhledávání na straně serveru je další volání modelu. Google hlásí jeho tokeny promptu v `total_tool_use_tokens` a Bifrost je účtuje jako vstupní tokeny. Na `/genai/v1beta/interactions` jde tělo do Gemini a Vertexu tak, jak jste ho poslali, včetně `short_description`. U jiného poskytovatele se `tool_search`, `defer_loading` a kroky vyhledávání ve vstupu přeloží a `short_description` se zahodí. Google tool retrieval na Vertexu nedokumentuje, ale `gemini-3.6-flash` a `gemini-3.7-flash` ho tam obsluhují.

Běh, který se zastaví na kontrolním bodu (`requires_continuation`), se vrátí jako `incomplete`, s `incomplete_details.reason` nastaveným na `requires_continuation` a tokenem pod `provider_extra_fields.continuation_token`. Chcete-li pokračovat, pošlete ho zpět s `previous_response_id`. Na `/v1/responses` dejte `continuation_token` na nejvyšší úroveň těla. Na `/openai/v1/responses` ho dejte pod `extra_params` a pošlete `x-bf-passthrough-extra-params: true`, protože tato trasa předává `extra_params` jen s touto hlavičkou.

Agent, který běží v sandboxu, například Antigravity, vrací id sandboxu pod `provider_extra_fields.environment_id`. Chcete-li sandbox použít znovu, pošlete toto id jako `environment` s `previous_response_id`, na stejném místě jako `continuation_token`.

Google uplatňuje nastavení modelu jen na modely. U agenta vrátí 400 `max_output_tokens`, `temperature`, `seed`, `stop`, úsilí uvažování a `tool_choice` jiné než `auto`. API nemá `top_p`, takže hodnota jiná než 1 vrátí 400 u modelů i agentů. Shrnutí uvažování se u Deep Research stane polem `agent_config.thinking_summaries` a u ostatních agentů vrátí 400.

`previous_response_id` a id u načtení, zrušení, smazání nebo výpisu vstupních položek musí označovat interakci. Id `resp_...` pochází z tahu Gemini, který běžel na `generateContent`, nebo z běhu se `store: false`, kterému Google žádné id nedává. Ani jeden neukládá nic, na co by šlo navázat, proto Bifrost vrátí 400, místo aby ho poslal Googlu. Konverzace, ve které chcete pokračovat, musí začít na Interactions: s `background`, s agentem nebo na trase interactions pod `/genai`.

`function_call_output` nemá v Responses API jméno, ale Google ho vyžaduje. Bifrost ho vezme z odpovídajícího `function_call` ve vašem vstupu, nebo ho jednou načte z předchozí interakce, když pokračujete s `previous_response_id`. Pošlete `name` přímo ve výstupu a toto načtení se vynechá.

Google dává `event_id` některým událostem streamu na pozadí a část pro tuto událost ho nese. Chcete-li stream obnovit, předejte poslední přečtené id jako `last_event_id` v `GET /v1/responses/{id}?stream=true`.

Vstupní položky se vypisují od nejnovější a ve výchozím stavu po 20 na stránku, stejně jako v Responses API. Pro pořadí běhu předejte `order=asc`, pro jinou velikost stránky `limit`.

## Vertex

Vertex obsluhuje API pod `v1beta1` a odmítá API klíče, takže klíč Vertexu potřebuje přihlašovací údaje servisního účtu. Bifrost posílá každé volání do vlastního projektu a regionu klíče. Když je nastaveno více klíčů, projekt a lokalita v cestě pro ně vyberou klíč a načtení, zrušení nebo smazání přeskočí klíče v regionu, který Interactions neobsluhuje, pokud klíč neuvedete. Google uchovává běh v projektu a lokalitě, kde vznikl. Když by tah s `previous_interaction_id` mohl jít ke klíčům ve více z nich, Bifrost nejdřív načte předchozí běh, aby zjistil, které klíče na něj dosáhnou. Alias modelu, který nastavuje projekt nebo region, přepíše nastavení klíče, takže klíč nastavený na `global` se přes alias může dostat i k regionálnímu endpointu. Google obsluhuje Interactions jen v `global`, `us` a `eu`, takže klíč pevně nastavený na jediný region, například `us-central1`, dostane chybu od Googlu. Klíč jen s API klíčem se odmítne. Modely Gemini starší než Gemini 3 Vertex Interactions odmítá.

## Účtování

Běh, který skončí už během vytvoření, se účtuje při vytvoření jako každý jiný požadavek. Google ve výchozím stavu běh ukládá a při každém načtení opakuje jeho celou spotřebu, proto Bifrost nikdy neúčtuje načtení, znovu přehraný stream ani zrušení a jejich tokeny se nezapočítávají do limitů požadavků. Běh na pozadí se účtuje jednou, když ho první načtení najde dokončený, a to u požadavku, který ho vytvořil. Pokud ho už nikdo znovu nenačte, Bifrost ho dotazuje klíčem, který ho vytvořil. Streamované vytvoření na pozadí, které se uzavře, zatímco běh pořád pokračuje, nahlásí běh v poslední události, takže se běh účtuje stejně. Vlastní řádek takového vytvoření žádnou spotřebu nenese. Výjimkou je klient, který se odpojí před koncem streamu: požadavek se zruší dřív, než se běh nahlásí, takže ho Bifrost nedotazuje ani neúčtuje. Stejné účtování používá [GenAI passthrough](https://docs.getbifrost.ai/integrations/passthrough#interactions-and-agents).

Spotřeba odpovídá vlastnímu účtování Googlu. `total_tool_use_tokens`, tedy tokeny, které spuštění kódu nebo načtená stránka vrací modelu, se počítají jako vstupní tokeny, takže vstup a výstup dávají dohromady `total_tokens`. Za spuštění Google Search v `grounding_tool_count` se účtuje poplatek za vyhledávací dotaz: jedna jednotka za dotaz u Gemini 3 a novějších, jedna za požadavek s groundingem u starších modelů.

## Omezení

- Výpis interakcí (jen Vertex) není typovaná trasa. Použijte `/genai_passthrough`.
- Kroky `google_maps` a `processing` nemají položku Responses. Na `/v1/responses` zůstávají pod `provider_extra_fields.steps` a přeložený požadavek `/genai` nástroj `google_maps` odmítne.
- Přeložený nástroj `computer_use`, který nastavuje `excluded_predefined_functions` nebo `enable_prompt_injection_detection`, vrátí 400, protože jiný poskytovatel by ho nedodržel.
- `place_citation` a anotace řeči nemají anotaci v Responses a nemapují se.
- Načtená interakce (`GET /v1/responses/{id}`) vrací volání modelu na klientské vyhledávání nástrojů jako obyčejné `function_call`, protože načtení nemá požadavek, který by vyhledávací nástroj pojmenoval.

---

<sub>Přeloženo z oficiální dokumentace Bifrostu (Apache 2.0), soubor `docs/integrations/genai-sdk/interactions.mdx`, commit `093b91f`. Změny: překlad do češtiny, převod z MDX do Markdownu. Originál: https://docs.getbifrost.ai/integrations/genai-sdk/interactions</sub>
