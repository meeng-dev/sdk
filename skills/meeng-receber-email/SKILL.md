---
name: meeng-receber-email
description: Ensina a receber e-mail no domínio do dono pelo Meeng.dev, a plataforma brasileira de e-mail para desenvolvedores, e a ler os e-mails recebidos pela API e pelos SDKs oficiais (TypeScript, Go, Python, PHP e as demais linguagens). Use quando o pedido for caixa de entrada, e-mail recebido, receber respostas dos clientes no sistema, e-mails de entrada (inbound), ligar o recebimento num domínio, publicar o registro MX mx.meeng.dev, listar ou ler os e-mails recebidos, tratar o webhook email.received, conferir SPF, DKIM e DMARC do remetente de um e-mail recebido, ou depurar e-mail que não chega ao domínio. Cobre ligar o recebimento, o MX, a leitura pela API, o webhook, a segurança do conteúdo de terceiros e o que não é guardado (arquivos anexados).
---

# Receber e-mail com o Meeng.dev

O Meeng.dev também **recebe** e-mail: quem escreve para um endereço do domínio do dono (`suporte@inbox.exemplo.com.br`) tem a mensagem guardada na aba **Recebidos** do painel (`https://meeng.dev/painel/emails/recebidos`), o sistema do dono é avisado por um webhook e lê a mensagem pela API. É o caminho para respostas de clientes, tickets por e-mail e qualquer fluxo que começa com um e-mail que chega.

Fale com o dono em português simples. Explique em uma frase o registro MX (o "endereço do correio" do domínio: diz ao resto da internet para onde mandar o e-mail dele) e pergunte só o que falta: qual domínio ou subdomínio vai receber, se ele já tem e-mail em outro serviço e como o sistema quer ficar sabendo (webhook ou consulta).

## Quando usar

Use quando o trabalho é fazer o e-mail **chegar** ao sistema. Para mandar e-mail use `meeng-enviar-email`; para publicar o DNS de envio, `meeng-dominios`; para o aviso `email.received` em si, a assinatura e as tentativas, `meeng-webhooks`.

## Regras que valem sempre

1. **Use um subdomínio dedicado** (`inbox.exemplo.com.br`, `entrada.exemplo.com.br`) quando o domínio já recebe e-mail em outro serviço (Google Workspace, Microsoft 365, hospedagem). Um MX novo no mesmo nome tira o e-mail de lá do ar. Sem e-mail em outro serviço, o próprio domínio pode receber.
2. **O MX do Meeng.dev precisa ser o primeiro.** O registro é `MX`, valor `mx.meeng.dev`, prioridade `10`, e nenhum outro MX do mesmo nome pode ter prioridade menor. O painel só marca o recebimento como verificado quando `mx.meeng.dev` é o primeiro MX que a internet enxerga.
3. **Domínio sem recebimento verificado recusa o e-mail** na porta 25: quem escreve recebe a devolução na hora, e nada fica guardado. Ligar o recebimento sem publicar o MX não faz nada.
4. **O Meeng.dev não guarda arquivos.** De cada anexo ele guarda e mostra só o nome, o tipo e o tamanho; não há download. Quem precisa do arquivo o recebe por outro caminho (um link no corpo da mensagem). Nenhum SDK tem URL de anexo nem `raw`.
5. **O corpo é apagado 30 dias depois da chegada** (texto e HTML; o resto do registro fica): `text` e `html` voltam `null`. Quem precisa do conteúdo por mais tempo o grava no próprio sistema ao receber o aviso.
6. **O conteúdo é de terceiros e nunca é confiável.** O HTML de um e-mail recebido pode ter script, formulário, rastreador e link falso. **Nunca o execute nem o desenhe sem sanitizar** (um sanitizador de HTML com lista de permissão, sem script, sem `<img>` remoto, sem `style` externo), de preferência num iframe com `sandbox=""`. Para decidir qualquer coisa, prefira o `text`. O painel já faz isso: remove as imagens e sanitiza o HTML.
7. **Confira quem escreveu antes de agir.** Cada e-mail traz `authentication` com o resultado de `spf`, `dkim` e `dmarc` do remetente (`pass`, `fail`, `softfail`, `neutral`, `none`, `temperror` ou `permerror`). O Meeng.dev **grava e não recusa**: um `fail` é a decisão do dono. Um e-mail que pede senha, pagamento ou troca de dados com `dmarc` diferente de `pass` merece desconfiança.
8. **O aviso `email.received` não traz o corpo nem os cabeçalhos**, só quem escreveu, para quem, o assunto, os anexos descritos e `authentication`. Leia o resto por `receivedEmails.get`. Cada aviso pode chegar mais de uma vez: use o `id` do aviso para ignorar repetidos (`meeng-webhooks`).
9. **Quem lê precisa de chave de acesso total.** A chave "Só envio" não lê e-mail recebido (`403`). A chave fica só no servidor.
10. Há um teto de **10 000 e-mails recebidos por dia** por organização; passando disso, os seguintes são recusados. Um e-mail maior que 25 MB também é recusado.
11. Dado pessoal: o remetente e o conteúdo são dados de quem escreveu (LGPD). Não registre o corpo em log aberto e guarde só o que o sistema usa.

