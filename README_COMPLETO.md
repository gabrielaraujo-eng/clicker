# clicker — versão `clicker2.0`

Documentação técnica gerada em 07/11/2026. Esta análise usa os arquivos principais da pasta `clicker2.0` e ignora backups com prefixo `[backup antes da coleta]`.

## O que foi encontrado

- `game.js` — 34,452 caracteres, 537 linhas, SHA-256 `3efe4eef9707`
- `index.html` — 3,776 caracteres, 86 linhas, SHA-256 `59467dcf4c27`
- `style.css` — 9,207 caracteres, 123 linhas, SHA-256 `7849149a32cb`

## Interface detectada

Elementos de título, cabeçalho, botões e labels encontrados no HTML:

- ${s[1]} ${s[2]} [${s[5]}]
- ${u.icon} ${u.n} ${u.d} ${fmt(u.cost)} cristais
- Participar
- Não participar
- Mina de Cristais 3D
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
- WebGL
- Three.js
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

- `game.js` alterado: 26,068 → 34,452 caracteres; 417 → 537 linhas
- `index.html` alterado: 3,568 → 3,776 caracteres; 85 → 86 linhas
- `style.css` alterado: 8,191 → 9,207 caracteres; 110 → 123 linhas
- rótulos/elementos de interface detectados como novos: `Mina de Cristais 3D`
- rótulos/elementos de interface ausentes nesta versão: `Mina de Cristais 2`
- funções detectadas como novas: `M`, `build`, `fit`, `init3d`, `loop`, `place`, `pulse`
- recursos/indicadores novos: Three.js, WebGL

## Controles, conteúdo e descrição manual

- Objetivo do jogo: **a confirmar após jogar**.
- Controles completos: **a confirmar após jogar**.
- Diferenças percebidas pelo jogador: **a confirmar após jogar**.
- Bugs conhecidos: **a confirmar após testar**.

## Observação

Este documento foi gerado por análise dos arquivos e não substitui um teste manual. Diferenças de jogabilidade podem existir mesmo quando os arquivos parecem semelhantes.
