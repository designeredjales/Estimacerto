# EstimaCerto — Estimativa de esforço por contagem (Promob, projeto, produção, montagem, consultoria)

Estima o esforço de customização de bibliotecas Promob Catalog/Builder **por contagem**:
cada trabalho que se repete é um processo padronizado com tempo-padrão em minutos, e a estimativa
de uma demanda é *Σ quantidade × minutos*, mais reservas.

Abra `index.html` no navegador (Chrome/Edge). Não precisa de instalação nem de internet; os dados
ficam no próprio navegador (localStorage) e podem ser exportados em JSON/CSV.

## Arquivo de estimativas (por cliente, versionado)

No topo da aba Estimativa:
- **Cliente = pasta.** “+ Cliente”, renomear, e a lista das estimativas do cliente agrupada por mês,
  com status, total, valor e data. Ações: Abrir, Renomear, **Nova versão** (v2, v3… mantendo o histórico),
  **Arquivar/Desarquivar** (“mostrar arquivadas”) e excluir.
- **Rascunho → Fechada.** “Fechar estimativa” trava a edição (a coluna Real continua editável para o
  realizado) e **só então libera Toggl e Zoho Invoice**. Para mudar: “Reabrir” ou “Nova versão”.
- **Templates de estimativa**: “Salvar como template” guarda todas as demandas (sem realizado);
  “Nova a partir de template…” cria uma estimativa nova no cliente selecionado.
- **Modelos de demanda**: “Salvar como modelo” em qualquer demanda guarda suas linhas (com detalhe e
  minutos) para “Aplicar modelo…” em outras demandas.
- **Onde fica salvo**: no link publicado em claude.ai, clientes, estimativas, banco de processos,
  modelos e templates ficam no banco de dados do artefato (recupera em qualquer aparelho). Aberto como
  arquivo local, fica no navegador.

## Busca com cadastro rápido

Em cada demanda, “Processo” e “Aplicar modelo” são campos de busca (código ou nome; setas + Enter).
Se o texto não existir no banco, a busca oferece **＋ Cadastrar novo processo** (abre o editor já com o
nome; ao salvar, o processo entra no grupo escolhido e a linha é adicionada à demanda) ou **linha
avulsa**; para modelos, **＋ Criar modelo com as linhas desta demanda** ou **modelo vazio**.

Na aba **Modelos**: busca de modelos (por nome, código ou processo contido) com **＋ Criar modelo** quando
não existe, e em cada modelo a busca de processo (Enter adiciona com a quantidade ao lado) com
**＋ Cadastrar novo processo**, que entra no banco e no modelo ao salvar.

## Status e demandas ignoradas

Cada demanda tem um **status de andamento** (Não iniciada · Em andamento · Aguardando cliente ·
Bloqueada · Concluída), editável mesmo com a estimativa fechada; o painel mostra o andamento em % das
horas e o Arquivo mostra o % concluído. **Ignorar** tira a demanda dos totais, do Toggl e do Zoho
sem excluí-la; as ignoradas ficam ocultas, com “Mostrar ignoradas” e “Reativar”.

## Estrutura

**Estimativa → Demandas → Linhas.** Uma estimativa tem várias demandas (ex.: *Prateleira deslizante*,
*Portas Mimezada*). Cada linha é `processo + detalhe/variante + qtd + min/unid + real (opcional)`.
Demandas marcadas como **Em discussão** aparecem na estimativa, mas não somam.

**Banco de processos**, classificado em **Fase › Grupo › Processo**:

| Fase | Exemplos de grupos |
|---|---|
| P&D | Construção de desenho, protótipo, reunião de definição |
| Estrutura da linha | Setup, grupos, camadas |
| Configurador | Atributos do configurador de dimensões |
| Cadastros | Entidade, montagem de entidade, Builder, revisão de modelos, materiais, composições, ferragens, referência, orçamento |
| Modulação | Montagem aplicação, modelos formatos/folhas, entidades finais, caixas, módulos, funções |
| Testes | Teste em ambiente, teste de produção |
| Publicação | Slides, validação, publicação |
| Administrativo | Administrativo da demanda |

Ferramentas do banco:
- **Editor em árvore Fase › Grupo**: “+ processo neste grupo” insere direto no grupo (o código herda o
  prefixo do grupo, ex.: ENT-09); “+ grupo”, renomear grupo e renomear fase; em cada processo:
  ✎ editar tudo, ⧉ duplicar, ↑↓ reordenar, × excluir. O editor completo tem código (renomear propaga
  para modelos, estimativa e vínculos), fase, grupo, nome, unidade, tempo, fonte, **como executar /
  passo a passo** (aparece como dica na estimativa) e reconhecimento XMind.
- **Importar XMind no banco**: lê um mapa de estimativa e mostra uma revisão. Caminhos não reconhecidos
  viram processos novos (fase, grupo, nome e tempo médio, com opção de agrupar variantes), e processos
  existentes podem ter o tempo atualizado pela média do mapa. O reconhecimento usa a coluna
  “Reconhecimento XMind” (trechos do caminho, separados por `;`), editável.
