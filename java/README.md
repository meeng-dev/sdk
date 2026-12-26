# dev.meeng:sdk (Java)

SDK do Meeng.dev para Java 11 ou mais novo: e-mails, domínios, contatos, listas de contatos, campanhas, analytics e webhooks. Sem dependências em tempo de execução (usa o `java.net.http` do JDK e um leitor de JSON próprio).

Gerado pelo `sdk/generator` a partir do contrato da API do Meeng.dev (versão 1.0.0); não edite à mão.

## Começando

```java
import dev.meeng.*;
import java.util.List;

Meeng meeng = new Meeng("mg_123");

EmailsSendResponse sent = meeng.emails().send(
    EmailsService.SendParams.builder()
        .from("contato@acme.com.br")
        .to(List.of("ana@example.com"))
        .subject("Olá")
        .html("<p>Olá!</p>")
        .build());
System.out.println(sent.getEmailId());
```

Uma recusa da API lança `MeengException` (`getStatus()`, `getCode()`, como `NOT_UNIQUE` ou `FORBIDDEN`, `getApiMessage()` e `getRetryAfter()`); uma falha de rede, `UncheckedIOException`. O cliente pode ser compartilhado entre threads.

`new Meeng()` lê a chave de `MEENG_API_KEY` e o endereço do app de `MEENG_BASE_URL`. `Meeng.builder(chave).baseUrl(...)` aponta para outro app (instalação própria), sem `/api/v1`; o endereço precisa ser https, e http só vale para `localhost`, `127.0.0.0/8` e `::1`, para a chave nunca viajar em texto puro. `timeout(...)` e `transport(...)` trocam o prazo e o transporte HTTP (o padrão não segue redirecionamentos).

## Recursos

### `meeng.emails()`

- `send`: envia um e-mail, agora ou em `scheduledAt`.
- `batch`: envia até 100 e-mails numa requisição.
- `get`: lê um e-mail com os seus eventos.
- `list`: lista e-mails, do mais novo ao mais velho, com período e domínio opcionais.
- `update`: reagenda um e-mail que ainda não saiu.
- `cancel`: cancela um e-mail agendado.

### `meeng.receivedEmails()`

- `list`: lista os e-mails recebidos nos domínios que recebem, do mais novo ao mais velho.
- `get`: lê um e-mail recebido com o texto, o HTML e os cabeçalhos.

### `meeng.domains()`

- `list`: lista os domínios de envio do time.
- `create`: adiciona um domínio de envio e devolve os registros DNS a publicar.
- `verify`: pede para conferir de novo os registros DNS do domínio.
- `get`: lê um domínio com os seus registros DNS.
- `dmarc`: lê o que os relatórios DMARC dizem de um domínio nos últimos dias, com o endereço a acrescentar ao `rua`.
- `delete`: remove um domínio.

### `meeng.contacts()`

- `create`: adiciona um contato a uma lista de contatos.
- `list`: lista os contatos de uma lista, com filtro opcional por e-mail ou id.
- `get`: lê um contato.
- `update`: muda só os campos enviados de um contato.
- `upsert`: cria o contato, ou o substitui quando ele já existe.
- `delete`: remove um contato.
- `bulkCreate`: adiciona vários contatos a uma lista numa requisição.
- `bulkDelete`: remove vários contatos de uma lista numa requisição.

### `meeng.contactBooks()`

- `list`: lista as listas de contatos do time.
- `create`: cria uma lista de contatos.
- `get`: lê uma lista de contatos.
- `update`: muda só os campos enviados de uma lista de contatos.
- `delete`: remove uma lista de contatos e os seus contatos.

### `meeng.campaigns()`

- `create`: cria uma campanha, e a envia agora quando `sendNow` é verdadeiro.
- `list`: lista campanhas, com filtro opcional por status ou texto.
- `get`: lê uma campanha com os seus contadores.
- `delete`: remove uma campanha.
- `schedule`: agenda uma campanha, ou a envia agora quando não há horário.
- `pause`: pausa uma campanha em andamento ou agendada.
- `resume`: retoma uma campanha pausada.

### `meeng.analytics()`

- `emailTimeSeries`: conta e-mails por dia nos últimos 7 ou 30 dias.
- `reputationMetrics`: lê as taxas de rejeição e de reclamação da reputação de envio.
- `sendingHealth`: diz se os endereços e os domínios de envio da plataforma estão em lista de bloqueio ou recusados pela reputação.

Os parâmetros de caminho são `String`; os filtros de listagem são o `ListParams` do serviço (uma lista em `domainId` vira um `domainId` por valor). `emails().send` e `emails().batch` aceitam `RequestOptions.builder().idempotencyKey("pedido-1").build()`: a mesma chave com o mesmo corpo devolve o primeiro resultado. Os destinatários são `List<String>`; a API aceita uma string solta, e o SDK a lê como lista de um item.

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

```java
Meeng meeng = Meeng.builder("mg_...")
    .baseUrl("https://meeng.dev")
    .timeout(Duration.ofSeconds(10))
    .maxRetries(3)
    .retryDelay(Duration.ofSeconds(1))
    .build();
```

## Exemplos

A pasta [`examples/`](examples) tem programas que rodam: enviar um e-mail, enviar em lote, agendar (remarcar e cancelar), adicionar um domínio (com os registros DNS) e verificar um webhook.

