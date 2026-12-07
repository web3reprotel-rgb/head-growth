# Head Growth

Plataforma interna da Reprotel que centraliza, em uma única página, os projetos criados no Claude e as views de análise do time (alertas, criação de sites). Todo o texto da interface é em português do Brasil.

## Estrutura

- `head-growth/index.html` — a plataforma inteira: HTML, CSS e JS em um único arquivo, sem build, sem dependências além das fontes do Google Fonts.

A página é publicada como Artifact do Claude em https://claude.ai/artifact/HseYzsUyE5iGwQpyr1AANV. Para atualizar esse mesmo link, publique `head-growth/index.html` passando essa URL; publicar sem ela cria outro artifact.

## Formato do arquivo

O arquivo segue o contrato de Artifact, então **não** tem `<!DOCTYPE>`, `<html>`, `<head>` nem `<body>`: começa direto em `<title>`, `<meta>`, `<link>` e `<style>`, depois o conteúdo e um `<script>` no fim. Para abrir localmente, envolva o conteúdo em um esqueleto HTML mínimo.

Restrições que valem dentro do Artifact:

- Scripts externos só de cdnjs, jsDelivr, unpkg, cdn.tailwindcss.com ou code.jquery.com, com versão exata. Estilos externos só do Google Fonts. Todo o resto vai inline.
- Não há `alert`/`confirm`/`prompt`, `window.print`, download por link nem iframe de outros sites. Links externos usam `<a href target="_blank" rel="noopener">`.
- Navegação entre views só por hash simples (`#web-sites`), nunca `#/caminho` nem query string.
- Para esconder elementos use o atributo `hidden` (`el.hidden = true`), não `style.display`.

## Organização do código

A página publicada evoluiu em outras sessões além do que este arquivo descrevia. Antes de publicar, leia sempre a versão que está no ar: se ela for mais nova que o repositório, parta dela, senão o trabalho de outra sessão é sobrescrito.

**Arquivos do artifact:** `index.html` (este repositório) e `intel.html`, uma cópia do painel Intel de Produção que só existe no artifact e é carregada dentro de Conteúdo. Publicar só o `index.html` mantém o `intel.html`. O artifact declara a capacidade `mcp` com o ClickUp, usada pelo botão Atualizar dos painéis; não passar `capabilities` no publish mantém essa declaração.

**Layout:** `.shell` é um grid com o painel lateral (`.side`) e a coluna central (`main`). Abaixo de 760px o painel vira uma faixa no topo. A página não pode ter rolagem horizontal; tabelas largas ficam dentro de `.tbl-wrap`.

**Views:** `#view-inicio`, `#view-sites` (com abas internas), `#view-conteudo` e `#view-pasta`. A função `mostrar()` alterna entre elas e `rota()` aplica o hash da URL (`#web-sites`, o `id` de um item de `CONTEUDO`, ou o `id` de um projeto).

**Conteúdo:** o submenu é gerado a partir de `CONTEUDO`. Cada item abre de um de três jeitos, decididos em `abrirConteudo()`:

- `modos` preenchido: mostra abas do `intel.html` numa moldura.
- `painel: "<chave>"`: monta um painel de lista a partir de `PAINEIS[chave]` (dados em `LISTAS`), com botão Atualizar que lê o ClickUp.
- `onb: "<chave>"`: painel do Onboard (Briefing, Social ID). `abreOnb(chave)` cria dentro de `#onb-painel` o mesmo painel de Próximos entregáveis de Web Sites (`montaProx(PROX_CFG[chave])`) e, abaixo, a tabela de comentários (`tabelaOnb(chave)`).

**Painel de próximos entregáveis:** `montaProx(cf)` e `atualizarProx(btn, msg, cf)` servem a Web Sites e aos painéis do Onboard. Cada uso é uma entrada em `PROX_CFG` (fonte dos dados, elemento raiz, rótulos, limites de dias `muito`/`prox`, chave do `localStorage`). Para outro acompanhamento por vencimento, crie uma entrada nova em vez de copiar a função.

**Dados principais** (constantes no `<script>`):

| Constante | O que é |
|---|---|
| `PROJETOS` | Projetos listados na home e nas pastas de Categorias |
| `ALERTAS` | Alertas escritos à mão. A home junta `alertasSites()`, `alertasBriefing()` e `ALERTAS` em `renderAlertas()` |
| `SITES`, `LISTAS` | Retratos das listas do ClickUp usados por `PAINEIS` (sites, extras, blog) |
| `PAINEIS` | Configuração de cada painel de lista: id da lista, ordem dos status, fases, regra de atraso |
| `PROX` | Retrato da view de vencimento de Web Sites (id, nome, status, entrega) |
| `ONB` | Painéis do Onboard. Cada chave tem nome, hash, nome da tarefa, `src` (view, data e retrato) e `extra` (squad, responsável e último comentário por id) |
| `PROX_CFG` | Configuração de cada painel de próximos entregáveis. Nos painéis do Onboard, muito próximo = 3 dias e próximo = 7 dias |

## Dados do ClickUp