- **Em lote**, sobre os processos filtrados: ajustar tempo em % e mover para outra fase.
- **Calibrar pelo realizado**: tempo-padrão = Σ real ÷ Σ quantidade nas linhas com “Real (min)”.

Fonte de cada tempo: **Histórico** (medido no mapa XMind *Estimativa LT* da equipe) ou **Manual**
(derivado do guia Catalog Builder; precisa de calibração).

**Modelos de demanda**: pacotes que se repetem (fechamento padrão, orçamento padrão, montagem de
entidade, novo item com entidade, nova linha completa). Na demanda, “Aplicar modelo” insere as linhas.

## Importar XMind

Lê o `.xmind` direto (XMind 2020+). Convenção do mapa:
`Estimativa › Demanda › Fase › Grupo › Atividade › Variante › quantidade › minutos (ex.: 30m, 2h)`.
Cada caminho é reconhecido no banco pelos *aliases* dos processos; o que não for reconhecido entra
como linha avulsa. Demandas sem tempos viram “Em discussão”, com as anotações em observações.

## Leitor de System

Duas formas de ler a biblioteca (ex.: `D:\Setor\...\Promob Studio Start Projetto One SV1\System`):

1. **Selecionar pasta System** (Chrome/Edge): lê o conteúdo no navegador, sem enviar nada. Os editores
   do Catalog gravam XML, inclusive em extensões próprias (`.attributes`, `.category`, `.material`…).
   Todo arquivo de texto que começa com `<` é lido, e **cada elemento com ID conta como um cadastro**,
   agrupado por pasta (Atributos, Materiais, Modelos, Portas, Travessas, Regras de Orçamento,
   Estruturas, módulos).
2. **Importar lista**: dentro da pasta System, rode `tree /f /a > estrutura.txt` (ou
   `dir /s /b > lista.txt`) e importe o `.txt`. Conta arquivos por pasta e extensão, sem ler conteúdo.

**Arquivos `.group` do Promob**: itens como `<EXPLORERITEM TYPE="group" ID="BAN" DEF="Banheiros.group"/>`
são ligados ao arquivo apontado em `DEF`, montando a árvore como no Editor de Módulos; o `TYPE`
distingue grupo de módulo (escolha `EXPLORERITEM[module]` em “Contar como módulo”).

**Árvore da biblioteca**: as entidades (módulos) aparecem com ID, **Abreviatura** e **Descrição**, e
podem ser exportadas em CSV. Mostra pastas, arquivos e grupos XML como no Editor de Módulos do Catalog,
com a contagem de módulos em cada grupo (grupos ocultos em cinza). Escolha qual elemento XML é o
“módulo” (a ferramenta sugere `<Module>` quando existe). O ＋ de cada grupo adiciona a quantidade à
estimativa (demanda “Módulos do System”), usando o processo escolhido; com retrato salvo, a árvore
mostra a diferença por grupo.

Cada métrica pode ser vinculada a um processo do banco; os vínculos ficam salvos, e existem sugestões
por pasta (ex.: Atributos → CFG-03, Materiais → MAT-02). Com **Salvar retrato** antes da customização e
uma nova leitura depois, a **diferença** mostra o que foi produzido e vira uma demanda para comparar
estimado × realizado.

## Toggl Track

Botão **Toggl** na estimativa. Estrutura: Cliente = projeto/cliente da estimativa › Projeto = demanda ›
Tasks = passo a passo (cada linha, numerada, com `estimated_seconds`). Gera um **script PowerShell**
(cria tudo direto no Windows) e o **prompt no padrão da skill /prompttoggl**. Tasks exigem plano Starter+.
Para fechar o ciclo, importe o CSV do relatório Detalhado do Toggl: as horas de cada task entram em
“Real (min)” da linha correspondente.

## Zoho Invoice

Botão **Orçamento Zoho Invoice**. No link publicado em claude.ai, usa o conector Zoho Invoice da conta:
escolhe cliente e item, monta as linhas (uma por demanda ou linha única; quantidade = horas com
reservas; preço = valor/hora) e cria o orçamento após confirmação. Aberto localmente, mostra as linhas
para copiar em Zoho Invoice › Novo orçamento.

## Calibração

Preencha **Real (min)** nas linhas executadas. O painel mostra o desvio estimado × real, que indica
quais tempos-padrão ajustar no banco.

## Calibração, margem e risco (Onda 1)

- **Aba Calibração**: junta todas as estimativas com “Real (min)” e mostra, por processo, amostras
  (linhas e estimativas), tempo-padrão, real por unidade, desvio, variação e confiança
  (alta: ≥5 linhas em ≥3 estimativas e variação ≤35%). Aplica os tempos marcados ao banco. Também mostra
  o estouro observado por nível de risco e sugere a reserva.
