---
title: Acompanhar instalações silenciosas
tema: ativacoes
ordem: 2
papeis:
  - operador
---

## Por que isto importa

Uma licença com plano não vive só de renovação: a instalação do cliente fala com o servidor com frequência — valida a licença, recebe o plano e relata o uso de cursos. **Quando ela para de falar, ninguém reclama**: o site pode ter saído do ar, o plugin pode ter sido desativado, uma proteção do servidor pode estar bloqueando a conexão. O cliente só percebe quando o plano deixa de se atualizar ou o uso deixa de ser contado, e aí já passaram semanas.

O V3RLicense confere isso de hora em hora e avisa você. A tela **[Instalações silenciosas](/modulos/instalacoes-silenciosas/)** é onde a lista inteira fica, e onde você decide quais ocorrências merecem atenção e quais são ruído.

## O que acontece sozinho

1. A cada hora, o servidor procura instalações ativas de licenças com plano cujo último contato é mais antigo que o **prazo sem contato** (48 horas, ajustável em **[Configurações](/modulos/configuracoes/#instalações-silenciosas)**).
2. Se achar alguma **que ainda não foi avisada**, manda **um único e-mail por rodada**, com todas elas juntas, para o **E-mail do operador** das Configurações (hoje, `suporte@v3rtech.com.br`). Cada instalação é avisada **uma vez só**: continuar silenciosa não gera e-mail novo a cada hora.
3. Quando uma instalação avisada volta a falar, o servidor manda **outro e-mail** dizendo que ela voltou — também consolidado, um por rodada.
4. Se o e-mail não puder ser enviado (por exemplo, E-mail do operador vazio ou inválido), nada é marcado como avisado, e a próxima rodada tenta de novo.

Ambiente de teste e instalação marcada como ignorada **não geram aviso**.

## Passo a passo — tratar uma ocorrência

:::passos
1. Abra a aba **Instalações silenciosas**.
2. Leia a coluna **Situação** (quantas horas sem contato) e **Último contato**. Quanto mais antigo, mais provável que o site tenha mudado de verdade.
3. Clique no ícone **Ver plano e uso** da linha para ver o plano e o último relato da instalação.
4. Fale com o cliente (o e-mail dele está na linha) e descubra o motivo.
5. Decida:
   - **O site voltou ou foi corrigido:** nada a fazer. Na próxima vez em que a instalação falar com o servidor, ela sai da lista e você recebe o aviso de retorno.
   - **O site foi abandonado ou trocou de domínio:** libere a vaga em **[Liberar uma ativação](/processos/liberar-ativacao/)**. A instalação desativada deixa de aparecer aqui.
   - **O silêncio é esperado e você não quer ser avisado:** use **Ignorar alerta** (abaixo).
:::

## Passo a passo — ignorar e voltar a monitorar

**Uma instalação:** clique no ícone **Ignorar alerta de silêncio** da linha e confirme em **Ignorar alerta**. Para desfazer, clique em **Restaurar alerta de silêncio** (o sino) e confirme em **Restaurar monitoramento**.

**Várias de uma vez:** marque as caixas (ou a do cabeçalho), clique em **Ignorar selecionadas (N)** ou **Restaurar selecionadas (N)** e confirme — a janela diz quantas instalações serão afetadas.

Para revisar o que já foi ignorado, escolha **Apenas ignoradas** no filtro.

## Quando usar "Ignorar"

Use quando o silêncio é **conhecido e aceito**, por exemplo:

- o cliente avisou que o site fica parado por um período (obra, migração planejada, fim de ciclo);
- é um ambiente de homologação do cliente que o servidor não reconhece como teste e que você sabe que fica desligado;
- a ocorrência já foi tratada com o cliente e ele combinou de reativar mais tarde.

:::caution[Atenção]
**Ignorar cala os dois avisos — o de silêncio e o de retorno.** Uma instalação ignorada que volta a falar **não** gera e-mail, e continua na lista como **Alerta ignorado** até alguém restaurá-la. Se o site nunca mais voltar, você também não saberá. Por isso, ignore com um motivo na cabeça e revise o filtro **Apenas ignoradas** de vez em quando.
:::

:::tip[Dica]
**Ignorar não resolve um site que morreu.** Se a instalação não vai voltar, o caminho limpo é desativar a ativação (**[Liberar uma ativação](/processos/liberar-ativacao/)**): a vaga volta para o cliente e a linha some da lista, em vez de ficar escondida.
:::

**Restaurar uma instalação que ainda está silenciosa:** se ela já tinha sido avisada antes de você ignorá-la, o aviso **não se repete** — ela volta a ser monitorada, mas só avisa de novo depois de falar e silenciar outra vez. Se ela foi ignorada **antes** de ser avisada, o primeiro aviso sai na próxima rodada.

## Exemplo

Numa segunda-feira chega o e-mail "2 instalações sem contato há mais de 48h". Uma é o site do Instituto Horizonte, parado desde sexta; a outra é o da Associação Vale Verde, parada há três dias. Você abre a tela, vê que a do Instituto Horizonte está com 120 h e liga para o contato: o servidor deles foi migrado e o plugin está bloqueado pelo firewall novo — eles liberam, e na rodada seguinte você recebe "1 instalação voltou a se comunicar". A da Vale Verde é um site de uma ONG que só funciona em época de curso: você combina com ela, marca **Ignorar alerta** e anota para restaurar no começo do próximo ciclo.

## Quando dá errado

- **Os e-mails não chegam.** Confira o **E-mail do operador** em **[Configurações](/modulos/configuracoes/)**: vazio ou inválido, o aviso não sai e fica só no registro do servidor. A lista da tela continua correta de qualquer forma.
- **Uma instalação que eu esperava não está na lista.** Confira se a licença tem plano, se está ativa, se a instalação não foi desativada e se não é de ambiente de teste.
- **A mesma instalação aparece como silenciosa de novo logo depois de voltar.** Ela falou, mas ficou outra vez mais tempo calada que o prazo. Se o padrão é esse (site que só liga em certos dias), aumente o prazo em Configurações ou ignore a instalação.

## Dicas e armadilhas

- **Prazo curto demais enche a caixa de entrada.** Com 1 hora, qualquer instabilidade vira e-mail. Mexa no prazo olhando o que os clientes de verdade fazem.
- **Não confunda "silenciosa" com "licença vencida".** Esta tela olha o contato da instalação; vencimento e carência são outra coisa (veja **[Como funciona a licença](/como-funciona/)**).