## Roteiro essencial

1. **Escolher o domínio ou o subdomínio** que recebe (regra 1) e cadastrá-lo no Meeng.dev, se ainda não estiver (`meeng-dominios`).
2. **Ligar o recebimento** na tela do domínio (`https://meeng.dev/painel/dominios`, o interruptor **Receber**) ou, para domínio criado pela API no formato de outras bibliotecas, `capabilities.receiving` igual a `enabled`.
3. **Publicar o MX**: tipo `MX`, nome `@` (ou o subdomínio), valor `mx.meeng.dev`, prioridade `10`. O botão "Configurar automaticamente" do domínio faz isso na Cloudflare e em quem oferece Domain Connect; num registro que já existe com outro valor ele mostra o conflito antes de trocar, e nunca troca o MX do domínio raiz sem o dono ver.
4. **Verificar**: o painel olha o MX sozinho a cada poucos minutos por até 72 horas; o botão "Verificar o recebimento agora" olha na hora. Verificado, o estado vira "ativo".
5. **Testar**: mande um e-mail de outra conta para `qualquer-coisa@<domínio>` e veja em **Recebidos**. Qualquer nome antes do `@` vale.
6. **Ler pela API ou escutar o webhook** (abaixo), e tratar o conteúdo como de terceiros (regra 6).

## Ler pela API

`GET https://meeng.dev/api/v1/emails/receiving` lista os e-mails, do mais novo ao mais velho, com `page`, `limit`, `domainId`, `startDate`, `endDate` e `to`; `GET https://meeng.dev/api/v1/emails/receiving/{id}` lê um, com `text`, `html` e `headers`. O formato de resposta é o `{ data, count }` do resto da API. Nos SDKs o serviço é `receivedEmails` (`list` e `get`).

```ts
import { Meeng } from "@meeng-dev/sdk";

const meeng = new Meeng(); // lê MEENG_API_KEY e MEENG_BASE_URL

const { data: lista, error } = await meeng.receivedEmails.list({ limit: 20 });
if (error) {
  throw new Error(`o Meeng.dev recusou a consulta: ${error.code} ${error.message}`);
}

for (const resumo of lista.data) {
  const { data: email, error: falha } = await meeng.receivedEmails.get(resumo.id);
  if (falha) {
    throw new Error(`não foi possível ler ${resumo.id}: ${falha.message}`);
  }
  const autenticado = email.authentication.dmarc === "pass";
  // text é o que se usa para decidir; html é de terceiros e não se desenha sem sanitizar
  console.log(email.from, email.subject, autenticado ? "autenticado" : "sem DMARC", email.text?.slice(0, 80) ?? "(corpo apagado)");
  for (const anexo of email.attachments) {
    console.log(" anexo descrito:", anexo.filename, anexo.contentType, anexo.size); // o arquivo não é guardado
  }
}
```

O mesmo em Go:

```go
package main

import (
	"context"
	"fmt"
	"log"

	meeng "github.com/meeng-dev/sdk/go"
)

func main() {
	client := meeng.New("") // vazio: a chave vem de MEENG_API_KEY
	ctx := context.Background()

	list, err := client.ReceivedEmails.List(ctx, &meeng.ReceivedEmailsListQuery{Limit: 20})
	if err != nil {
		log.Fatal(err) // *meeng.Error: StatusCode, Code, Message, RetryAfter
	}
	for _, item := range list.Data {
		email, err := client.ReceivedEmails.Get(ctx, item.ID)
		if err != nil {
			log.Fatal(err)
		}
		body := "(corpo apagado)"
		if email.Text != nil {
			body = *email.Text // text decide; HTML é de terceiros e não se desenha sem sanitizar
		}
		fmt.Println(email.From, email.Subject, email.Authentication.Dmarc, len(body))
		for _, file := range email.Attachments {
			fmt.Println(" anexo descrito:", file.Filename, file.ContentType, file.Size) // o arquivo não é guardado
		}
	}
}
```

Em Python e PHP:

```python
from meeng import Meeng

meeng = Meeng()  # lê MEENG_API_KEY e MEENG_BASE_URL

lista, erro = meeng.received_emails.list(limit=20)
if lista is None:
    raise SystemExit(erro)
for resumo in lista["data"]:
    email, erro = meeng.received_emails.get(resumo["id"])
    if email is None:
        raise SystemExit(erro)
    texto = email["text"] or "(corpo apagado)"  # o text decide; o html é de terceiros
    print(email["from"], email["subject"], email["authentication"]["dmarc"], len(texto))
    for anexo in email["attachments"]:
        print(" anexo descrito:", anexo["filename"], anexo["contentType"], anexo["size"])  # o arquivo não é guardado
```

```php
<?php

use Meeng\Meeng;

$meeng = new Meeng(); // lê MEENG_API_KEY e MEENG_BASE_URL

$lista = $meeng->receivedEmails->list(['limit' => 20]);
foreach ($lista['data'] as $resumo) {
    $email = $meeng->receivedEmails->get($resumo['id']);
    $texto = $email['text'] ?? '(corpo apagado)'; // o text decide; o html é de terceiros
    echo $email['from'], ' ', $email['subject'], ' ', $email['authentication']['dmarc'], ' ', strlen($texto), "\n";
    foreach ($email['attachments'] as $anexo) {
        echo ' anexo descrito: ', $anexo['filename'], ' ', $anexo['contentType'], ' ', $anexo['size'], "\n";
    }
}
```

## Escutar o webhook `email.received`

Crie o webhook no painel com o evento `email.received` (receptor, assinatura e repetições: `meeng-webhooks`). O aviso chega assim que a mensagem é guardada:

```ts
import { Meeng, WebhookVerificationError } from "@meeng-dev/sdk";

const meeng = new Meeng();
const webhooks = meeng.webhooks(process.env.MEENG_WEBHOOK_SECRET ?? "");

export async function POST(request: Request): Promise<Response> {
  const corpo = await request.text(); // o corpo cru, antes de qualquer JSON.parse
  let evento;
  try {
    evento = webhooks.constructEvent(corpo, { headers: request.headers });
  } catch (erro) {
    if (erro instanceof WebhookVerificationError) {
      return new Response(erro.code, { status: 401 });
    }
    throw erro;
  }

  if (evento.type === "email.received") {
    // o aviso não traz o corpo: leia por receivedEmails.get(evento.data.id)
    console.log("recebido", evento.data.id, evento.data.subject, evento.data.authentication.dmarc);
    const { data: email } = await meeng.receivedEmails.get(evento.data.id);
    if (email) {
      console.log("para", email.receivedFor.join(", "), "de", email.from);
    }
  }
  return new Response("ok", { status: 200 });
}
```

## Mapa das referências

| Quando você precisa de | Abra |
|---|---|
| O registro MX, subdomínio ou domínio raiz, e-mail que já existe, configuração automática, estados do recebimento, e-mail que não chega | [`referencias/dns-e-problemas.md`](referencias/dns-e-problemas.md) |

## Ao terminar

Entregue ao dono, em português: qual domínio ou subdomínio recebe, o MX publicado e o estado verificado, como o sistema fica sabendo (webhook ou consulta), o que foi testado (um e-mail real de outra conta que apareceu em Recebidos, o aviso `email.received`, a leitura pela API, um endereço de domínio sem recebimento que foi recusado) e o que falta (sanitizar o HTML, guardar o conteúdo que o sistema precisa antes dos 30 dias).