- **Perfis de custo e preço** (Parâmetros): cada demanda usa um perfil; o preço/hora gera o valor e o
  custo/hora interno gera a margem. Painel mostra custo, margem, alerta abaixo da margem-alvo (com o
  preço mínimo) e margem real nas linhas com realizado. Zoho usa o preço do perfil de cada demanda.
- **Risco por demanda**: níveis com reserva própria (Padrão 10%, Novo fabricante 20%, P&D 35%,
  editáveis), no lugar da contingência única.
- **Backup completo** (Parâmetros): baixa e restaura tudo; a restauração mescla estimativas (fica a mais
  recente) e pergunta antes de substituir o banco.
- **Lixeira** (Parâmetros): processos, modelos, demandas e estimativas excluídos ficam 60 dias, com
  restaurar e excluir definitivamente.

## Proposta, cronograma, Zoho Projects e IA (Onda 2)

- **Proposta premium** (botão na estimativa): capa, contexto, objetivo, método (fases usadas),
  escopo e entregáveis por demanda, cronograma, investimento, condições, premissas, próximos passos e
  fechamento com a frase da empresa. Textos editáveis por estimativa, pré-visualização ao lado,
  download em .html (abrir e “Salvar como PDF”). Em rascunho sai com a marca RASCUNHO.
  Dados da empresa em Parâmetros.
- **Cronograma** (aba): início previsto e prazo do cliente na estimativa; cada demanda por uma pessoa,
  fase após fase, com horas com reserva, dias úteis, horas/dia e feriados. Gantt por fase, entrega
  prevista (também no painel), alerta de prazo com a equipe necessária, e **carga semanal** somando as
  estimativas fechadas × capacidade.
- **Zoho Projects** (estimativa fechada, link publicado): cria projeto (datas do cronograma), uma lista
  de tarefas por demanda e uma tarefa por passo, com horas estimadas e o “como executar” do banco.
- **Assistente IA** (link publicado): “Montar demandas” a partir de um briefing colado, usando o
  catálogo do banco (com revisão antes de entrar), e “Revisar estimativa aberta” (etapas faltando,
  tempos fora do padrão, riscos de escopo).

## Catálogos, comparação de versões, aprovação e benchmark (Onda 3)

- **Catálogos de processos**: Customização Promob, Projeto de ambientes, Produção fabril, Montagem e
  instalação e Consultoria Diâmetro (os novos vêm com processos de partida, fonte Manual). Cada
  estimativa escolhe o catálogo; busca, Banco, Modelos, Assistente IA e textos da proposta seguem o
  catálogo. Crie, renomeie e exclua catálogos em Parâmetros.
- **Comparação de versões da biblioteca** (Leitor de System): o retrato guarda a assinatura de cada item
  (`HASH` do Promob ou impressão dos atributos). Na leitura seguinte: novos, alterados e removidos por
  grupo, relatório de entrega (CSV) e demanda “Entregue” para comparar com o estimado.
- **Aprovação do cliente**: a proposta ganha a seção Aceite, com botões “Aprovar pelo WhatsApp” e
  “Aprovar por e-mail” (dados em Parâmetros) e linhas de assinatura no PDF. Na estimativa fechada,
  “Registrar aprovação” guarda quem aprovou, quando e por onde; o Arquivo mostra “aprovada”.
- **Benchmark da rede** (Calibração): exporta seus tempos-padrão em arquivo anônimo (processos,
  unidades, tempos e amostras, sem clientes nem valores) e compara com os arquivos de outras empresas.

## Fórmula

```
horas estimadas = Σ (qtd × min/unid) / 60          [demandas "Estimar"]
total           = Σ por demanda: horas × (1 + reserva do nível de risco% + gestão extra%)
valor / custo   = Σ por demanda: horas com reserva × preço/hora | custo/hora do perfil
prazo (dias)    = total ÷ (horas produtivas/dia × pessoas)
```

## Cronograma ajustável

- **↑ ↓** reordenam as demandas na fila; **✎** (ou clique na barra) abre o ajuste da demanda.
- Por demanda: **início fixo**, **entrega fixa** (estica ou comprime as barras), **esperar antes** (dias úteis) e **pessoa** (com equipe maior que 1).
- Por fase: **incluir/pular**, **horas no cronograma** e **espera depois** (validação do cliente, material, fila de fábrica), mostrada como barra hachurada.
- Os ajustes valem para o cronograma, a carga semanal, a proposta, o escopo e o Zoho Projects. Horas e valores da estimativa não mudam. **Voltar ao automático** limpa tudo.

## Escopo e briefing

- **Abrangência:** a estimativa inteira ou uma demanda só, com briefing e critérios de aceite próprios.
- **Nível de detalhe** (8 opções, demandas em tópicos):
  - só a lista;
  - lista e valor total;
  - descrição e horas, sem valores;
  - resumo do passo a passo e valor total;
  - horas e valor total no final;
  - valor por demanda e total;
  - resumo do passo a passo, valor por demanda e total;
  - horas e valor por demanda, com total.

  O resumo do passo a passo lista os grupos de processos em ordem (Cadastro de entidade → Builder → … → Testes).
