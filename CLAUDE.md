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

**Layout:** `.shell` é um grid com o painel lateral (`.side`) e a coluna central (`main`). Abaixo de 760px o painel vira uma faixa no topo. A página não pode ter rolagem horizontal; tabelas largas ficam dentro de `.tbl-wrap`.

**Views:** cada view é um `<div class="view">` dentro de `main` (`#view-inicio`, `#view-sites`, `#view-briefing`). Para criar uma view, adicione o `div`, um botão com `data-view` e `id="nav-<nome>"` no menu e uma entrada em `VIEWS` (nome → hash). O menu lateral alterna entre elas pela função `ativar()`, e `rota()` aplica o hash da URL. Botões do menu com `data-cat` filtram os projetos da home; botões com `data-view` abrem uma view.

**Dados**, todos em constantes no topo do `<script>`:

| Constante | O que é | Como alterar |
|---|---|---|
| `PROJETOS` | Projetos listados na home (nome, descrição, categoria, tipo, fonte, data, url) | Adicionar um item; a categoria nova aparece sozinha no menu |
| `ALERTAS` | Cards de alerta da home. `nivel` é `critico` ou `atencao`; `projeto` liga ao projeto de origem; `view` liga a uma view interna | Adicionar um item |
| `SITES` | Retrato da lista do ClickUp com os sites em criação (id, nome, etapa, responsável, vencimento, dias de atraso, horas na etapa atual) | Substituir pelo retrato novo |
| `BRIEFINGS` | Retrato dos briefings estratégicos abertos (id, cliente, squad, responsável, início, vencimento, dias até vencer, último comentário) | Substituir pelo retrato novo |
| `PROXIMO` | Dias até o vencimento para contar como próximo (3) | Ajustar o valor |
| `LIMITE` | Horas máximas aceitas por tipo de etapa antes de marcar em vermelho | Ajustar os valores |

Os três alertas de Web Sites são calculados a partir de `SITES` e inseridos em `ALERTAS` com `unshift`; não são escritos à mão.

## Dados do ClickUp

A view Web Sites usa a lista **Onboard Site** (id `901328079778`, espaço Reprotel | Operacional). Os dados são um retrato fixo, sem atualização automática. Para atualizar:

1. Buscar as tarefas abertas da lista, sem subtarefas (nome, status, responsável, vencimento).
2. Buscar o tempo em status de cada tarefa e usar `current_status.since`.
3. Recalcular por site: `horas` = horas corridas desde `since`; `atraso` = dias entre hoje e o vencimento, no fuso America/Sao_Paulo (positivo = vencido).
4. Trocar `SITES` e atualizar as datas fixas no texto: a nota de fonte no fim da view e o campo `data` dos alertas.

Classificação das etapas (função `dono()`): `to do` é fila; etapas com "cliente" ou "domínio" dependem do cliente; "clarity" e "pós-publicação" são esperas programadas; o resto é etapa do time. Os limites em `LIMITE` (72h time, 168h cliente e Clarity, 720h pós-publicação) foram definidos por nós, não vêm do ClickUp.

A view Briefing (menu Conteúdo) usa a view do ClickUp `e1fq-198993`: tarefas "01 - Briefing Estratégico" da lista Onboard (id `15713331`). Todas têm o mesmo nome, então o cliente vem do campo personalizado **Central de Clientes (Space)** (tipo tasks; usar o `name` do primeiro item, sem o emoji). Para atualizar: buscar as tarefas pela view, abrir cada uma com os campos personalizados, e recalcular `dias` = dias de hoje até o vencimento no fuso America/Sao_Paulo (negativo = vencido). `nota` é o campo "Comentários Reprotel". Os alertas de briefing são calculados a partir de `BRIEFINGS`.

Os alertas do projeto Intel de Produção em `ALERTAS` foram copiados à mão do relatório em 21/11/2026 e também não se atualizam.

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
