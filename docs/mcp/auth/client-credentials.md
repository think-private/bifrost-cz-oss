<!--
zdroj: maximhq/bifrost docs/mcp/auth/client-credentials.mdx
upstream-commit: 093b91f34c2fb5adbe4eb377f025fe87f2985458
prelozeno: 2026-12-01
-->

# OAuth Client Credentials

*Připojení k MCP serverům, které vydávají tokeny strojům. Přihlašovací údaje jsou registrované na jejich autorizačním serveru a všichni volající sdílejí jeden token.*

## Přehled

Některé MCP servery jsou určené pro komunikaci mezi stroji: nikdo se nepřihlašuje a server očekává klienta s vlastními přihlašovacími údaji. Pro ně je typ ověřování **OAuth Client Credentials** (`client_credentials`). Bifrost zaregistrujete jako klienta na autorizačním serveru daného serveru, předáte Bifrostu ID klienta a tajný klíč nebo privátní klíč a Bifrost si přístupový token získá sám.

Typ ověřování se řídí [rozšířením MCP OAuth Client Credentials](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) a Bifrost toto rozšíření serveru při připojení ohlásí.

- **Jeden token na server.** Všichni volající přistupují k serveru se stejným tokenem, podobně jako u [OAuth 2.0](https://docs.getbifrost.ai/mcp/auth/oauth) nastaveného administrátorem, ale bez přihlášení a bez kroku v prohlížeči.
- **Tajný klíč nebo privátní klíč.** Bifrost se ověřuje tajným klíčem klienta, nebo podepisuje client assertion privátním klíčem (`private_key_jwt`), takže žádné sdílené tajemství neopustí vaše nasazení.
- **Kontrola při uložení.** Bifrost si při ukládání vyžádá token, takže přihlašovací údaje, které autorizační server odmítne, nahlásí hned, a ne až při prvním volání nástroje.

| | OAuth 2.0 (`oauth`) | Client Credentials (`client_credentials`) |
|---|---|---|
| Kdo se přihlašuje | Administrátor, jednou, v prohlížeči | Nikdo |
| Registrace klienta | Bifrost se může zaregistrovat sám, nebo klienta zadáte | Klienta zaregistrujete předem |
| Jak se Bifrost ověřuje | Tajný klíč klienta, u veřejného klienta nijak | Tajný klíč klienta nebo privátní klíč |
| Obnova tokenu | Refresh token | Nový požadavek na token se stejnými přihlašovacími údaji |

---

## Předpoklady

- **Klient pro Bifrost na autorizačním serveru daného serveru**, který smí používat grant `client_credentials`. Postup registrace závisí na službě.
- **Jeho přihlašovací údaj**: tajný klíč klienta, nebo privátní klíč, jehož veřejný klíč zaregistrujete na autorizačním serveru. Klíč je RSA nebo EC ve formátu PEM.
- **MCP server je dostupný přes HTTP nebo SSE.** Servery STDIO a OpenAPI tento typ ověřování používat nemohou.

---

## Nastavení

### Webové rozhraní

1. Přejděte do **MCP Registry** a klikněte na **New MCP Server**.
2. Zadejte název a URL serveru a jako **Authentication type** zvolte **OAuth Client Credentials**.
3. V části **Client Credentials Configuration** zadejte **Client ID**.
4. V části **Authenticate with** zvolte:
   - **Client secret** a zadejte **Client secret**. **Send the secret** nechte na **Automatic**, pokud server nepřijímá jen jeden způsob.
   - **Private key (private_key_jwt)** a vložte **Private key**. **Signing algorithm** nechte na **Automatic (from the key)**, pokud server nevyžaduje konkrétní algoritmus. U klíče zadaného jako odkaz `env.` nebo `vault.` zvolte algoritmus sami (viz tabulka níže).
5. **Token URL** nechte prázdné, aby ho Bifrost našel sám, nebo zadejte token endpoint serveru.
6. Pokud server vyžaduje scopes, přidejte **Scopes**, a u autorizačních serverů, které ho chtějí, například Auth0, i **Audience** (viz [Nastavení pro běžné autorizační servery](#nastavení-pro-běžné-autorizační-servery)). Pak klikněte na **Create**.

![Nastavení OAuth Client Credentials ve formuláři New MCP Server](https://raw.githubusercontent.com/maximhq/bifrost/093b91f34c2fb5adbe4eb377f025fe87f2985458/docs/media/ui-mcp-client-credentials.png)

Přihlašovací údaje později změníte tak, že otevřete panel **Edit** serveru a přejdete na záložku **Authentication**.

### config.json

S tajným klíčem klienta:

```json
{
  "mcp": {
    "client_configs": [
      {
        "name": "billing",
        "connection_type": "http",
        "connection_string": "https://mcp.billing.example.com/mcp",
        "auth_type": "client_credentials",
        "tools_to_execute": ["*"],
        "client_credentials": {
          "client_id": "env.BILLING_MCP_CLIENT_ID",
          "client_secret": "env.BILLING_MCP_CLIENT_SECRET",
          "scopes": ["invoices:read"]
        }
      }
    ]
  }
}
```

S privátním klíčem:

```json
{
  "mcp": {
    "client_configs": [
      {
        "name": "billing",
        "connection_type": "http",
        "connection_string": "https://mcp.billing.example.com/mcp",
        "auth_type": "client_credentials",
        "tools_to_execute": ["*"],
        "client_credentials": {
          "client_id": "bifrost-gateway",
          "private_key": "env.BILLING_MCP_PRIVATE_KEY",
          "key_id": "bifrost-2026-11"
        }
      }
    ]
  }
}
```

Klient v `config.json` se nastaví při startu Bifrostu. Pokud Bifrost během několika sekund nenajde token endpoint, klienta přeskočí a zapíše chybu s jeho názvem. Klient se stejným názvem, který už je uložený, si ponechá uložené nastavení.

### Helm

```yaml
bifrost:
  mcp:
    enabled: true
    clientConfigs:
      - name: "billing"
        connectionType: "http"
        httpConfig:
          url: "https://mcp.billing.example.com/mcp"
        authType: "client_credentials"
        clientCredentials:
          clientId: "env.BILLING_MCP_CLIENT_ID"
          clientSecret: "env.BILLING_MCP_CLIENT_SECRET"
          scopes: ["invoices:read"]
```

Klíče v `clientCredentials` odpovídají polím níže v zápisu camelCase: `privateKey`, `keyId`, `authMethod`, `signingAlgorithm`, `assertionAudience`, `tokenUrl`, `resource` a `audience`.

| Pole | Povinné | Popis |
|---|---|---|
| `client_credentials.client_id` | Ano | ID klienta Bifrostu na autorizačním serveru. Podporuje odkazy `env.` a `vault.`. |
| `client_credentials.client_secret` | Jedno z těchto dvou | Tajný klíč klienta. Nelze kombinovat s `private_key`. Podporuje odkazy `env.` a `vault.`. |
| `client_credentials.private_key` | Jedno z těchto dvou | Privátní klíč RSA nebo EC ve formátu PEM. Bifrost jím u každého požadavku na token podepíše client assertion, s ID klienta jako `iss` a `sub`. Odpovídající veřejný klíč zaregistrujte na autorizačním serveru. Nelze kombinovat s `client_secret`. Podporuje odkazy `env.` a `vault.`. |
| `client_credentials.auth_method` | Ne | Jak se posílá tajný klíč: `client_secret_basic` (HTTP Basic) nebo `client_secret_post` (tělo požadavku). Když je prázdné, Bifrost použije tělo požadavku, pokud autorizační server uvádí jen `client_secret_post`, jinak HTTP Basic. Vyžaduje `client_secret`. |
| `client_credentials.key_id` | Ne | `kid` v client assertion, pro autorizační servery, které vybírají klíče podle ID. Vyžaduje `private_key`. |
| `client_credentials.signing_algorithm` | Ne | `RS256`, `RS384`, `RS512`, `PS256`, `PS384`, `PS512`, `ES256`, `ES384` nebo `ES512`. Když je prázdné, Bifrost vybere podle klíče: u klíče EC algoritmus `ES` pro jeho křivku, u klíče RSA první algoritmus RSA, který uvádí autorizační server, jinak `RS256`. U `private_key` zadaného přes `env.` nebo `vault.` Bifrost klíč při ukládání přečíst nemůže, proto použije `RS256`. Toto pole nastavte u klíče EC nebo tehdy, když autorizační server `RS256` nepřijímá. Vyžaduje `private_key`. |
| `client_credentials.assertion_audience` | Ne | `aud` v client assertion, pro autorizační servery, které očekávají URL svého vydavatele místo token endpointu (výchozí). Vyžaduje `private_key`. Musí být URL `https`. Prosté `http` se přijímá jen na `localhost` nebo adrese loopback, pro testování. |
| `client_credentials.token_url` | Ne | Token endpoint jako URL `https`. Když je prázdné, Bifrost ho najde přes MCP server, jak je popsáno níže. |
| `client_credentials.scopes` | Ne | Scopes, o které se žádá. |
| `client_credentials.resource` | Ne | Resource indicator posílaný s požadavkem na token. Když chybí, Bifrost pošle URL MCP serveru. U autorizačního serveru, který tento parametr odmítá, nastavte `""`. Ve webovém rozhraní zapněte **Don't send a resource**. |
| `client_credentials.audience` | Ne | `audience` posílané s požadavkem na token, pro autorizační servery, které podle něj vybírají API místo podle resource, například Auth0. Když chybí, neposílá se. |

---

## Jak Bifrost získá token

**Při uložení** Bifrost vyřeší vše potřebné, aby další požadavky na token závisely jen na tom, co jste uložili:

1. **Token endpoint.** Když je **Token URL** prázdné, Bifrost se zeptá MCP serveru, kde je jeho autorizační server, a přečte metadata tohoto serveru. Metadata musí uvádět grant `client_credentials`. Pokud ho neuvádějí nebo o něm mlčí, nastavte **Token URL** sami a endpoint se použije i tak.
2. **Odeslání tajného klíče nebo podpis assertion.** Bifrost zvolí možnosti **Automatic** podle tabulky výše a vaše volby porovná s tím, co autorizační server uvádí, pokud to uvádí.
3. **První token.** Bifrost si vyžádá jeden token. Pokud autorizační server přihlašovací údaje odmítne, uložení selže s jeho zdůvodněním.

Token URL, způsob odeslání a podpisový algoritmus, které Bifrost zvolil, se uloží se serverem a zobrazí se v jeho detailu.

**Při voláních nástrojů** Bifrost používá token pro všechny volající až do chvíle krátce před vypršením. Pak si se stejnými přihlašovacími údaji vyžádá nový. Žádný refresh token neexistuje a nikdo nic obnovovat nemusí. Pokud MCP server token odmítne dřív, Bifrost si vyžádá nový a připojí se znovu.

### Změna přihlašovacích údajů

Úprava ID klienta, tajného klíče, privátního klíče, scopes, resource nebo audience se projeví při dalším požadavku na token. Změna **Token URL** nebo **Assertion audience** mění, kam se váš přihlašovací údaj posílá, proto vás Bifrost před uložením požádá o nové zadání tajného nebo privátního klíče. Přihlašovací údaj uložený jako odkaz `env.` nebo `vault.` se posílá jako odkaz a znovu ho zadávat nemusíte.

---

## Nastavení pro běžné autorizační servery

Autorizační servery se liší v tom, co u požadavku na token očekávají. Tady jsou nastavení, která se liší od výchozích.

### Auth0

Auth0 vybírá API, pro které je token určený, podle vlastního parametru `audience`. Resource čte místo toho jen tehdy, když má tenant zapnutý **Resource Parameter Compatibility Profile**, a resource pak musí být Identifier daného API, ne URL MCP serveru, kterou Bifrost posílá ve výchozím stavu.

- **Token URL**: `https://<your-tenant>.auth0.com/oauth/token` nebo vaše vlastní doména.
- **Audience**: **Identifier** daného API, v dashboardu Auth0 v části **Applications > APIs**.
- Aplikaci Bifrostu typu Machine to Machine autorizujte pro toto API se scopes, o které žádá.

Bez audience Auth0 požadavek odmítne s hláškou „No audience parameter was provided, and no default audience has been configured“. Výjimkou je tenant, který má nastavené **Default Audience** v části **Settings > API Authorization Settings**, nebo má zapnutý profil kompatibility a **Resource** nastavené na Identifier daného API.

### Microsoft Entra ID

- **Token URL**: `https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token`. Metadata Entra neuvádějí granty, proto ho Bifrost sám nenajde.
- **Scopes**: jeden scope, Application ID URI následované `/.default`, například `api://mcp-server/.default`.
- Zapněte **Don't send a resource** (`"resource": ""`). Entra tento parametr odmítá.
- Použijte tajný klíč klienta. Entra v client assertion očekává otisk certifikátu, který assertion s privátním klíčem od Bifrostu neobsahuje.

### Okta

S vlastním autorizačním serverem Bifrost token endpoint najde sám. Vyžádejte alespoň jeden scope, pokud autorizační server nemá výchozí scope. Jinak Okta požadavek odmítne s `invalid_scope`.

---

## Autorizační servery v privátní síti

Stejně jako u [OAuth 2.0](https://docs.getbifrost.ai/mcp/auth/oauth#oauth-servers-on-localhost-or-a-private-network) posílá Bifrost požadavky na token a zjišťování ve výchozím stavu jen na veřejné adresy. Pokud autorizační server nebo MCP server běží na stejném hostiteli nebo ve vaší síti, přidejte jeho hostitele, IP adresu nebo rozsah CIDR do **OAuth Private Network Allowlist** v **MCP Settings**.

---

## Řešení potíží

### „does not advertise the client_credentials grant“

Metadata autorizačního serveru neuvádějí grant `client_credentials`, proto Bifrost nepředpokládá, že ho server přijímá. Pokud víte, že ho přijímá, nastavte **Token URL** na jeho token endpoint a uložte znovu.

### „could not discover the token endpoint“

Bifrost nenašel autorizační server přes MCP server nebo nedokázal přečíst jeho metadata. Zkontrolujte URL serveru a pak nastavte **Token URL** sami. U serveru v privátní síti viz [Autorizační servery v privátní síti](#autorizační-servery-v-privátní-síti).

### „the token endpoint refused the client credentials“

Autorizační server požadavek na token odmítl. Jeho zdůvodnění je dál ve zprávě. Zkontrolujte ID klienta a tajný klíč, zda klient smí používat grant `client_credentials` a zda jsou požadované scopes povolené. U privátního klíče zkontrolujte, že k němu sedí zaregistrovaný veřejný klíč a že **Key ID** je to, které server zaregistroval.

### „No audience parameter was provided“

Autorizační server je Auth0 a potřebuje znát API, pro které je token určený. Nastavte **Audience** na **Identifier** daného API, viz [Auth0](#auth0).

### „the authorization server does not accept ...“

Autorizační server uvádí, jaké způsoby ověření klienta nebo podpisové algoritmy přijímá, a vaše volba mezi nimi není. Zpráva uvádí, co přijímá: zvolte jednu z těchto možností v **Send the secret** nebo **Signing algorithm**, případně přejděte z tajného klíče na privátní klíč nebo naopak.

### „Re-enter it“ při ukládání úpravy

Změnilo se **Token URL** nebo **Assertion audience**, proto se uložený tajný nebo privátní klíč na nový cíl nepošle, dokud ho znovu nezadáte.

---

## Další kroky

- **[OAuth 2.0](https://docs.getbifrost.ai/mcp/auth/oauth)**: sdílené OAuth s přihlášením administrátora, pro servery, které vyžadují autorizaci od člověka.
- **[Token Exchange](https://docs.getbifrost.ai/mcp/auth/token-exchange)**: každý volající přistupuje k serveru pod vlastní identitou.
- **[Connections, States & Lifecycles](https://docs.getbifrost.ai/mcp/connections)**: jak se sdílení klienti připojují a zotavují.

---

<sub>Přeloženo z oficiální dokumentace Bifrostu (Apache 2.0), soubor `docs/mcp/auth/client-credentials.mdx`, commit `093b91f`. Změny: překlad do češtiny, převod z MDX do Markdownu. Originál: https://docs.getbifrost.ai/mcp/auth/client-credentials</sub>