- **Investimento:** só o valor total, ou valor total com desconto (em % ou R$, com nome editável) e valor final. O valor por extenso é opcional.
- **Condições de pagamento** (no bloco Investimento, com o cálculo pronto):
  - **entrada** em % ou R$, com o momento (ex.: "na aprovação");
  - **restante** calculado sozinho, em N parcelas, com o momento (ex.: "a 30, 60 e 90 dias");
  - forma de pagamento e observação.

  O documento mostra os valores de cada parte. As condições do escopo não dependem mais do texto da Proposta premium.
- **Blocos:** objetivo, briefing, escopo, entregáveis, fora do escopo, premissas, responsabilidades do cliente, cronograma, investimento, critérios de aceite, aceite, além de blocos de texto próprios. Você liga, desliga, renomeia, edita e reordena cada um. **Salvar como padrão** vale para as próximas estimativas.
- **Aceite com assinatura eletrônica simples:**
  - O .html baixado abre no celular do cliente. Ele preenche nome e CPF/CNPJ, assina com o dedo e baixa o documento assinado.
  - **Importar escopo assinado** confere os códigos de integridade, recusa arquivo adulterado e registra o aceite. Quando o escopo é da estimativa inteira, registra também a aprovação.
  - **Coletar assinatura aqui** serve para a assinatura presencial.
  - Cada aceite mostra **confere** ou **mudou depois**, se o conteúdo mudar após a assinatura. Nova versão não herda aceites nem aprovação.

## Perfis com decisão automática de preço (faixas de horas)

- Cada perfil é uma **pessoa da equipe** ou um **centro de custo** (◆ na lista da demanda).
- **Preço por faixa de horas…** define faixas (ex.: até 50 h → R$ 150/h; até 100 h → R$ 130/h; acima → R$ 110/h). O sistema escolhe a faixa sozinho.
- **Base da decisão:** horas da estimativa inteira (padrão), horas da demanda ou horas deste perfil na estimativa. As horas já incluem as reservas de risco. Demandas ignoradas ou em discussão não contam.
- **Cálculo:**
  - **Faixa única:** todas as horas no valor da faixa atingida.
  - **Escalonado:** cada faixa de horas no seu valor, como no IR.
- **Proteção de degrau** (faixa única, ligada por padrão): o total nunca cai quando a estimativa passa de faixa. O editor mostra cada degrau, a margem de cada faixa contra a margem-alvo e um simulador de horas.
- A estimativa mostra a faixa aplicada e quantas horas faltam para a próxima. Proposta, escopo e Zoho Invoice usam o valor/hora efetivo.

## Perfil por estimativa, com exceção por demanda

- O **Perfil da estimativa** (ao lado do prazo) vale para todas as demandas.
- Numa demanda específica, troque "Da estimativa" por outro perfil. A demanda passa a mostrar **Perfil próprio** em destaque, e o topo lista as exceções com o botão **Usar o da estimativa em todas**.
- Ao trocar o perfil da estimativa, as exceções continuam. Uma exceção igual ao novo perfil deixa de ser exceção.
- Nova estimativa herda o perfil da aberta. Estimativas antigas são migradas sem mudar valores: o perfil mais usado vira o da estimativa e os demais ficam como exceção.

## Responsável no perfil

- Em Parâmetros › Perfis, a coluna **Responsável** define a pessoa da equipe que responde pelo perfil. Num centro de custo, é quem coordena. Num perfil do tipo pessoa, o padrão é a própria pessoa.
- Ao escolher o perfil da estimativa, o **Responsável** da estimativa é preenchido sozinho, sem sobrescrever um nome digitado à mão.
- Demandas com perfil próprio mostram o responsável. O cronograma mostra o responsável de cada demanda. O CSV e as tarefas do Zoho Projects levam o nome.

## Condições comerciais unificadas

- **Uma fonte só por estimativa:** desconto (% ou R$, com nome), entrada (% ou R$), restante em parcelas, forma de pagamento e observação.
- **Onde editar:** no card **Condições comerciais** da aba Estimativa, no bloco Investimento do Escopo ou na Proposta premium. Os três editam o mesmo dado.
- **O que usa:**
  - **KPI Investimento, margem e Arquivo:** mostram o valor final. A margem já considera o desconto.
  - **Escopo e proposta:** mostram valor total, desconto, valor final, valor por extenso e as condições com valores.
  - **Zoho Invoice:** recebe o desconto (valor fixo, no orçamento todo) e as condições em "Termos e condições".
- Estimativa fechada trava as condições: use Reabrir ou Nova versão para negociar.

## Templates de escopo

- **Salvar como template** guarda nível de detalhe, blocos, textos e título. Opcionalmente leva as condições de pagamento; o desconto fica de fora, porque é de cada negociação.
- **Aplicar:** escolha o template no seletor da aba Escopo. Abrangência e aceites são mantidos.
- **Templates…** permite renomear, definir o ★ padrão (monta o escopo e as condições das novas estimativas), atualizar com o escopo aberto ou excluir.