- **Web Sites:** lista Onboard Site (id `901328079778`).
- **Extras:** lista Ads | SM - Arte Extra (id `900700974071`). **Blog:** lista WEB - Blog (id `13711713`).
- **Extras, indicador "Abertas na última semana":** tarefas criadas nos 7 dias até a data dos dados, concluídas incluídas, comparadas com os 7 dias anteriores. Os dados ficam em `CRIADAS_EXTRAS`; o botão Atualizar recalcula com `buscaCriadas()`, que ordena a lista por criação e lê a data em `data.time_mgmt.date_created` (operador `task.get_many`). Extras e Blog têm datas de leitura próprias (`DADOS_EXTRAS_DE`, `DADOS_LISTAS_DE`).
- **Extras, "Tarefas abertas por semana em <mês>":** limite de `LIMITE_EXTRAS` (3) tarefas abertas por semana, somando todos os clientes. Uma barra por semana do mês (01–07, 08–14, 15–21, 22 até o fim) com as tarefas abertas naquela semana ("N tasks" em cima), linha tracejada "Limite 3"; barra acima do limite em vermelho; semanas que ainda não chegaram ficam vazias. Formato pedido pelo usuário em desenho: não trocar por acumulado nem por dia. O cliente (na dica) é o começo do nome da tarefa, até o primeiro "|" (ou " - "). `buscaCriadas()` lê desde o dia 1º do mês ou 13 dias atrás, o que vier antes.
- **Alterações** (item de `CONTEUDO` com `alt: true`, `montaAlt()`, dados em `ALT`): tarefas que já passaram por "alterar texto" e "alterar / arte" nas listas Ads & Emkt | Arte Plan. (id `901323984458`) e Arte Extra, abertas + concluídas desde 01/11/2026. Vem do tempo em status (`clickup_get_bulk_tasks_time_in_status`), que não informa quantas vezes a tarefa entrou no status; "2 vezes ou mais" = passou por texto e por arte. O ranking "Designers com mais alterações de arte" vem de `ALT.designers` (nome, total de tarefas, quantas voltaram para arte, minutos em alteração); o designer é o campo `[Squad] Design` (id `f50123ae-6c6d-403e-b59c-b0bdef4d7d5d`), lido com `task.get_many` e a query `tasks[*].{id: object_id, d: data.fields[?field_id=='<id>'].value | [0]}` (sem query a resposta é truncada). Retrato fixo, sem botão Atualizar. A lista Cont. Plan não entrou porque não foi achada pelo nome; falta o id.
- **Briefing:** view `e1fq-198993`, tarefas "01 - Briefing Estratégico" da lista Onboard (id `15713331`).
- **Social ID:** view `e1fq-229493`, tarefas "03- Criação do social ID" da mesma lista Onboard.

Para outra etapa do Onboard: crie uma chave em `ONB` e um item em `CONTEUDO` com `onb: "<chave>"`. Os alertas da home saem sozinhos de `alertasOnb()`.

Os painéis se atualizam pelo botão Atualizar, que lê o ClickUp com o acesso de quem está vendo a página.

Nos painéis do Onboard todas as tarefas têm o mesmo nome, então o cliente vem do campo personalizado **Central de Clientes (Space)** (tipo tasks; usar o `name` do primeiro item, sem o emoji). Esse campo não vem na busca usada pelo botão Atualizar, então:

- Os nomes lidos do campo ficam em `ONB[chave].src.dados` e são reaproveitados por id. Para tarefa nova, o botão usa o nome da tarefa-raiz do onboard, que é o nome do cliente.
- `extra` (squad, responsável, campo Comentários Reprotel) só muda regravando o retrato: buscar as tarefas pela view, abrir cada uma com os campos personalizados e trocar `src`, `extra` e `extraTxt`. No Social ID o campo de comentário guarda o histórico inteiro, uma linha por data; usar só a primeira linha (a mais recente).

## Regras de conteúdo

- Todo número mostrado vem de dado real (ClickUp ou um projeto listado). Não inventar alertas nem métricas; se o dado não existe, dizer que falta.
- Valores vindos de dados entram na página com `textContent`, nunca `innerHTML`.
- Cada alerta informa a origem e a data do dado.

## Design

Visual baseado na interface do Reprotel OS: tema escuro por padrão, painel lateral flutuante, cartões arredondados, vermelho como cor de destaque.

- Todas as cores são tokens em `:root` (tema escuro). O tema claro redefine os mesmos tokens em `@media (prefers-color-scheme: light)` com `:root:not([data-theme="dark"])` e de novo em `:root[data-theme="light"]`. Ao criar um token, defina-o nos três blocos.
- `--accent` é a cor da marca. `--crit` e `--warn` são cores de estado (crítico, atenção) e não substituem o accent.
- Fontes: Outfit para marca, títulos e números grandes; Inter para o resto.
- Componentes existentes: `.card`, `.tile`, `.alerta`, `.sev`, `.row`, `.dono`, tabelas dentro de `.tbl-wrap`. Reutilizar antes de criar outros.
- Colunas numéricas usam `.num` (alinhadas à direita, algarismos tabulares); valores acima do limite usam `.over`.

## Verificação

Não há testes. Depois de alterar o script, extraia o conteúdo do `<script>` e rode `node --check`. Para mudanças visuais, renderize em 1300px e 400px de largura e confirme que não há rolagem horizontal.

## Git

Repositório: `web3reprotel-rgb/head-growth`, branch `main`.
