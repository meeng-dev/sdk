# O DNS do recebimento e o que dá errado

## O registro

| Tipo | Nome | Valor | Prioridade |
|---|---|---|---|
| `MX` | `@` (o domínio) ou o subdomínio (`inbox`) | `mx.meeng.dev` | `10` |

A tela do domínio mostra o registro com o nome certo para a zona. Um MX não leva ponto final no valor na maioria dos painéis; se o painel exigir, `mx.meeng.dev.` vale igual.

## Domínio raiz ou subdomínio

- **Domínio que já recebe e-mail em outro lugar** (caixas de pessoas): use um **subdomínio dedicado**, como `inbox.exemplo.com.br`. Cadastre o subdomínio como um domínio do Meeng.dev, ligue o recebimento nele e publique o MX só nele. Os endereços das pessoas continuam onde estão.
- **Domínio que só serve para o sistema**: o domínio raiz pode receber.
- Já existe um MX no mesmo nome? O Meeng.dev só considera o domínio ativo quando `mx.meeng.dev` é o **primeiro** MX (a menor prioridade). Com outro servidor antes, o painel mostra "o MX aponta para outro servidor" e o recebimento não liga. Trocar o MX de um domínio com caixas de pessoas tira o e-mail delas do ar: não faça sem o dono confirmar.
- Redirecionar o e-mail de uma caixa que já existe para um endereço do domínio que recebe no Meeng.dev também funciona (a regra de redirecionamento do outro serviço), sem mexer no MX do domínio principal.

## Configurar automaticamente

O botão "Configurar automaticamente" da tela do domínio (Cloudflare, ou um provedor que ofereça Domain Connect) inclui o MX quando o recebimento está ligado. O plano aparece antes de qualquer mudança: um MX novo num subdomínio é criado; **um MX que já existe na raiz da zona vira conflito e não é trocado**.

## Os estados no painel

| Estado | O que quer dizer | O que fazer |
|---|---|---|
| Aguardando o MX | o painel ainda não encontrou o registro | publicar o MX e esperar a propagação (minutos, às vezes até 48 horas); ele confere sozinho por até 72 horas |
| Ativo | `mx.meeng.dev` é o primeiro MX | nada; já recebe |
| O MX aponta para outro servidor | há outro MX antes do nosso ou no lugar dele | usar um subdomínio ou ajustar a prioridade do MX do Meeng.dev para ser a menor |
| Falha temporária | a consulta DNS não respondeu | esperar e usar "Verificar o recebimento agora" |

Passadas as 72 horas sem o MX, o painel para de olhar sozinho; o botão "Verificar o recebimento agora" olha de novo.

## E-mail que não chega

1. O domínio está **ativo** na tela do domínio? Sem isso, quem escreve recebe a devolução `554 5.7.1` ou `550 5.1.1`.
2. O MX está publicado na zona certa e sem outro MX com prioridade menor? Confira com `dig MX inbox.exemplo.com.br`.
3. O e-mail tem mais de 25 MB, ou a organização passou de 10 000 recebidos no dia? É recusado.
4. Apareceu em **Recebidos** mas o sistema não foi avisado? Veja as entregas do webhook (`meeng-webhooks`): o evento é `email.received` e o webhook precisa assiná-lo (ou assinar todos).
5. O `text` e o `html` vieram `null`? O corpo é apagado 30 dias depois da chegada.
6. O `authentication` mostra `fail` ou `none`? O remetente não publicou SPF, DKIM ou DMARC certos; o Meeng.dev entrega mesmo assim e só registra.