## Modelos com grupos

- **Grupos com código e nome** (ex.: `SC Sistema de Correr` › `M1 Trilho` › M1.1, M1.2, M1.3; `SP1 Cadastro de Sistema Ponto a Ponto` › SP1.1). Os processos são numerados sozinhos pelo código do grupo.
- **"+ Grupo" e "+ subgrupo"** criam grupos em qualquer nível. **"Adicionar em"** (ou "+ aqui" no grupo) escolhe onde entram os próximos processos.
- **Repetir grupo:** um grupo pode valer N vezes (×N); as quantidades de dentro são multiplicadas.
- **"+ Modelo existente"** inclui outro modelo como grupo **vinculado**: se o original muda, muda aqui também. Inclusões que criariam ciclo são bloqueadas.
- **Na estimativa,** "Aplicar modelo" insere todos os processos (quantidades multiplicadas, nome do grupo no detalhe).

## Duplicar, copiar e mover

- **Itens do modelo** (processo, grupo ou vinculado):
  - ⧉ duplica no lugar;
  - ⇄ copia ou move para qualquer grupo de qualquer modelo. Códigos de grupo repetidos ganham código novo.
- **Modelo:** **Duplicar** cria a cópia logo abaixo; o seletor **Catálogo** move o modelo para outro catálogo.
- **Banco de processos (⇄):**
  - copia, com código novo, ou move, mantendo o código, para outra fase, grupo ou catálogo;
  - ou adiciona o processo a qualquer grupo de um modelo.
- As ações em lote do banco agora valem só para o catálogo aberto.

## Editor de processo: fase, grupo e código

- **Fase e Grupo** listam o que já existe; o grupo mostra só os grupos da fase escolhida, com a contagem de processos. Ao digitar um nome novo aparece **"＋ Criar fase / Criar grupo"**, e o editor avisa o que será criado ao salvar.
- **Regra do código** (vale para todo o banco):
  - **Automática:** segue o prefixo do grupo; grupo novo ganha sigla própria.
  - **Prefixo da fase:** ex. DES-01.
  - **Sigla do grupo:** ex. CEN-01 para "Cadastro de entidade".
  - **Fase + grupo:** ex. CAD-CEN-01.
- **Processo novo:** o código acompanha a regra enquanto você muda fase e grupo; se você digitar outro código, ele fica.
- **Processo existente:** o código não muda sozinho. O editor mostra a sugestão e o botão **"usar"**, que renomeia o código também em modelos e estimativas.

## Processos e modelos na estimativa, cada um com quantidade

- **Processo:** entra como linha, com quantidade, detalhe e minutos.
- **Modelo:** "Aplicar modelo" tem campo de **quantidade** e entra como **bloco** (cabeçalho "modelo · código · nome").
  - Mudar a quantidade do bloco multiplica todas as linhas dele.
  - Cada linha continua editável. A quantidade digitada vira a proporção daquela linha dentro do modelo, e o bloco segue multiplicando.
  - **⤫ Desagrupar** solta as linhas. **×** remove o modelo e as linhas dele.
- **Salvar como modelo** de uma demanda com blocos gera um modelo com os blocos como grupos, preservando quantidades e multiplicadores.

## Descrição e observações por demanda · recolher a tabela

- **Painel "Descrição e observações"** em cada demanda, com três campos:
  - **Descrição:** vai para o cliente, no escopo e na proposta.
  - **Critérios de aceite:** quando a demanda está pronta.
  - **Observações internas:** só a equipe vê; nunca vão para documentos do cliente.
- Fechado, o painel mostra o que está preenchido e a primeira linha da descrição.
- **Demandas antigas:** a observação (que antes ia para a proposta) é copiada para a descrição na primeira abertura, sem as "Perguntas ao cliente". Textos gerados automaticamente (Leitor de System) ficam só como observação.
- **Recolher:** ▾/▸ no cabeçalho recolhe a tabela de processos e modelos da demanda; o rodapé mostra "▸ Mostrar N linhas · M modelos". No topo, **Recolher/Expandir todas** e **Descrições: abrir/fechar todas**. Recolher funciona também com a estimativa fechada.

## Busca, etiquetas e filtros (Banco e Modelos)

- **Barra de busca** em linha própria, com contador ("3 de 80"). A busca é por palavras: todas precisam aparecer, em qualquer ordem. `#etiqueta` exige a etiqueta.
- **Etiquetas** em processos e modelos: 🏷 na linha ou no cartão, campo no editor de processo, e em lote ("🏷 Etiquetar" / "Tirar etiqueta" nos processos da tela). As etiquetas aparecem coloridas. Clicar numa etiqueta filtra; várias juntas combinam (E).
- **Filtros do Banco:** unidade de contagem, unidade de tempo (min, h, dia), fonte (Histórico/Manual) e "unidade com regra". As ações em lote valem para o que está filtrado.
- Na estimativa, as buscas de processo e de modelo também entendem `#etiqueta`.

