# MeengDev.Sdk (.NET)

SDK do Meeng.dev para .NET 8 ou mais novo (C#): e-mails, domínios, contatos, listas de contatos, campanhas, analytics e webhooks. Sem dependências; o JSON é gerado em tempo de compilação, então o pacote funciona com trimming e AOT.

Gerado pelo `sdk/generator` a partir do contrato da API do Meeng.dev (versão 1.0.0); não edite à mão.

## Começando

```csharp
using Meeng;

var meeng = new MeengClient("mg_123");

var sent = await meeng.Emails.SendAsync(new EmailsSendParams
{
    From = "contato@acme.com.br",
    To = ["ana@example.com"],
    Subject = "Olá",
    Html = "<p>Olá!</p>",
});
Console.WriteLine(sent.EmailId);
```

Uma recusa da API lança `MeengException` (`Status`, `Code`, como `NOT_UNIQUE` ou `FORBIDDEN`, `ApiMessage` e `RetryAfter`). O cliente pode ser compartilhado entre threads.

`new MeengClient()` lê a chave de `MEENG_API_KEY` e o endereço do app de `MEENG_BASE_URL`. `MeengClientOptions.BaseUrl` aponta para outro app (instalação própria), sem `/api/v1`; o endereço precisa ser https, e http só vale para `localhost`, `127.0.0.0/8` e `::1`, para a chave nunca viajar em texto puro. `HttpClient`, `Handler` e `Timeout` trocam o transporte e o prazo (o cliente padrão não segue redirecionamentos).

## Recursos

### `meeng.Emails`

- `SendAsync`: envia um e-mail, agora ou em `scheduledAt`.
- `BatchAsync`: envia até 100 e-mails numa requisição.
- `GetAsync`: lê um e-mail com os seus eventos.
- `ListAsync`: lista e-mails, do mais novo ao mais velho, com período e domínio opcionais.
- `UpdateAsync`: reagenda um e-mail que ainda não saiu.
- `CancelAsync`: cancela um e-mail agendado.

### `meeng.ReceivedEmails`

- `ListAsync`: lista os e-mails recebidos nos domínios que recebem, do mais novo ao mais velho.
- `GetAsync`: lê um e-mail recebido com o texto, o HTML e os cabeçalhos.

### `meeng.Domains`

- `ListAsync`: lista os domínios de envio do time.
- `CreateAsync`: adiciona um domínio de envio e devolve os registros DNS a publicar.
- `VerifyAsync`: pede para conferir de novo os registros DNS do domínio.
- `GetAsync`: lê um domínio com os seus registros DNS.
- `DmarcAsync`: lê o que os relatórios DMARC dizem de um domínio nos últimos dias, com o endereço a acrescentar ao `rua`.
- `DeleteAsync`: remove um domínio.

### `meeng.Contacts`

- `CreateAsync`: adiciona um contato a uma lista de contatos.
- `ListAsync`: lista os contatos de uma lista, com filtro opcional por e-mail ou id.
- `GetAsync`: lê um contato.
- `UpdateAsync`: muda só os campos enviados de um contato.
- `UpsertAsync`: cria o contato, ou o substitui quando ele já existe.
- `DeleteAsync`: remove um contato.
- `BulkCreateAsync`: adiciona vários contatos a uma lista numa requisição.
- `BulkDeleteAsync`: remove vários contatos de uma lista numa requisição.

### `meeng.ContactBooks`

- `ListAsync`: lista as listas de contatos do time.
- `CreateAsync`: cria uma lista de contatos.
- `GetAsync`: lê uma lista de contatos.
- `UpdateAsync`: muda só os campos enviados de uma lista de contatos.
- `DeleteAsync`: remove uma lista de contatos e os seus contatos.

### `meeng.Campaigns`

- `CreateAsync`: cria uma campanha, e a envia agora quando `sendNow` é verdadeiro.
- `ListAsync`: lista campanhas, com filtro opcional por status ou texto.
- `GetAsync`: lê uma campanha com os seus contadores.
- `DeleteAsync`: remove uma campanha.
- `ScheduleAsync`: agenda uma campanha, ou a envia agora quando não há horário.
- `PauseAsync`: pausa uma campanha em andamento ou agendada.
- `ResumeAsync`: retoma uma campanha pausada.

### `meeng.Analytics`

- `EmailTimeSeriesAsync`: conta e-mails por dia nos últimos 7 ou 30 dias.
- `ReputationMetricsAsync`: lê as taxas de rejeição e de reclamação da reputação de envio.
- `SendingHealthAsync`: diz se os endereços e os domínios de envio da plataforma estão em lista de bloqueio ou recusados pela reputação.

Os parâmetros de caminho são `string`; os filtros de listagem são o `<Recurso><Método>Query` (uma lista em `DomainId` vira um `domainId` por valor). `Emails.SendAsync` e `Emails.BatchAsync` aceitam `new RequestOptions { IdempotencyKey = "pedido-1" }`: a mesma chave com o mesmo corpo devolve o primeiro resultado. Os destinatários são `IReadOnlyList<string>`; a API aceita uma string solta, e o SDK a lê como lista de um item.

## Arquivos: use links, não anexos

O Meeng.dev não anexa, não guarda e não repassa arquivos, e por isso nenhum SDK tem o campo `attachments`. Hospede o arquivo onde preferir (seu armazenamento, um link assinado com prazo) e ponha o link no corpo do e-mail:

```html
<p>Sua fatura está pronta: <a href="https://exemplo.com.br/faturas/1042?token=...">baixar a fatura (PDF)</a></p>
```

Se um pedido chegar à API com `attachments` e itens, ela responde `400` (`ZodError`) com a mensagem `Attachments are not supported. Include links to your files in the email body.`; uma lista vazia passa. Para um documento sensível, use um link que expira.

## Configuração

A API do Meeng.dev fica em `https://meeng.dev/api`. O cliente recebe o endereço do app, `https://meeng.dev` (o padrão), e acrescenta `/api/v1` a cada chamada. Crie uma chave em [Configurações > Chaves](https://meeng.dev/configuracoes/chaves); ela tem a forma `mg_<id>_<segredo>`.

- A chave vem do argumento ou de `MEENG_API_KEY`; o endereço, do argumento ou de `MEENG_BASE_URL`.
- Só `https` é aceito. `http` vale para `localhost`, `127.0.0.0/8` e `::1` (um servidor local), para a chave nunca viajar em texto puro. Nenhum cliente segue redirecionamento.

```csharp
var meeng = new MeengClient("mg_...", new MeengClientOptions
{
    BaseUrl = "https://meeng.dev",
    Timeout = TimeSpan.FromSeconds(10),
    MaxRetries = 3,
    RetryDelay = TimeSpan.FromSeconds(1),
});
```

## Exemplos

A pasta [`examples/`](examples) tem programas que rodam: enviar um e-mail, enviar em lote, agendar (remarcar e cancelar), adicionar um domínio (com os registros DNS) e verificar um webhook.

| Exemplo | Arquivo | Rode com |
|---|---|---|
| Enviar um e-mail | `examples/SendEmail.cs` | `dotnet run --project examples -- send-email` |
| Enviar em lote | `examples/SendBatch.cs` | `dotnet run --project examples -- send-batch` |
| Agendar, remarcar e cancelar | `examples/ScheduleEmail.cs` | `dotnet run --project examples -- schedule-email` |
| Adicionar um domínio | `examples/AddDomain.cs` | `dotnet run --project examples -- add-domain` |
| Verificar um webhook | `examples/VerifyWebhook.cs` | `dotnet run --project examples -- verify-webhook` |

Todos leem `MEENG_API_KEY` e, se quiser apontar para outro app, `MEENG_BASE_URL`; o de webhook roda sem chave, com uma requisição montada no próprio programa.

## Paginação

As listagens de e-mails, contatos e campanhas são paginadas por `page` (a partir de 1) e, nas duas primeiras, `limit`. `emails.list` devolve `count`, o total de e-mails; `campaigns.list` devolve `totalPage`, o total de páginas; `contacts.list` devolve a lista sem total, e a última página é a que vem com menos de `limit` contatos.

```csharp
var todos = new List<EmailsListItem>();
for (var page = 1; ; page++)
{
    var lista = await meeng.Emails.ListAsync(new EmailsListQuery { Page = page, Limit = 100 });
    todos.AddRange(lista.Data);
    if (todos.Count >= lista.Count || lista.Data.Count == 0)
    {
        break;
    }
}
```

## Erros

Uma recusa da API lança `MeengException`, com `Status`, `Code`, `ApiMessage` e `RetryAfter`:

```csharp
try
{
    await meeng.Emails.GetAsync("em_123");
}
catch (MeengException erro) when (erro.Code == "NOT_FOUND")
{
    // o e-mail não existe, ou é de outro time
}
```

Os códigos que a API devolve: `UNAUTHORIZED` (sem chave), `FORBIDDEN` (chave inválida ou sem permissão), `NOT_FOUND`, `NOT_UNIQUE` (a mesma chave de idempotência com outro corpo, ou ainda em andamento), `RATE_LIMITED`, `BAD_REQUEST`, `METHOD_NOT_ALLOWED`, `NOT_IMPLEMENTED` e `INTERNAL_SERVER_ERROR`. Uma validação recusada vira o código `ZodError`, e a mensagem é a primeira falha (`from: Required`).

## Tentativas automáticas

O cliente repete sozinho a chamada que pode ser repetida, até `MaxRetries` vezes depois da primeira tentativa (2 por padrão; 0 envia cada chamada uma vez só):

| Resposta | Repete? |
|---|---|
| 429 (limite de requisições por segundo) | Sempre: a chamada não foi processada, então qualquer uma pode ser repetida. |
| 500, 502, 503, 504 ou falha de conexão | Só quando repetir não faz o trabalho duas vezes: uma leitura (`GET`), um `PUT`, um `DELETE`, ou uma chamada com chave de idempotência. Um envio sem chave não é repetido. |
| 409 e qualquer outra recusa | Nunca. |

A primeira repetição espera `RetryDelay` (500 ms por padrão), cada uma seguinte espera o dobro, até 30 segundos, e o `Retry-After` que a API devolve vale no lugar dessa espera. Esgotadas as tentativas, a última resposta é o erro.

## Webhooks

```csharp
var webhooks = meeng.Webhooks("whsec_xxx");

// O corpo cru, antes de interpretá-lo.
var evento = webhooks.ConstructEvent(corpo, Request.Headers);

if (evento is EmailWebhookEvent email)
{
    Console.WriteLine(string.Join(",", email.Data.To));
}
```

`Verify(corpo, cabecalhos)` só confere a assinatura e devolve `true` ou `false`. `ConstructEvent` confere e devolve o evento, ou lança `WebhookVerificationException` com um `Code`: `MISSING_SIGNATURE`, `MISSING_TIMESTAMP`, `INVALID_SIGNATURE_FORMAT`, `INVALID_TIMESTAMP`, `TIMESTAMP_OUT_OF_RANGE`, `SIGNATURE_MISMATCH` ou `INVALID_JSON`.

A assinatura é `v1=` mais o HMAC-SHA256, em hexadecimal, de `{timestamp}.{corpo}` com o segredo do webhook; o timestamp vem em milissegundos. A tolerância padrão é de 5 minutos (`WebhookOptions.Tolerance`; negativa desliga a checagem; `WebhookOptions.Secret` troca o segredo de uma checagem). Os cabeçalhos são `X-Meeng-Signature`, `X-Meeng-Timestamp`, `X-Meeng-Event` e `X-Meeng-Call`.

Eventos: `contact.created`, `contact.updated`, `contact.deleted`, `domain.created`, `domain.verified`, `domain.updated`, `domain.deleted`, `email.queued`, `email.sent`, `email.delivery_delayed`, `email.delivered`, `email.rejected`, `email.rendering_failure`, `email.complained`, `email.cancelled`, `email.bounced`, `email.clicked`, `email.failed`, `email.opened`, `email.received`, `email.suppressed`, `webhook.test`. Um tipo que o SDK não conhece vira `UnknownWebhookEvent`.

## Desenvolvimento

```sh
dotnet test --nologo
dotnet build examples
```

O `./check.sh` da raiz do repositório sobe uma API de mentira gerada do contrato (`go run ./cmd/fakeapi`), que recusa o que o contrato não permite, e roda contra ela o teste de contrato (cada método do SDK é chamado, e nenhuma operação pode ficar de fora) e os exemplos.
