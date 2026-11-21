# clicker — versão `clicker1.1`

Documentação técnica gerada em 07/11/2026. Esta análise usa os arquivos principais da pasta `clicker1.1` e ignora backups com prefixo `[backup antes da coleta]`.

## O que foi encontrado

- `game.js` — 26,068 caracteres, 417 linhas, SHA-256 `7e4a7d64eb3b`
- `index.html` — 3,568 caracteres, 85 linhas, SHA-256 `99b1374c2df3`
- `style.css` — 8,191 caracteres, 110 linhas, SHA-256 `da1c9704cdf6`

## Interface detectada

Elementos de título, cabeçalho, botões e labels encontrados no HTML:

- ${s[1]} ${s[2]} [${s[5]}]
- ${u.icon} ${u.n} ${u.d} ${fmt(u.cost)} cristais
- Participar
- Não participar
- Mina de Cristais 2
- Mina de Cristais
- Habilidades
- Melhorias
- Talentos
- Missões
- Conquistas
- Mais
- Renascer
- Salvar
- Som: ligado
- Exportar save
- Importar save
- Apagar tudo
- Construções
- x1

## Controles detectados no código

- Teclas/eventos encontrados: `Enter`, `W`, `Space`

## Tecnologias e recursos detectados

- Canvas 2D
- armazenamento local
- áudio/música
- pontuação
- fase/nível
- tempo/cronômetro
- salvamento

## Funções detectadas

- fresh
- fmt
- fmtTime
- toast
- put
- accent
- add
- zone
- metaMult
- comboMult
- cps
- clickPow
- costN
- maxN
- pending
- gain
- newQ
- ev
- resize
- burst
- fxLoop
- beep
- floatText
- mine
- crystalPos
- buyGen
- buyUp
- buyTal
- useSkill
- upSkill

## Diferenças em relação à versão anterior

- `game.js` alterado: 16,862 → 26,068 caracteres; 320 → 417 linhas
- `index.html` alterado: 2,547 → 3,568 caracteres; 77 → 85 linhas
- `style.css` alterado: 6,049 → 8,191 caracteres; 99 → 110 linhas
- rótulos/elementos de interface detectados como novos: `${s[1]} ${s[2]} [${s[5]}]`, `Habilidades`, `Mais`, `Mina de Cristais 2`, `Missões`, `Som: ligado`, `Talentos`
- rótulos/elementos de interface ausentes nesta versão: `Estatísticas`, `Máx`, `Opções`, `x10`, `x100`
- funções detectadas como novas: `accent`, `add`, `beep`, `burst`, `buyTal`, `comboMult`, `crystalPos`, `ev`, `fxLoop`, `gain`, `mine`, `newQ`, `put`, `resize`, `upSkill`
- recursos/indicadores novos: Canvas 2D, áudio/música

## Controles, conteúdo e descrição manual

- Objetivo do jogo: **a confirmar após jogar**.
- Controles completos: **a confirmar após jogar**.
- Diferenças percebidas pelo jogador: **a confirmar após jogar**.
- Bugs conhecidos: **a confirmar após testar**.

## Observação

Este documento foi gerado por análise dos arquivos e não substitui um teste manual. Diferenças de jogabilidade podem existir mesmo quando os arquivos parecem semelhantes.