## Unidades de medida (Parâmetros)

| Sigla | Tipo | Equivale a | Regra padrão |
|---|---|---|---|
| unid | valor (R$ por unidade) | — | — |
| min | tempo | 1 min | — |
| hr | tempo | 60 min | — |
| dia | tempo | 8 h (editável) | — |
| pct10 / pct50 / pct100 | tempo | 10 / 50 / 100 h | pacote inteiro |

- **Cadastro de novas medidas:** sigla, nome, tipo (tempo ou valor), quanto equivale (ex.: `40h`), quantidade mínima e arredondamento. Ex.: `sem` · Semana · 40h.
- **Regra da medida:** vale na estimativa sobre o total na própria medida. Ex.: 23 h em pct10 cobra 3 pacotes = 30 h. Em `unid`, a regra vale sobre a quantidade.
- **Medida de valor (`unid`):** o item entra no valor da estimativa (escopo, proposta) sem horas, e vai ao Zoho Invoice como item próprio. Não tem custo interno: a margem desse item é 100%.
- **Unidade de contagem** (entidade, desenho, módulo…) é só o rótulo do que se conta no processo; fica em campo livre.

## Célula: número + unidade de medida

- **Tempo ou valor por unidade** é um **número** (o multiplicador) com a **unidade de medida** numa lista ao lado (min, hr, dia, pct10, unid…). Vale no Banco, no editor de processo e nas linhas da estimativa.
- **Trocar a medida na lista** mantém o número: 2 + hr = 2 horas; 1 + pct10 = 10 h.
- **O número aceita atalhos e ajusta a lista sozinho:** `30m`, `1,5h`, `1h30`, `0,5d`, `2pct10`, `R$ 1.500`. Na estimativa, `2x` = 2× o tempo-padrão do processo.
- **Quantidade:** `3` ou `3un`; uma duração (`3h`) vira unidades pelo tempo de cada uma.
- **Real** (calibração): aceita `45m`, `1h30`, `0,5d`; número sozinho = minutos.
- **Linhas avulsas:** têm unidade de contagem editável e aceitam a duração direto na quantidade (`2h` → 1 × 2h) ou um valor (`R$ 800`).

## Ciclo estimado × realizado: curva de aprendizagem, aditivos e Toggl reforçado

**Curva de aprendizagem (Lei de Wright).** Em itens repetidos, o 20º sai mais rápido que o 1º. Com curva de 85%, cada vez que a quantidade dobra, o tempo por unidade cai para 85% (2ª unidade = 85% da 1ª, 4ª = 72%, 8ª = 61%).
- **Parâmetros › Curva de aprendizagem padrão (%)**: 100 = sem curva (padrão, nada muda até você ajustar).
- **Banco › Editar processo › Curva (%)**: curva própria do processo (vazio = padrão). O editor mostra o efeito em 2, 5, 10 e 20 unidades.
- Na estimativa, a linha mostra "curva 85% · −X" e a memória de cálculo soma o ganho total.
- **Fechar a estimativa congela a curva** em cada linha: mudar a curva do processo depois não altera contrato fechado. Reabrir volta a usar a curva viva. Estimativas fechadas antes deste recurso ficam congeladas sem curva.
- A calibração usa a quantidade equivalente: o tempo sugerido é o da 1ª unidade.

**Aditivos de escopo.** Botão **+ Aditivo** na barra da estimativa (funciona com a estimativa fechada).
- O aditivo é uma demanda numerada (Aditivo nº 1, 2…) com a solicitação do cliente e status **Proposto / Aprovado / Recusado**. Orça com o mesmo banco, modelos e perfil.
- Fica **fora do contrato original**: escopo, proposta, Zoho Invoice e o total da estimativa não mudam.
- **Proposto**: continua editável mesmo com a estimativa fechada.
- **Aprovado**: registra quem aprovou e por onde, congela a curva e entra no **contrato atualizado**, no cronograma, no Toggl e no Zoho Projects.
- **Termo do aditivo**: documento para imprimir/baixar com solicitação, atividades, critérios, contrato original, aditivos anteriores, este aditivo, contrato atualizado, impacto no prazo, condições de pagamento e assinaturas.
- No Resultado, o bloco **Aditivos de escopo** mostra aprovados, propostos, contrato atualizado, % das horas contratadas e (interno) a margem dos aditivos.

**Toggl: importação do realizado reforçada.** Além das tasks geradas pelo EstimaCerto, cada lançamento é reconhecido por:
- **Projeto**: nome gerado pelo EstimaCerto, nome igual ao da demanda ou que termine com ele.
- **Passo**: task exata, **número do passo** no início ("07. …") ou **código do processo** (ex.: MDL-02) na task ou na descrição. Código repetido em várias linhas divide o tempo na proporção do estimado.
- Lançamentos sem passo reconhecido ficam como **real sem passo** da demanda. Projetos de fora são listados no resumo.
- Reimportar substitui o realizado dos passos que vierem no arquivo.

