# DMARC

O DMARC é a regra que o dono do domínio publica dizendo ao servidor de destino **o que fazer** com um e-mail que diz ser do domínio mas não passa na conferência de SPF e DKIM: aceitar assim mesmo, mandar para o spam ou recusar. Sem ele, qualquer um pode se passar pelo domínio da empresa (golpe de falsa cobrança, por exemplo); com ele, o domínio fica protegido e a reputação de envio melhora.

## O que o Meeng.dev recomenda

O ponto de partida é a política `none`, com o endereço de relatórios do Meeng.dev:

```
_dmarc    TXT    v=DMARC1; p=none; rua=mailto:<token>@dmarc.meeng.dev
```

`p=none` quer dizer "só observe": nada muda para quem recebe. O `rua` é o endereço para onde os provedores mandam os **relatórios agregados**, em geral um por dia: quem enviou em nome do domínio e se passou. O Meeng.dev recebe esses arquivos, lê e mostra o resultado na aba **DMARC** do domínio e na API. O dono não precisa abrir XML nem criar uma caixa para isso.

## Onde o registro fica

- O DMARC do **domínio principal** (`_dmarc.exemplo.com.br`) vale para todos os subdomínios que não têm o próprio.
- **Num subdomínio cadastrado (`envio.exemplo.com.br`), o DMARC continua onde já está publicado**, normalmente no domínio principal. O endereço de relatórios entra nesse registro. Não crie um registro para o subdomínio: ele passaria a valer no lugar do principal. A aba e a API contam só as mensagens do subdomínio.
- Sem nenhum DMARC, o registro novo vai no domínio principal.
- **Só pode existir um registro DMARC por nome.** Se já existe um, edite; não publique outro.

## Ligar os relatórios

Cada domínio tem um endereço próprio, `<token>@dmarc.meeng.dev`. Nunca invente o token nem use o de outro domínio.

1. Pegue o endereço: no painel, em Domínios, abra o domínio e a aba **DMARC**; ou pela API, no campo `reportAddress` de `GET /v1/domains/{id}/dmarc`.
2. Acrescente `mailto:` e o endereço ao `rua`, depois de uma vírgula, **sem apagar os endereços que já existem**:

   ```
   antes:   v=DMARC1; p=none; rua=mailto:dmarc@exemplo.com.br
   depois:  v=DMARC1; p=none; rua=mailto:dmarc@exemplo.com.br,mailto:<token>@dmarc.meeng.dev
   ```

   A aba e o campo `suggestedRecord` da API já trazem o registro pronto, unindo o que está publicado com o endereço do Meeng.dev. Mostre esse valor ao dono e peça que ele o publique.
3. Se ainda não há DMARC e o domínio já usou a configuração automática pela Cloudflare, a aba tem o botão "Configurar pela Cloudflare", que cria o registro. Um registro que já existe nunca é trocado sozinho. Quem aperta é a pessoa, nunca o agente.
4. Espere. Os provedores mandam o primeiro relatório em até 24 horas. `configured: true` quer dizer que o `rua` publicado já tem o endereço; sem relatório ainda, os totais ficam em zero.

Só relatórios agregados (`rua`) são aceitos. Os forenses (`ruf`) trazem cópias de mensagens de pessoas: não ponha o endereço do Meeng.dev no `ruf`. Nenhum arquivo é guardado, nem o anexo nem o XML; ficam só os números e as origens, por 13 meses.

## Ler os relatórios

A aba mostra 7, 30 ou 90 dias: total de mensagens, a porcentagem que passa, as mensagens por dia, as origens, as falhas, os provedores que mandaram relatório e a recomendação de política. A API devolve o mesmo, com `days` de 1 a 395 (padrão 30; o dia de hoje não entra, porque um relatório fala de um dia que já terminou):

```bash
curl "https://meeng.dev/api/v1/domains/12/dmarc?days=30" \
  -H "Authorization: Bearer $MEENG_API_KEY"
```

| Campo | O que é |
|---|---|
| `reportAddress` | o endereço do domínio, para o `rua` |
| `configured` | `true` quando o `rua` publicado já tem esse endereço |
| `publishedRecord`, `suggestedRecord` | o registro em vigor (`null` se não há) e o que publicar no mesmo lugar (`null` se o DNS não respondeu); num subdomínio sem registro próprio, os dois são os do domínio principal |
| `totals` | `messages`, `dmarcPass`, `dmarcFail`, `passRate` (em %) e `reports` |
| `sources` | cada origem: `name` ("Meeng.dev" para o que sai por aqui), `ips`, `messages`, `dkimAligned`, `spfAligned`, `dmarcPass` |
| `reporters` | os provedores que mandaram relatório |
| `recommendation` | `policy` e `message`, ou `null` quando não há o que recomendar |

