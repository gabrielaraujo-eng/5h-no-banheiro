# 5h no Banheiro

> jogo de sobrevivência escolar com furtividade, tensão e humor, criado por [Gabriel Lúcio de Araújo](https://github.com/gabrielaraujo-eng).
![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/5h-no-banheiro)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/5h-no-banheiro)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/5h-no-banheiro)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/5h-no-banheiro)

<p align="center">
  <a href="https://gabrielaraujo-eng.github.io/5h-no-banheiro/">
    <img src="./assets/5h-no-banheiro-banner.png" alt="Banner de 5h no Banheiro" width="100%" />
  </a>
</p>

<p align="center"><strong><a href="https://gabrielaraujo-eng.github.io/5h-no-banheiro/">▶ Jogar 5h no Banheiro</a></strong></p>

**5h no Banheiro** coloca você em uma cabine durante a madrugada da escola. Observe a divisória, reaja no momento certo e aguente do meio da noite até o sinal das cinco da manhã sem ser gravado.

## Jogar

- **[Abrir a versão publicada](<https://gabrielaraujo-eng.github.io/5h-no-banheiro/>)**
- **[Ver o código no GitHub](https://github.com/gabrielaraujo-eng/5h-no-banheiro)**
- **[Abrir o Arcade Gabriel](https://gabriel-lucio-arcade-c27ec.web.app/)**

A versão atual identificada neste repositório é **boi2.5** e permanece na raiz do projeto.

## O que foi melhorado nesta separação

Esta versão foi organizada como um projeto independente a partir do jogo publicado, mantendo a versão atual na raiz e o histórico em pastas próprias. Além da documentação própria, foram ajustados:

- título, descrição, autoria e URL canônica para o novo repositório;
- metadados de tema e compartilhamento para navegadores e redes sociais;
- documentação de controles, compatibilidade e arquitetura;
- estados essenciais expostos em texto, anúncios para leitores de tela e foco de teclado entre telas;
- rolagem segura e layout responsivo para menus, ficha, história e resultado em telas pequenas;
- botão touch explícito e acessível para a ação de tapa durante a partida;
- checkpoint versionado que restaura o estado completo da partida ao continuar;
- validação defensiva e limpeza automática de saves inválidos no armazenamento local;
- workflow preparado para publicação no GitHub Pages;
- banner e favicon próprios do jogo;
- remoção dos arquivos de coleta de dados e dos backups técnicos.

**5h no Banheiro** preserva as funcionalidades centrais do jogo: O jogo preserva o ciclo de sobrevivência por horário, a observação da divisória, o evento do celular, o tapa de reação e as telas de regras e resultado.

## Controles

| Ação | Teclado e mouse | Touch |
| --- | --- | --- |
| Olhar para os lados | mover o mouse ou `A`/`D` | arrastar na tela |
| Voltar para a porta | `S` ou seta para baixo | gesto equivalente |
| Dar o tapa | clique ou `Espaço` | botão **Dar o tapa** |
| Regras | botão **Regras da Escola** | botão na interface |

O objetivo é sobreviver do **12 AM ao 5 AM** sem deixar o colega gravar você. O jogo pode ser jogado diretamente no navegador, sem instalação.


## Stack

- HTML, CSS e JavaScript client-side; Web APIs do navegador para mouse, teclado e áudio; recursos gráficos locais.
- Interface, regras e fluxo principal executados no cliente;
- workflow do GitHub Actions preparado para o GitHub Pages.

Não há backend próprio neste repositório.

## Estrutura

```text
.
├── index.html                 # versão atual do jogo
├── assets/                    # banner e favicon do projeto
├── versoes-antigas/           # versões históricas preservadas
├── README.md                  # documentação do projeto
└── .github/workflows/pages.yml # publicação no GitHub Pages
```

## Privacidade e dados locais

O jogo não envia pontuação, vídeo, atividade ou dados pessoais para serviços externos. A experiência acontece no navegador durante a partida. O repositório não contém o bloco de coleta de atividade, ranking ou envio de estatísticas que existia em versões anteriores.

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
- [Clicker](https://github.com/gabrielaraujo-eng/clicker)
- [Xadrez](https://github.com/gabrielaraujo-eng/xadrez)
- [Cassino Pixel](https://github.com/gabrielaraujo-eng/cassino-pixel)

## Créditos

Criado por **Gabriel Lúcio de Araújo**. Com colaboração de **Jaco**. A versão publicada neste repositório é a referência atual desta separação. Os créditos e links do autor também estão disponíveis dentro do jogo quando aplicável.

## Histórico de versões

As versões antigas preservadas foram organizadas em [`versoes-antigas/`](./versoes-antigas/), cada uma em sua própria pasta. A versão atual permanece na raiz e continua sendo a referência publicada.

- `boi2.5` (atual)
- `boi2.5-antes-correcao-inicio` (snapshot anterior à correção do início de nova partida)
- `boi2.4` (snapshot anterior à validação de save adulterado)
- `boi2.3` (snapshot anterior ao checkpoint completo)
- `boi2.2` (snapshot anterior à correção do controle touch)
- `boi2.1` (snapshot anterior à correção de telas pequenas)
- `boi2.0` (snapshot anterior à revisão de acessibilidade)
- `boi1.0`
- `boi1.1`
- `jaco`
