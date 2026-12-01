<!--
zdroj: maximhq/bifrost docs/mcp/auth/aws-sigv4.mdx
upstream-commit: 093b91f34c2fb5adbe4eb377f025fe87f2985458
prelozeno: 2026-12-01
-->

# AWS SigV4

*Připojte se k MCP serverům a API, které vyžadují AWS IAM, například k Amazon Bedrock AgentCore Gateway. Bifrost podepíše každý požadavek identitou AWS, pod kterou už běží.*

## Přehled

Některé MCP servery přijímají jen požadavky podepsané přihlašovacími údaji AWS. Typickým případem je Amazon Bedrock AgentCore Gateway s příchozí autorizací přes IAM. Stejně fungují AWS MCP Server, Lambda function URL a API v API Gateway s autorizací přes IAM. Pro ně je typ ověřování **AWS SigV4** (`aws_sigv4`): Bifrost podepíše každý požadavek pomocí [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html) a použije identitu AWS prostředí, ve kterém běží.

- **Žádné klíče k uložení.** Bifrost používá stejné přihlašovací údaje AWS jako kterékoli AWS SDK v daném prostředí: EKS Pod Identity, IAM role pro servisní účty (IRSA), instance profile EC2 nebo `AWS_ACCESS_KEY_ID` a `AWS_SECRET_ACCESS_KEY` ve svém prostředí. U serveru se neukládá nic tajného.
- **Role v jiném účtu.** Bifrost může nejdřív převzít roli IAM, když je server v jiném účtu AWS. Pokud to trust policy role vyžaduje, použije i external ID.
- **Podepisuje se každý požadavek.** Podpis platí pro jeden požadavek a jen několik minut, proto Bifrost podepisuje každý požadavek včetně výpisu nástrojů a volání nástrojů. Přihlašovací údaje ukládá do cache a obnovuje je před vypršením.
- **Jedna identita pro všechny volající.** Stejně jako u [Headers](https://docs.getbifrost.ai/mcp/auth/headers) nebo [OAuth 2.0](https://docs.getbifrost.ai/mcp/auth/oauth) vidí server stejnou identitu bez ohledu na to, kdo nástroj volá.

---

## Předpoklady

- **Identita AWS tam, kde Bifrost běží.** Na EKS Pod Identity nebo IRSA, na EC2 nebo ECS role instance nebo úlohy, jinde přihlašovací údaje AWS v prostředí Bifrostu.
- **Oprávnění volat server.** Identita, případně role, kterou Bifrost převezme, potřebuje akci IAM, kterou server kontroluje. U AgentCore Gateway je to `bedrock-agentcore:InvokeGateway`:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": "bedrock-agentcore:InvokeGateway",
        "Resource": "arn:aws:bedrock-agentcore:us-east-1:123456789012:gateway/my-gateway-id"
      }
    ]
  }
  ```

- **Pro roli v jiném účtu:** trust policy role musí identitě Bifrostu dovolit roli převzít a identita Bifrostu potřebuje k této roli `sts:AssumeRole`.
- **Server je dostupný přes HTTP nebo SSE, nebo jde o [OpenAPI server](https://docs.getbifrost.ai/mcp/openapi-servers).** Servery STDIO tento typ ověřování použít nemohou.
- **Přihlášený administrátor.** Vytvořit server s AWS SigV4 nebo změnit jeho nastavení podepisování může jen administrátor přihlášený do Bifrostu, protože požadavky odcházejí pod vlastní identitou AWS Bifrostu. Když je ověřování dashboardu vypnuté, deklarujte server místo toho v `config.json`.

---

## Výběr služby

Služba je název, vůči kterému server podpis ověřuje. Musí odpovídat službě AWS na adrese URL, kterou zadáte.

| Služba | URL serveru | Akce IAM | Dokumentace AWS |
|---|---|---|---|
| `bedrock-agentcore` (výchozí) | AgentCore Gateway: `https://<gateway-id>.gateway.bedrock-agentcore.<region>.amazonaws.com/mcp` | `bedrock-agentcore:InvokeGateway` | [Gateway inbound authorization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-inbound-auth.html) |
| `aws-mcp` | AWS MCP Server: `https://aws-mcp.<region>.api.aws/mcp` | `aws-mcp:InvokeMcp` a akce samotných nástrojů | [Setting up the AWS MCP Server](https://docs.aws.amazon.com/aws-mcp/latest/userguide/getting-started-aws-mcp-server.html) |
| `lambda` | Lambda function URL s typem ověřování `AWS_IAM`: `https://<url-id>.lambda-url.<region>.on.aws/` | `lambda:InvokeFunctionUrl` a `lambda:InvokeFunction` | [Lambda function URL access](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html) |
| `execute-api` | API v API Gateway s autorizací přes IAM: `https://<api-id>.execute-api.<region>.amazonaws.com/<stage>`, obvykle jako [OpenAPI server](https://docs.getbifrost.ai/mcp/openapi-servers) | `execute-api:Invoke` | [Control access for invoking an API](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-control-access-using-iam-policies-to-invoke-api.html) |

Bifrost podepisuje jen pro tyto služby, takže záznam serveru nemůže podepisovat požadavky na žádné jiné API AWS.

> [!WARNING]
> Nástroje AWS MCP Serveru volají další API AWS pod identitou, která požadavek podepsala. Omezte identitu nebo roli Bifrostu na akce, které tyto nástroje potřebují, a omezte, které nástroje server zpřístupní.

---

## Nastavení

### Webové rozhraní

1. Otevřete **MCP Registry** a klikněte na **New MCP Server**.
2. Zadejte název a URL serveru a jako **Authentication type** zvolte **AWS IAM (SigV4)**.
3. V části **AWS SigV4 Signing** zadejte **Region**, například `us-east-1` nebo `us-gov-west-1`.
4. Zvolte **Service**. Pro AgentCore Gateway ponechte `bedrock-agentcore`.
5. Pokud chcete podepisovat jako role v jiném účtu, zadejte její **Role ARN**. Pak vyplňte **External ID**, pokud ho trust policy role vyžaduje, a **Session name**, pokud chcete v CloudTrailu konkrétní název.
6. Klikněte na **Create**.

![Nastavení AWS SigV4 ve formuláři New MCP Server](https://raw.githubusercontent.com/maximhq/bifrost/093b91f34c2fb5adbe4eb377f025fe87f2985458/docs/media/ui-mcp-aws-sigv4.png)

Nastavení podepisování později změníte tak, že u serveru otevřete panel **Edit** a přejdete na záložku **Authentication**.

### config.json

AgentCore Gateway podepsaná vlastní identitou Bifrostu:

```json
{
  "mcp": {
    "client_configs": [
      {
        "name": "agentcore",
        "connection_type": "http",
        "connection_string": "https://my-gateway-id.gateway.bedrock-agentcore.us-east-1.amazonaws.com/mcp",
        "auth_type": "aws_sigv4",
        "tools_to_execute": ["*"],
        "aws_sigv4": {
          "region": "us-east-1"
        }
      }
    ]
  }
}
```

Stejná brána v jiném účtu, přes roli:

```json
{
  "mcp": {
    "client_configs": [
      {
        "name": "agentcore",
        "connection_type": "http",
        "connection_string": "https://my-gateway-id.gateway.bedrock-agentcore.us-gov-west-1.amazonaws.com/mcp",
        "auth_type": "aws_sigv4",
        "tools_to_execute": ["*"],
        "aws_sigv4": {
          "region": "us-gov-west-1",
          "service": "bedrock-agentcore",
          "role_arn": "arn:aws-us-gov:iam::123456789012:role/agentcore-invoke",
          "external_id": "env.AGENTCORE_EXTERNAL_ID"
        }
      }
    ]
  }
}
```

### Helm

```yaml
bifrost:
  mcp:
    enabled: true
    clientConfigs:
      - name: "agentcore"
        connectionType: "http"
        httpConfig:
          url: "https://my-gateway-id.gateway.bedrock-agentcore.us-east-1.amazonaws.com/mcp"
        authType: "aws_sigv4"
        toolsToExecute: ["*"]
        awsSigV4:
          region: "us-east-1"
          # roleArn: "arn:aws:iam::123456789012:role/agentcore-invoke"
          # externalId: "env.AGENTCORE_EXTERNAL_ID"
```

S EKS Pod Identity přiřaďte roli IAM k servisnímu účtu, pod kterým běží pody Bifrostu. Bifrost si přihlašovací údaje z podu převezme bez dalšího nastavení.

| Pole | Povinné | Popis |
|---|---|---|
| `aws_sigv4.region` | Ano | Region AWS, pro který se požadavky podepisují, například `us-east-1` nebo `us-gov-west-1`. Musí to být region serveru. Podporuje odkazy `env.` a `vault.`. |
| `aws_sigv4.service` | Ne | `bedrock-agentcore` (výchozí), `aws-mcp`, `lambda` nebo `execute-api`. Viz [Výběr služby](#výběr-služby). |
| `aws_sigv4.role_arn` | Ne | Role IAM, kterou Bifrost převezme před podepsáním. Když chybí, Bifrost podepisuje vlastní identitou. Podporuje odkazy `env.` a `vault.`. |
| `aws_sigv4.external_id` | Ne | External ID, které vyžaduje trust policy role. Vyžaduje `role_arn`. Podporuje odkazy `env.` a `vault.`. |
| `aws_sigv4.session_name` | Ne | Název relace role, který se zobrazí v CloudTrailu: 2 až 64 písmen, číslic nebo znaků `+=,.@_-`. Výchozí hodnota je `bifrost-session`. Vyžaduje `role_arn`. Podporuje odkazy `env.` a `vault.`. |

External ID se při zobrazení serveru ukazuje vždy maskované. Maskované jsou i ostatní hodnoty zadané jako odkazy `env.` nebo `vault.`. Hodnoty zadané přímo se zobrazují tak, jak jste je zadali.

### Hlavičky u serveru s AWS SigV4

Dál můžete přidat statické hlavičky a v **Allowed extra headers** povolit volajícím přeposílat hlavičky. `Authorization` a žádná hlavička začínající na `X-Amz-` nesmí být v žádném z obou seznamů, protože je nastavuje podpis.

---

## Jak podepisování funguje

**Přihlašovací údaje.** Bifrost vyhledá své přihlašovací údaje AWS při prvním použití serveru, ve stejném pořadí jako AWS SDK. S rolí ji pak převezme přes AWS STS v nastaveném regionu. Obojí ukládá do cache a obnovuje krátce před vypršením, takže požadavky na AWS nečekají.

**Každý požadavek** se podepíše pro nastavený region a službu, až když jsou nastavené všechny ostatní hlavičky. Podpis pokrývá metodu, URL, tělo a hlavičky, které požadavek identifikují, takže ho nelze znovu použít pro jiný požadavek ani jiného hostitele. Bifrost nenásleduje přesměrování ze serveru, protože podpis platí jen pro původního hostitele.

**Když server požadavek odmítne**, například proto, že roli chybí oprávnění, stav serveru ukáže důvod od AWS. U připojení pro jednotlivá volání Bifrost obnoví přihlašovací údaje a zkusí to ještě jednou, než chybu ohlásí. Role, které se právě změnila oprávnění, se tak zotaví bez úprav.

### OpenAPI servery

U [OpenAPI serveru](https://docs.getbifrost.ai/mcp/openapi-servers) se podepisují požadavky, které Bifrost posílá do API. Samotný dokument OpenAPI, pokud zadáte URL specifikace, se stahuje bez podpisu, takže identita AWS Bifrostu jde jen do API. Odmítnutí od API se vrátí modelu jako výsledek nástroje, stejně jako jakákoli jiná chyba API.

---

## Řešení potíží

### „the MCP server refused the signed request“

Server podpis zkontroloval a odmítl ho. Důvod od AWS následuje ve zprávě. Časté příčiny:

- **Not authorized to perform the action.** Identitě nebo roli chybí oprávnění IAM z části [Výběr služby](#výběr-služby), nebo prostředek v politice neodpovídá serveru.
- **Chybný rozsah přihlašovacích údajů.** Region nebo služba neodpovídá serveru. Zkontrolujte, že region je ten z URL serveru a služba odpovídá tabulce výše.
- **Podpis vypršel.** Hodiny na hostiteli Bifrostu se odchylují o víc než pět minut. Synchronizujte je přes NTP.

### „could not get AWS credentials“

Bifrost nezískal přihlašovací údaje. Bez role zkontrolujte, že je prostředí poskytuje: přiřazení Pod Identity nebo anotaci IRSA u servisního účtu, instance profile nebo proměnné prostředí. S rolí obsahuje zpráva důvod, který uvedla AWS STS. Obvykle identita Bifrostu nesmí roli převzít nebo external ID neodpovídá trust policy role.

### „does not resolve to an AWS region“

Region je odkaz `env.` nebo `vault.`, jehož hodnota chybí nebo není regionem. Nastavte proměnnou nebo tajemství a uložte znovu.

### Hlavička „is set by the SigV4 signer“

Statická hlavička nebo povolená dodatečná hlavička je `Authorization` nebo začíná na `X-Amz-`. Odeberte ji, poskytuje ji podpis.

---

## Další kroky

- **[OpenAPI Servers](https://docs.getbifrost.ai/mcp/openapi-servers)**: z API v API Gateway udělejte nástroje MCP podepsané přes AWS SigV4.
- **[OAuth Client Credentials](./client-credentials.md)**: servery pro komunikaci mezi stroji, které místo toho vydávají tokeny OAuth.
- **[Connections, States & Lifecycles](https://docs.getbifrost.ai/mcp/connections)**: jak se sdílení klienti připojují a zotavují.

---

<sub>Přeloženo z oficiální dokumentace Bifrostu (Apache 2.0), soubor `docs/mcp/auth/aws-sigv4.mdx`, commit `093b91f`. Změny: překlad do češtiny, převod z MDX do Markdownu. Originál: https://docs.getbifrost.ai/mcp/auth/aws-sigv4</sub>