O item `_dmarc` de `dnsRecords` **não traz** o endereço de relatórios: ele vem só em `reportAddress` e `suggestedRecord` desta rota, e na aba DMARC. No servidor MCP, a ferramenta é `get_domain_dmarc`.

Uma chave "Só envio" recebe `403`; um domínio de outra organização, `404`.

Pelos SDKs, o método é `domains.dmarc`. Em TypeScript:

```ts
import { Meeng } from "@meeng-dev/sdk";

const meeng = new Meeng();

const { data, error } = await meeng.domains.dmarc(12, { days: 30 });
if (error) {
  throw new Error(`${error.code}: ${error.message}`);
}
if (!data.configured) {
  console.log(`Troque o registro DMARC em vigor para ${data.domain} por: ${data.suggestedRecord ?? "o DNS não respondeu, tente de novo"}`);
}
console.log(`${data.totals.messages} mensagens, ${data.totals.passRate}% passam no DMARC`);
for (const origem of data.sources) {
  const falhas = origem.messages - origem.dmarcPass;
  if (falhas > 0) {
    console.log(`${origem.name}: ${falhas} mensagens falham (${origem.ips.join(", ")})`);
  }
}
if (data.recommendation) {
  console.log(data.recommendation.message);
}
```

## O caminho de `none` a `reject`

Suba um degrau por vez, olhando a aba entre um e outro.

1. **`p=none` com relatórios.** Ligue o endereço e deixe os números chegarem.
2. **Corrigir quem não passa.** Olhe as origens com falha. Quem é legítimo (a cobrança, a ferramenta de marketing, o servidor antigo) precisa de SPF ou DKIM configurado no serviço dele; quem é desconhecido é o que o DMARC vai barrar.
3. **`p=quarantine`**, quando pelo menos **98%** das mensagens passam há **14 dias**. O que falha vai para o spam.
4. **`p=reject`**, quando o domínio já está em `quarantine` e pelo menos **99,5%** passam há **30 dias**. O que falha é recusado. É o estado final de um domínio saudável, e o que mais protege a marca.

A aba e o campo `recommendation` avisam quando os números permitem o próximo degrau. O Meeng.dev só recomenda: quem muda o registro é o dono, e o agente pergunta antes. Ao mudar a política, mantenha o `rua`. Nunca pule de `none` direto para `reject` num domínio que envia por vários sistemas: e-mail legítimo some.

## Alinhamento: por que o Meeng.dev passa

O DMARC passa quando o SPF **ou** o DKIM passa e o domínio que ele conferiu é o mesmo (ou subdomínio) do domínio do `from`. No Meeng.dev:

- o **DKIM** é assinado com o domínio do `from` (a chave que você publicou em `meeng._domainkey`), então fica alinhado;
- o **SPF** é conferido no domínio de retorno (`mail`), que é subdomínio do domínio do `from`, então também fica alinhado no modo padrão (`aspf` relaxado).

Por isso, com SPF e DKIM em `SUCCESS` e `from` do domínio cadastrado, o DMARC passa. Se um e-mail seu falha no DMARC, o `from` provavelmente não é do domínio cadastrado, ou o DKIM foi apagado.

## Ler o status no Meeng.dev

`dmarcAdded` é `true` quando o registro existe, e o item `_dmarc` de `dnsRecords` mostra o status. O DMARC é opcional: com ele ausente o domínio ainda chega a `SUCCESS` e envia. Aparecem `PENDING` ou `NOT_STARTED` no item enquanto ele não foi publicado, e isso **não** impede o envio.

```ts
import { Meeng } from "@meeng-dev/sdk";

const meeng = new Meeng();

const { data, error } = await meeng.domains.list();
if (error) {
  throw new Error(error.message);
}
for (const dominio of data) {
  if (dominio.status === "SUCCESS" && !dominio.dmarcAdded) {
    console.log(`${dominio.name}: verificado, mas sem DMARC. Publique o registro sugerido na aba DMARC.`);
  }
}
```

## Dicas

- Use um subdomínio só para o Meeng.dev: a aba dele conta só as mensagens dele. A política continua sendo a do domínio principal; antes de subi-la, confira também os outros sistemas que enviam pelo principal.
- Se um serviço de terceiros envia e-mail "em nome" do domínio sem estar configurado, o DMARC o barra: é o efeito esperado quando a política é `quarantine` ou `reject`.
- Depois de endurecer, acompanhe `analytics.reputationMetrics` (taxas de devolução e de reclamação) por alguns dias.