**Calibração.** Novos indicadores: **viés** (real × estimado), **erro médio absoluto** (meta < 15%) e **aditivos ÷ contrato**. Nova tabela **Por estimativa**: estimado × real, desvio, margem planejada × margem real e aditivos aprovados.

## Ponte com o Gestor Diametro (ida)

O botão **Gestor ⇄** gera um pacote de execução no formato da entrada de pacotes do Gestor:

- **Estimativa → projeto** (código EC, cliente pelo nome, início e entrega do cronograma).
- **Demanda → fase**, com as datas da demanda no cronograma.
- **Passo → tarefa**, com as horas estimadas (com reserva), o prazo da fase do passo, o responsável e o "como executar" do banco nas notas. Opcional: agrupar os passos de menos de 30 min numa tarefa por demanda.
- **Aditivo aprovado → fase própria.** Os IDs são fixos (`ec-<estimativa>-<demanda>-<passo>`): reenviar só acrescenta o que é novo.

No Gestor: **Dados › Pacotes do EstimaCerto**, carregue o .json ou cole o pacote. Ele aparece no topo para revisar e só grava em **Aplicar**. Cada tarefa leva `estimaCerto:{est,dem,linhas}` para a volta (horas registradas no Gestor → coluna Real).

## Ponte com o Gestor Diametro (volta das horas)

No mesmo botão **Gestor ⇄**, seção *Trazer as horas de volta*: importe o arquivo do botão **⇄ Horas para o EstimaCerto** do Gestor (na tela do projeto ou em Dados), que traz só as tarefas e as horas do projeto. O backup completo do Gestor (**Dados › Exportar backup**) também é aceito. O EstimaCerto lê só as tarefas e os registros do projeto `ec-<estimativa>` e não guarda nada além das somas.

- Registro em tarefa de um passo → coluna **Real** desse passo.
- Registro na tarefa de "Passos curtos" → dividido entre os passos pelo estimado.
- Registro em tarefa criada à mão numa fase da estimativa → "real sem passo" da demanda.
- Registro no projeto sem tarefa → só informado, não entra em nenhum passo.
- Reimportar substitui o realizado dos passos que vierem no arquivo: não soma em dobro com o CSV do Toggl (o Gestor também envia os registros ao Toggl).
- O resumo mostra as horas por pessoa. As horas alimentam a aba Calibração.

## Montagem por pontos

Aba **Montagem**, separada das estimativas de produto, mas no mesmo banco (sincroniza com a nuvem e entra no backup).

- **Banco de montagem:** *módulos* (inferior, aéreo, torre, armário…) são a base; *eventos* (recorte, passagem de tomada, adaptação, módulo especial…) somam tempo por cima. Cada item tem peso em pontos por unidade. Mais os *fatores da obra* (pé-direito, parede fora de prumo, andar sem elevador…), que multiplicam os pontos.
- **Parâmetros:** minutos por ponto, valor do ponto, custo do montador por hora, horas/dia, montadores por equipe, reserva de risco, deslocamento e comissão padrão.
- **Orçamento da obra:** pontos, horas de montador, dias de equipe, valor fechado (pontos × valor + reserva + deslocamento), margem sobre o custo do montador e comparativo com a comissão em percentual sobre o valor dos móveis.
- **Calibração:** em cada obra, registre só os dias e o número de montadores. O minuto por ponto sugerido é a soma das horas reais dividida pela soma dos pontos das obras.
- **Ponte com o precificador (opcional):** importa a lista do projeto (JSON `{itens:[{cod,qtd}]}` ou CSV `código;quantidade`, com os mesmos códigos do banco de montagem) e exporta um pacote `tipo: "montagem"` com os dois modos de cálculo, `percentual` e `pontos`, para o precificador escolher qual usa.

## Onda 2: precificar o risco

- **Três pontos (PERT):** cada processo pode ter tempo otimista e pessimista próprios (Banco › editar processo). Sem eles, valem o provável × os fatores otimista e pessimista de Parâmetros. O preço continua saindo do tempo provável. O resultado mostra otimista, provável, pessimista, o esperado `(O + 4M + P) / 6` com o desvio e onde mora a maior incerteza.
- **Registro de riscos:** no resultado, “Registro de riscos”. Cada risco tem probabilidade × impacto em horas = valor esperado, pode ser de uma demanda ou geral (rateado pelas horas) e tem uma resposta. A reserva da estimativa pode vir dos níveis de risco por demanda (padrão) ou do registro. Riscos marcados “Cliente” aparecem no Escopo e na Proposta.
- **Classe da estimativa:** ordem de grandeza (−25% a +75%), orçamentária (−10% a +25%) ou definitiva (−5% a +10%). Mostra a faixa de compromisso e aparece no Escopo e na Proposta.
- **Monte Carlo:** desligado por padrão (Parâmetros). Mostra P50, P80, P95 e a chance de caber nas horas orçadas. Com menos de 10 estimativas com realizado, simula pelos três pontos digitados e avisa que é palpite; com 10 ou mais, reamostra o real ÷ estimado medido.

