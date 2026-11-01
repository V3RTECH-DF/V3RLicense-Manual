---
title: Plano e uso da licença
parent: Telas do painel
nav_order: 1.5
---

# Plano e uso da licença

Tela de detalhe de **uma** licença que tem plano (faixa, limite de cursos, créditos). Abre pelo ícone **Plano e uso** na linha da licença em **[Licenças e acessos](/modulos/licencas/)**, ou pelo link da chave em **[Instalações silenciosas](/modulos/instalacoes-silenciosas/)**. Licença sem plano mostra "Esta licença não tem plano: é uma licença comum" e o formulário **Definir plano**. Para resolver os avisos que esta tela acumula, veja **[Resolver avisos do plano](/processos/resolver-avisos-do-plano/)**.

## Plano

![Cartão Plano: faixa Plus, tipo de contrato Mensal, 24 cursos novos por ano, saldo de créditos de curso e de IA, ano de contrato de 01/03/2026 a 28/02/2027, hospedagem pela V3RTECH e 2 horas de suporte por mês](/assets/screenshots/plano-tipo-contrato-desktop.png)

O plano **exatamente como a instalação do cliente o recebe**. Campos:

| Campo | O que significa |
|---|---|
| **Faixa** | Básico, Plus, Ultra, Platinum, Terceiro Setor, Projeto avulso ou Cortesia. |
| **Tipo de contrato** | **Anual** ou **Mensal** — a frequência de renovação do contrato. **Só leitura**: vem da compra e não há campo para mudar aqui. Aparece "—" quando o plano não registra o tipo. |
| **Cursos novos por ano** | O limite do plano; "Sem limite" quando não há. |
| **Créditos de curso (saldo, não vencem)** | Créditos comprados à parte. Não vencem na virada do ano de contrato. |
| **Créditos de curso comprados neste ano** | Quanto do saldo acima foi comprado no ano de contrato corrente. |
| **Cursos com IA da V3RTECH por ano** | O limite de cursos com IA; "Sem IA da V3RTECH" quando é 0. |
| **Créditos de IA (saldo, não vencem)** | Idem, para IA. |
| **Ano de contrato atual** | O período em que o uso é contado. |
| **Hospedagem** | **Hospedado pela V3RTECH** ou **No servidor do cliente**. Decide se a IA da V3RTECH pode ser usada (veja abaixo). |
| **Suporte incluído** | Horas por mês. |

{: .important }
> **A IA da V3RTECH existe só na hospedagem pela V3RTECH.** O curso com IA roda na infraestrutura da V3RTECH; um site que o cliente hospeda por conta própria não tem como usá-la. Quem compra IA para uma licença **No servidor do cliente** não recebe nada no plano — o servidor registra um aviso para você devolver o dinheiro (veja **[Resolver avisos do plano](/processos/resolver-avisos-do-plano/)**). Ao vender, deixe isto claro para o cliente.

## Outros blocos da tela

- **Último uso relatado** — quando a instalação reportou pela última vez, quantos cursos novos e quantos com IA, comparados ao contratado.
- **Acrescentar créditos** — soma créditos de curso e de IA ao saldo, com confirmação.
- **Trocar o plano / Definir plano** — altera faixa, hospedagem, limites, horas de suporte e início do contrato. A instalação do cliente recebe a mudança na próxima validação; os créditos já acrescentados continuam. O tipo de contrato não é campo deste formulário.
- **Relatos recentes** — os relatos de uso, um por linha, com instalação, cursos novos, cursos com IA e versão do plugin.

## Avisos operacionais do plano

![Cartão "Avisos operacionais do plano": cinco avisos pendentes com data, pedido, texto, status Pendente e botão Resolver, e um aviso Resolvido](/assets/screenshots/plano-avisos-desktop.png)

Aparece **só quando existe ao menos um aviso**. Cada linha é uma situação em que o servidor **não** mexeu no plano sozinho e precisa de uma decisão sua. Colunas: **Data**, **Pedido** (o número do pedido da loja), **Aviso** (o texto), **Status** (**Pendente** ou **Resolvido**) e **Ações**.

- **Resolver** (por linha) marca o aviso como resolvido, depois de uma confirmação que cita o pedido.
- As caixas de seleção, só nas linhas pendentes, ligam **Resolver selecionados (N)**; a caixa do cabeçalho marca todas as pendentes.
- Aviso resolvido mostra "Resolvido em" e a data, e deixa de ter caixa e botão.

![Duas caixas marcadas e o botão "Resolver selecionados (2)" no topo do cartão de avisos](/assets/screenshots/plano-avisos-lote-desktop.png)

![Janela "Resolver aviso": "Confirma a resolução do aviso gerado para o pedido #9100104?"](/assets/screenshots/plano-aviso-resolver-confirma-desktop.png)

{: .warning }
> **Resolver não corrige nada — só tira o aviso da fila.** O botão registra que **você** cuidou do assunto; o plano, o pedido e a assinatura continuam como estão. Resolva depois de agir, nunca antes.

## Histórico de efeitos no plano

![Cartão "Histórico de efeitos no plano": hora de suporte pendente, crédito de IA estornado com déficit de 1 crédito, crédito de curso estornado, IA da V3RTECH aplicada e crédito de curso aplicado](/assets/screenshots/plano-historico-efeitos-desktop.png)

Cada compra na loja que mexe no plano (crédito de curso, crédito de IA, assinatura de IA, hora de suporte, instalação) vira uma linha. Colunas:

- **Efeito** — o que a compra deu: **Crédito de curso**, **Crédito de IA**, **IA da V3RTECH**, **Hora de suporte** ou **Instalação**.
- **Origem** — o **pedido de origem** na loja e, quando houver, a **assinatura**.
- **Aplicado em** — quando o efeito entrou no plano; "—" se ainda não entrou.
- **Situação**:
  - **Aplicado** — o efeito está valendo.
  - **Pendente** — a compra existe, mas o efeito ainda não foi aplicado (por exemplo, esperando a conclusão de uma troca de plano).
  - **Estornado em (data)** — o pedido foi estornado ou cancelado e o efeito foi desfeito. O texto entre parênteses é o motivo, **hoje em inglês** ("refunded" = estornado, "cancelled" = cancelado).
  - **Déficit: N crédito(s)** — o efeito foi desfeito, mas o cliente **já tinha gasto** o crédito. Veja **[Resolver avisos do plano](/processos/resolver-avisos-do-plano/)**.

## No celular

No celular o cartão de avisos e o histórico cabem na largura, com o texto quebrando em mais linhas.

![Cartão Plano no celular, com os mesmos campos empilhados](/assets/screenshots/plano-tipo-contrato-mobile.png)

![Avisos operacionais do plano no celular, com o texto de cada aviso em várias linhas](/assets/screenshots/plano-avisos-mobile.png)

![Histórico de efeitos no plano no celular](/assets/screenshots/plano-historico-efeitos-mobile.png)
