# Clicker

> jogo incremental de mineração de cristais, criado por [Gabriel Lúcio de Araújo](https://github.com/gabrielaraujo-eng).
![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/clicker)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/clicker)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/clicker)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/clicker)

<p align="center">
  <a href="https://gabrielaraujo-eng.github.io/clicker/">
    <img src="./assets/clicker-banner.png" alt="Banner de Clicker" width="100%" />
  </a>
</p>

<p align="center"><strong><a href="https://gabrielaraujo-eng.github.io/clicker/">▶ Jogar Clicker</a></strong></p>

**Clicker** transforma cliques em uma operação de mineração. Extraia cristais, compre construções, use habilidades, renasça para obter essências e aumente a produção automática.

## Jogar

- **[Abrir a versão publicada](<https://gabrielaraujo-eng.github.io/clicker/>)**
- **[Ver o código no GitHub](https://github.com/gabrielaraujo-eng/clicker)**
- **[Abrir o Arcade Gabriel](https://gabriel-lucio-arcade-c27ec.web.app/)**

A versão atual identificada neste repositório é **2.3** e permanece na raiz do projeto.

## O que foi melhorado nesta separação

Esta versão foi organizada como um projeto independente a partir do jogo publicado, mantendo a versão atual na raiz e o histórico em pastas próprias. Além da documentação própria, foram ajustados:

- título, descrição, autoria e URL canônica para o novo repositório;
- metadados de tema e compartilhamento para navegadores e redes sociais;
- documentação de controles, compatibilidade e arquitetura;
- workflow preparado para publicação no GitHub Pages;
- banner e favicon próprios do jogo;
- remoção dos arquivos de coleta de dados e dos backups técnicos.

**Clicker** preserva as funcionalidades centrais do jogo: mineração manual e automática, construções, melhorias, habilidades, renascimento, essências, câmera 3D e progressão incremental.

Na versão **2.1**, a importação e o carregamento de saves validam a versão, o schema, os tipos, os limites numéricos e as listas de progresso antes de aplicar os dados. Saves antigos sem versão passam por uma migração explícita; um backup do último save válido é mantido no armazenamento local para recuperação quando o save principal estiver corrompido.

Na versão **2.2**, o Three.js r128 é carregado com integridade Subresource Integrity (SRI), `crossorigin` e uma cópia local em [`vendor/three.r128.min.js`](./vendor/three.r128.min.js). Se o CDN falhar ou o recurso não passar na verificação, o jogo tenta automaticamente a cópia local e mostra uma mensagem recuperável se ambas as fontes estiverem indisponíveis.

Na versão **2.3**, o canvas 3D permanece como visualização, mas a mineração também pode ser operada pelo botão DOM **Minerar cristal**. O estado textual do banco, produção e combo fica sempre disponível, e eventos importantes são anunciados em uma região `aria-live`.

## Controles

| Ação | Teclado e mouse | Touch |
| --- | --- | --- |
| Minerar cristal | clicar no cristal | tocar no cristal |
| Girar o cenário | arrastar | arrastar na tela |
| Aproximar ou afastar | rolar o mouse | gesto de pinça quando disponível |
| Minerar rapidamente | `Espaço` | botão de mineração |
| Habilidades | `Q`, `W` e `E` | botões da interface |
| Comprar construções | teclas `1` a `8` ou botões | tocar no item |

O ciclo de renascimento reinicia cristais, construções e melhorias e concede essências, que aumentam a produção futura.

## Rodar localmente

O projeto não precisa de build nem de dependências instaladas. Sirva a pasta por HTTP para que os recursos do navegador funcionem normalmente:

```bash
python3 -m http.server 8000
```

Depois abra <http://localhost:8000>. Também é possível usar qualquer servidor estático, como o Live Server do VS Code. Abrir o arquivo diretamente com `file://` pode limitar alguns recursos do navegador.

## Stack

- HTML, CSS e JavaScript client-side; [Three.js r128](https://threejs.org/) para o cristal e o cenário 3D; armazenamento local quando oferecido pelo jogo.
- Interface, regras e fluxo principal executados no cliente;
- workflow do GitHub Actions preparado para o GitHub Pages.

Não há backend próprio neste repositório.

## Estrutura

```text
.
├── index.html                 # versão atual do jogo (2.3)
├── assets/                    # banner e favicon do projeto
├── vendor/                   # dependências locais de fallback
├── versoes-antigas/           # versões históricas preservadas
├── README.md                  # documentação do projeto
└── .github/workflows/pages.yml # publicação no GitHub Pages
```

## Privacidade e dados locais

O jogo não envia cliques, progresso ou dados pessoais para serviços externos. O progresso que o jogo salvar fica no armazenamento local do navegador. O repositório não contém o bloco de coleta de atividade, ranking ou envio de estatísticas que existia em versões anteriores.

## Roadmap

- separar CSS e JavaScript em módulos menores sem alterar a experiência atual;
- adicionar testes de fumaça para a abertura e o fluxo principal;
- revisar o carregamento das dependências CDN e oferecer uma estratégia offline;
- melhorar acessibilidade de menus, diálogos e indicadores da interface;
- adicionar uma página de changelog para as próximas versões.

## Jogos relacionados

- [Aethra Online](https://github.com/gabrielaraujo-eng/aethra-online)
- [Bastião 3D](https://github.com/gabrielaraujo-eng/bastiao-3d)
- [SuperMauricio](https://github.com/gabrielaraujo-eng/super-mauricio)
- [Xadrez](https://github.com/gabrielaraujo-eng/xadrez)
- [Cassino Pixel](https://github.com/gabrielaraujo-eng/cassino-pixel)
- [5h no Banheiro](https://github.com/gabrielaraujo-eng/5h-no-banheiro)

## Créditos

Criado por **Gabriel Lúcio de Araújo**. A versão publicada neste repositório é a referência atual desta separação. Os créditos e links do autor também estão disponíveis dentro do jogo quando aplicável.

## Histórico de versões

As versões antigas preservadas foram organizadas em [`versoes-antigas/`](./versoes-antigas/), cada uma em sua própria pasta. A versão atual permanece na raiz e continua sendo a referência publicada.

- `clicker1.0`
- `clicker1.1`
- `clicker2.0` — versão preservada antes da validação de saves.
- **2.1** — validação e normalização de saves, migração explícita e backup do último save válido.
- `clicker2.1` — versão preservada antes do fallback do Three.js.
- **2.2** — SRI no CDN, fallback local do Three.js e estado de erro recuperável.
- `clicker2.2` — versão preservada antes da alternativa acessível ao gameplay.
- **2.3** — controle DOM de mineração, estado textual persistente e anúncios `aria-live`.