## Onda 3: vender mais

- **Três opções na proposta:** botão “Três opções”. Cada demanda entra a partir de um nível (Essencial, Profissional, Premium; nomes e descrições editáveis). A proposta premium mostra as três lado a lado, com a recomendada em destaque, os itens riscados que não entram e um botão de escolha por WhatsApp. Até o cliente escolher, os totais, o escopo, o Toggl e o Zoho usam a recomendada; depois, a escolhida.
- **Correção pelo histórico (classe de referência):** dê uma categoria à estimativa (ex.: Cozinhas). Com 3 ou mais estimativas da mesma categoria com realizado, o resultado mostra quanto elas estouraram ou sobraram e oferece aplicar o fator nas horas e no preço. O fator aplicado fica gravado na estimativa (não muda sozinho) e aparece na memória de cálculo.
- **Funil comercial (Calibração):** cada família de estimativas conta uma vez. Entra ao fechar, vira ganha ao registrar a aprovação e perdida em “Registrar perda” (com motivo). Mostra conversão em quantidade e em valor, ticket, ciclo até a aprovação, motivos de perda, conversão por categoria, classe e opção escolhida, e as propostas em aberto há mais tempo.

## Onda 4: paramétrico, capacidade e IA

- **Estimativa rápida (Arquivo):** ordem de grandeza antes do briefing detalhado. Informe categoria, número de demandas e de unidades; o modelo do histórico (regressão por demanda + por unidade com 5 ou mais estimativas fechadas; mediana com menos) dá horas, faixa e valor. “Criar estimativa de ordem de grandeza” abre uma estimativa classe ROM com esse total.
- **Cruzamento paramétrico (Resultado):** compara a estimativa detalhada com o que o histórico prevê para o mesmo porte e avisa quando ela sai da faixa.
- **Capacidade:** a carga semanal separa o comprometido (aprovadas), as propostas em aberto pesadas pela conversão do funil e a simulação da estimativa aberta, e exclui perdidas e arquivadas. O Resultado mostra o trabalho em fila e o primeiro início sem sobrecarga, com a entrega correspondente e um botão para usar essa data.
- **IA com histórico:** a revisão da estimativa recebe o real ÷ estimado dos processos usados, a classe de referência, o paramétrico, a conversão, a capacidade e os riscos registrados. Novo botão “Sugerir riscos”: riscos específicos da estimativa com probabilidade, impacto e resposta, para adicionar ao registro.
- Correção: o cronograma passou a respeitar as três opções da própria estimativa.

## Montagem: revisão de pesos (v2)

Critério: 1 ponto = 30 min de um montador, ciclo completo do item (desembalar, posicionar, nivelar, fixar, unir e regular), sem deslocamento e espera. Pesos revisados: inferior 3, aéreo 2,5, torre 4, roupeiro 5, painel 2, bancada 2, porta de correr 2, recorte 0,75, tomada 0,75, adaptação 3, especial 4, LED 1,5, eletro/cuba 1,5, regulagem final 3 por ambiente, descarga e limpeza 2 por ambiente, e o evento novo MTG-E09 gaveta ou basculante 0,5. Na migração, só mudam os itens que ainda estavam no peso antigo: o que já foi ajustado à mão fica como está.

## Zoho Invoice: orçamentos vinculados, produtos agrupados e clientes

- **Preparar Zoho (em lote):** no modal “Orçamento Zoho Invoice”, cria de uma vez os produtos agrupados que faltam (um serviço por fase do catálogo, um “Serviço técnico (hora)” e um “Itens e materiais”; já marcados os dos catálogos em uso) e cadastra ou vincula os clientes do Arquivo (cliente com o mesmo nome no Zoho é vinculado, não duplicado). Nada existente no Zoho é alterado.
- **Linhas por fase:** padrão novo; cada linha usa o produto da fase. Continuam as opções por demanda e linha única.
- **Vínculo:** o orçamento criado fica ligado à estimativa (número, status, valor). Reabrir oferece **atualizar** o mesmo orçamento (inclusive a partir de uma nova versão, que herda o vínculo) em vez de criar outro. Dá para vincular um orçamento criado direto no Zoho.
- **Status de volta:** a etiqueta “Zoho EST-… · status ↻” na barra da estimativa e o botão “Atualizar status do Zoho Invoice” no Funil conferem no Zoho: aceito ou faturado vira aprovação, recusado vira perda (com motivo a definir). Avisa quando o valor no Zoho difere do EstimaCerto.
- **Ida:** registrar aprovação ou perda no EstimaCerto oferece marcar o orçamento como aceito ou recusado no Zoho; ao criar, pode marcar como enviado.