| Exemplo | Arquivo | Rode com |
|---|---|---|
| Enviar um e-mail | `examples/SendEmail.java` | `java -cp target/classes examples/SendEmail.java` |
| Enviar em lote | `examples/SendBatch.java` | `java -cp target/classes examples/SendBatch.java` |
| Agendar, remarcar e cancelar | `examples/ScheduleEmail.java` | `java -cp target/classes examples/ScheduleEmail.java` |
| Adicionar um domínio | `examples/AddDomain.java` | `java -cp target/classes examples/AddDomain.java` |
| Verificar um webhook | `examples/VerifyWebhook.java` | `java -cp target/classes examples/VerifyWebhook.java` |

Compile antes com `mvn -q package -DskipTests`.

Todos leem `MEENG_API_KEY` e, se quiser apontar para outro app, `MEENG_BASE_URL`; o de webhook roda sem chave, com uma requisição montada no próprio programa.

## Paginação

As listagens de e-mails, contatos e campanhas são paginadas por `page` (a partir de 1) e, nas duas primeiras, `limit`. `emails.list` devolve `count`, o total de e-mails; `campaigns.list` devolve `totalPage`, o total de páginas; `contacts.list` devolve a lista sem total, e a última página é a que vem com menos de `limit` contatos.

```java
List<EmailsListItem> todos = new ArrayList<>();
for (int page = 1; ; page++) {
    EmailsListResponse lista = meeng.emails().list(EmailsService.ListParams.builder().page(page).limit(100).build());
    todos.addAll(lista.getData());
    if (todos.size() >= lista.getCount() || lista.getData().isEmpty()) {
        break;
    }
}
```

## Erros

Uma recusa da API lança `MeengException`, com `getStatus()`, `getCode()`, `getRetryAfter()` e a mensagem. Uma falha de rede lança `UncheckedIOException`:

```java
try {
    meeng.emails().get("em_123");
} catch (MeengException erro) {
    if (erro.getCode().equals("NOT_FOUND")) {
        // o e-mail não existe, ou é de outro time
    }
}
```

Os códigos que a API devolve: `UNAUTHORIZED` (sem chave), `FORBIDDEN` (chave inválida ou sem permissão), `NOT_FOUND`, `NOT_UNIQUE` (a mesma chave de idempotência com outro corpo, ou ainda em andamento), `RATE_LIMITED`, `BAD_REQUEST`, `METHOD_NOT_ALLOWED`, `NOT_IMPLEMENTED` e `INTERNAL_SERVER_ERROR`. Uma validação recusada vira o código `ZodError`, e a mensagem é a primeira falha (`from: Required`).

## Tentativas automáticas

O cliente repete sozinho a chamada que pode ser repetida, até `maxRetries` vezes depois da primeira tentativa (2 por padrão; 0 envia cada chamada uma vez só):

| Resposta | Repete? |
|---|---|
| 429 (limite de requisições por segundo) | Sempre: a chamada não foi processada, então qualquer uma pode ser repetida. |
| 500, 502, 503, 504 ou falha de conexão | Só quando repetir não faz o trabalho duas vezes: uma leitura (`GET`), um `PUT`, um `DELETE`, ou uma chamada com chave de idempotência. Um envio sem chave não é repetido. |
| 409 e qualquer outra recusa | Nunca. |

A primeira repetição espera `retryDelay` (500 ms por padrão), cada uma seguinte espera o dobro, até 30 segundos, e o `Retry-After` que a API devolve vale no lugar dessa espera. Esgotadas as tentativas, a última resposta é o erro.

## Webhooks

```java
Webhooks webhooks = meeng.webhooks("whsec_xxx");

// O corpo cru, antes de interpretá-lo.
WebhookEvent event = webhooks.constructEvent(body, headers);

if (event instanceof EmailWebhookEvent) {
    System.out.println(((EmailWebhookEvent) event).getData().getTo());
}
```

`verify(body, headers)` só confere a assinatura e devolve `true` ou `false`. `constructEvent` confere e devolve o evento, ou lança `WebhookVerificationException` com um `getCode()`: `MISSING_SIGNATURE`, `MISSING_TIMESTAMP`, `INVALID_SIGNATURE_FORMAT`, `INVALID_TIMESTAMP`, `TIMESTAMP_OUT_OF_RANGE`, `SIGNATURE_MISMATCH` ou `INVALID_JSON`.

A assinatura é `v1=` mais o HMAC-SHA256, em hexadecimal, de `{timestamp}.{corpo}` com o segredo do webhook; o timestamp vem em milissegundos. A tolerância padrão é de 5 minutos (`Webhooks.Options.defaults().tolerance(...)`; negativa desliga a checagem; `.secret(...)` troca o segredo de uma checagem). Os cabeçalhos são `X-Meeng-Signature`, `X-Meeng-Timestamp`, `X-Meeng-Event` e `X-Meeng-Call`.

Eventos: `contact.created`, `contact.updated`, `contact.deleted`, `domain.created`, `domain.verified`, `domain.updated`, `domain.deleted`, `email.queued`, `email.sent`, `email.delivery_delayed`, `email.delivered`, `email.rejected`, `email.rendering_failure`, `email.complained`, `email.cancelled`, `email.bounced`, `email.clicked`, `email.failed`, `email.opened`, `email.received`, `email.suppressed`, `webhook.test`. Um tipo que o SDK não conhece vira `UnknownWebhookEvent`.

## Desenvolvimento

```sh
mvn -q -B verify
```

O `./check.sh` da raiz do repositório sobe uma API de mentira gerada do contrato (`go run ./cmd/fakeapi`), que recusa o que o contrato não permite, e roda contra ela o teste de contrato (cada método do SDK é chamado, e nenhuma operação pode ficar de fora) e os exemplos.
