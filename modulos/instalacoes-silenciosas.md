---
title: Instalações silenciosas
parent: Telas do painel
nav_order: 7.5
---

# Instalações silenciosas

Veja o passo a passo em **[Acompanhar instalações silenciosas](/processos/acompanhar-instalacoes-silenciosas/)**. O prazo que define "silenciosa" fica em **[Configurações](/modulos/configuracoes/#instalações-silenciosas)**.

![Tela Instalações silenciosas: filtro "Todas as ocorrências" e três linhas — uma com "Alerta ignorado" e duas "Silenciosa", com 120 h e 72 h sem contato — mostrando domínio, licença, produto, cliente e último contato](/assets/screenshots/instalacoes-silenciosas-lista-desktop.png)

Lista as instalações **ativas** de licenças **com plano** que ficaram sem falar com o servidor por mais tempo que o prazo configurado (48 horas, por padrão). Fora da lista, de propósito: licença sem plano, licença que não está ativa, instalação já desativada e ambiente de teste.

## Colunas

| Coluna | O que mostra |
|---|---|
| Caixa de seleção | Marca a linha para as ações em lote. A caixa do cabeçalho marca todas as linhas do filtro atual. |
| **Situação** | **Silenciosa (N h sem contato)** — passou do prazo e continua sem contato — ou **Alerta ignorado** — você pediu para não ser avisado sobre ela. |
| **Domínio / Identificador** | O site em que o plugin está instalado e, embaixo, a chave da licença (o link abre o **[Plano e uso da licença](/modulos/plano-da-licenca/)**). |
| **Produto** | O plugin instalado. |
| **Cliente** | Nome e e-mail de contato do cliente da licença. |
| **Último contato** | Data e hora do último contato da instalação com o servidor. |
| **Ações** | **Ver plano e uso** (ícone de medidor) e **Ignorar alerta de silêncio** / **Restaurar alerta de silêncio** (ícone de sino cortado / sino). |

## Filtro e ações em lote

O filtro **Filtrar** tem três opções: **Todas as ocorrências**, **Apenas silenciosas ativas** e **Apenas ignoradas**.

![Filtro "Apenas ignoradas" aplicado: só a instalação com "Alerta ignorado" fica na lista](/assets/screenshots/instalacoes-silenciosas-filtro-ignoradas-desktop.png)

Ao marcar uma ou mais linhas aparecem **Ignorar selecionadas (N)** e **Restaurar selecionadas (N)**; as duas pedem confirmação com a quantidade de instalações afetadas.

![Duas linhas marcadas e os botões "Ignorar selecionadas (2)" e "Restaurar selecionadas (2)" ao lado do filtro](/assets/screenshots/instalacoes-silenciosas-lote-desktop.png)

Ignorar uma única instalação também pede confirmação:

![Janela "Ignorar alertas desta instalação": a instalação do MiwLab no domínio informado não gerará mais alertas por e-mail de falta de contato](/assets/screenshots/instalacoes-silenciosas-ignorar-confirma-desktop.png)

## Quando dá errado

- **"Nenhuma instalação silenciosa registrada."** — não há ocorrência. É o estado bom.
- **"Nenhuma instalação para o filtro selecionado."** — há linhas, mas nenhuma no filtro escolhido; volte para **Todas as ocorrências**.
- **Mensagem vermelha acima da tabela** ("Erro ao carregar instalações silenciosas.", "Falha ao ignorar instalação.", "Falha ao restaurar instalação.", "Falha ao ignorar em lote.", "Falha ao restaurar em lote.") — a ação não foi concluída. Recarregue a tela e confira a situação da linha antes de repetir.

## Limites desta tela

- Ela **não desativa** instalação. Para liberar a vaga de um site que não existe mais, veja **[Liberar uma ativação](/processos/liberar-ativacao/)**.
- Ela **não aparece para o cliente**: é uma ferramenta de quem opera.
- O mobile mostra a tabela com rolagem para o lado; para ignorar ou restaurar, o desktop é mais confortável.
