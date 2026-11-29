---
title: Resolver avisos do plano
tema: licencas
ordem: 7
papeis:
  - operador
---

## Por que isto importa

Quando um pedido da loja é estornado, cancelado ou trocado, o servidor desfaz sozinho o que dá para desfazer com segurança — por exemplo, tirar do saldo um crédito de curso estornado. O que **não** dá para decidir sem uma pessoa (cortar a IA de um cliente que continua pagando a assinatura? devolver dinheiro?) ele **não toca**: registra um **aviso** na tela **[Plano e uso da licença](/modulos/plano-da-licenca/)** e escreve uma nota no pedido, na loja.

Ignorar o aviso deixa o plano e a cobrança **desencontrados** — o cliente com mais limite do que paga, ou pagando por algo que não recebe — sem que nada acuse isso depois.

## Passo a passo

:::passos
1. Abra **Licenças e acessos**, localize a licença e clique no ícone **Plano e uso**.
2. Role até **Avisos operacionais do plano** e leia a coluna **Aviso** das linhas **Pendente**. Anote o número do **Pedido**.
3. Confira o pedido (e a assinatura, quando citada) na loja WooCommerce — a nota que o servidor deixou lá repete o assunto.
4. Faça o que a tabela abaixo pede para aquele tipo de aviso.
5. De volta ao aviso, clique em **Resolver** e confirme. Para vários avisos já tratados, marque as caixas e use **Resolver selecionados (N)**.
:::

## O que cada aviso pede de você

| O aviso diz… | O que aconteceu | O que fazer |
|---|---|---|
| **A troca da assinatura principal para a faixa … foi concluída…, mas a assinatura de IA … não acompanhou a nova faixa** (ou "a nova faixa não possui assinatura de IA cadastrada") | O cliente trocou de faixa, mas a IA dele não foi para a faixa nova. **O limite de IA foi mantido** como estava. | **Ajuste manual.** Decida o limite de IA que vale e grave em **Trocar o plano** (campo **Cursos com IA da V3RTECH por ano**). Se a IA precisa mudar de faixa, resolva com o cliente na loja. |
| **Pedido … tentou aplicar … para a licença … com hospedagem no cliente; a IA da V3RTECH só está disponível para hospedagem pela V3RTECH** | Alguém comprou IA para uma licença que roda no **servidor do cliente**. O servidor **recusou** o efeito: o cliente pagou e não recebeu. | **Reembolso manual** do pedido, na loja. Explique ao cliente a regra (a IA da V3RTECH existe só na hospedagem pela V3RTECH) e, se ele quiser a IA, a alternativa é migrar para a hospedagem da V3RTECH. |
| **Pedido … com efeitos no plano sofreu estorno parcial. Os efeitos no plano não foram alterados** | Parte do valor foi devolvida. O servidor não sabe qual parte do plano corresponde ao valor devolvido. | **Ajuste manual.** Decida se o estorno parcial implica tirar crédito ou limite e faça em **Acrescentar créditos** / **Trocar o plano**. Se não implica, só resolva. |
| **Pedido … de troca de plano/assinatura foi estornado; licenças e efeitos não foram desfeitos** | Um pedido de **troca** foi estornado ou cancelado. **A troca não é desfeita**: o cliente fica com o plano novo. | **Ajuste manual.** Decida se ele volta ao plano anterior (**Trocar o plano**) ou fica no novo e acerte a cobrança na loja. |
| **Pedido … da assinatura de IA … foi desfeito (…), mas a assinatura ainda está com status "…" no WooCommerce Subscriptions. Cancele a assinatura na loja.** | O pedido de IA foi estornado, o efeito saiu do plano, mas a **assinatura** continua viva e vai **cobrar de novo**. | **Cancele a assinatura na loja.** Só então resolva o aviso. |
| **Pedido … é renovação de assinatura de IA da V3RTECH e foi estornado; créditos e limites do plano não foram alterados** | Uma **renovação** de IA foi estornada. O plano ficou como estava. | Confira a assinatura de IA na loja. Se ela deve parar, cancele-a e ajuste o limite de IA em **Trocar o plano**; se foi só um estorno pontual, basta resolver. |
| **Pedido … desfeito (…): 1 crédito … desfeito, mas o crédito já havia sido consumido pelo cliente (déficit de 1 crédito)** | Estorno de **crédito já usado**. O servidor tirou o crédito do saldo, mas o cliente já tinha usado o curso. Fica registrado um **déficit**, visível no **Histórico de efeitos** como "Déficit: N crédito(s)". | **Decisão comercial:** cobrar o valor de volta, deixar passar ou descontar de uma compra futura. Nada se corrige no plano. |

:::note[Nota]
Os textos reais dos avisos trazem o número do pedido, o número da licença e, em alguns casos, nomes internos em inglês (por exemplo, "ia_assinatura" no lugar de "IA da V3RTECH"). O sentido é o da tabela.
:::

## Exemplo

A licença do Instituto Horizonte (plano **Plus**, hospedado pela V3RTECH) tem cinco avisos pendentes. O de "assinatura de IA ainda com status active" é o mais urgente: se você não cancelar a assinatura, a próxima cobrança sai. Você cancela na loja, volta, e resolve esse aviso. O de "estorno parcial" você confere com o financeiro: o valor devolvido foi por cortesia, o plano não muda, e você resolve. Esses dois ficam resolvidos; os outros três esperam retorno do cliente e **continuam pendentes** — é para isso que a lista existe.

## Dicas e armadilhas

- **Resolver em lote só depois de tratar cada um.** O botão não confere nada: marcar tudo e resolver esconde a assinatura que continua cobrando.
- **O servidor não duplica o aviso do mesmo assunto no mesmo pedido** — repetir o evento na loja não enche a lista.
- **O histórico de efeitos conta a história.** Antes de decidir, abra **Histórico de efeitos no plano**: lá estão o pedido de origem, o que foi aplicado, o que foi estornado e o déficit.
- **Quem pode resolver:** quem acessa o painel do V3RLicense. Não há aprovação em dois passos.
