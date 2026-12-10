<img src="banner.jpg" alt="RuneShell — O Grimório do Terminal" width="100%">

# RuneShell — O Grimório do Terminal

Um jogo educacional em que comandos de Linux são feitiços e o mundo é o desenho ao vivo de um sistema de arquivos simulado. Quem nunca abriu um terminal aprende resolvendo problemas, e não decorando comandos.

Por Guilherme Daflon. Projeto pessoal de estudo de produto, design de jogo e arquitetura de software. Este repositório apresenta o projeto e as decisões; o código do jogo fica em um repositório privado enquanto o jogo não é lançado.

> **Em resumo**
> - **O problema:** quem chega a uma equipe de tecnologia sem saber usar o terminal trava nas primeiras tarefas, e os tutoriais ensinam comandos soltos, sem um motivo para usá-los.
> - **A proposta:** um RPG no navegador. O jogador digita comandos reais num grimório e o Pingo, a última gota de tinta mágica, obedece ao pé da letra no mundo.
> - **O estado atual:** a primeira parte do Capítulo 1 está jogável, com quatro missões, tutorial, dicas e mapa. Ainda não foi testada com jogadores.
> - **A regra que sustenta tudo:** só o terminal altera o estado. O mundo e as missões apenas reagem, e por isso o núcleo roda inteiro nos testes, sem navegador.

**Sumário:** [O problema](#1-o-problema) · [A proposta](#2-a-proposta) · [O jogo hoje](#3-o-jogo-hoje) · [Arquitetura](#4-arquitetura) · [Estrutura do código](#5-estrutura-do-código) · [Dialeto do shell](#6-dialeto-do-shell) · [Decisões e trade-offs](#7-decisões-e-trade-offs) · [Onde a IA entrou](#8-onde-a-ia-entrou) · [Stack](#9-stack) · [Próximos passos](#10-próximos-passos)

## 1. O problema

O primeiro contato com o terminal costuma ser o pior momento de quem começa em tecnologia. A tela é preta, os erros vêm em inglês e não há nada para ver além de texto. Os cursos mais comuns apresentam uma lista de comandos e pedem para repeti-los, sem uma situação que dê motivo para usar cada um.

O resultado é decorar `cd` e `ls` sem entender o que é estar numa pasta, e travar no primeiro `No such file or directory`.

## 2. A proposta

O jogador é o estagiário do Arquimago Sudo, que apagou o grimório inteiro com um feitiço que copiou sem ler. A tinta escorreu para as cavernas. Sobrou o Pingo, a última gota, que só age quando alguém escreve no grimório.

| Princípio | Como aparece no jogo |
| --- | --- |
| O comando tem efeito real | O `ls` acende a sala, o `cat` lê o bilhete, o `cd` leva o Pingo para outra sala. Não existe senha que dispara uma animação |
| Aprender pelo problema | Cada missão cria a necessidade do comando. O `pwd` só aparece quando o jogador se perde num labirinto |
| O erro é o do Linux | A mensagem de erro é a mesma do terminal de verdade. A piada fica numa linha separada, na voz do Pingo |
| A ajuda vem em degraus | Primeiro o que observar, depois qual feitiço serve, por último como escrever |
| Ganhar habilidades | O prompt completo, o mapa e a bússola são recompensas, não estão disponíveis desde o início |

A catástrofe da história é a própria lição: não rode o que você não entende.

## 3. O jogo hoje

<p>
  <img src="midia/01-tela-inicial.jpg" alt="Tela inicial com o título em runas" width="49%">
  <img src="midia/05-feitico-cat.jpg" alt="O feitiço cat lendo o bilhete do Arquimago" width="49%">
</p>
<p>
  <img src="midia/07-mapa-e-pwd.jpg" alt="O mapa encontrado e o pwd marcando onde o jogador está" width="49%">
  <img src="midia/09-relatorio.jpg" alt="Relatório do estagiário ao final do capítulo" width="49%">
</p>

▶ [Vídeo de um minuto com a primeira parte do capítulo](midia/RuneShell-gameplay.mp4)

- **Abertura:** tela inicial em que o título se traduz das runas, e seis quadros de história.
- **Quatro missões encadeadas:** iluminar o fundo da caverna, ler o bilhete do Arquimago, achar a fenda oculta (`ls -a`) e sair do labirinto do eco (`pwd`).
- **O prompt começa como `$`, sem caminho.** O labirinto dá um motivo real para o `pwd`, e o prompt completo vem como recompensa.
- **O grimório é um livro aberto:** terminal na página esquerda e um feitiço por vez na direita. As páginas estão num alfabeto rúnico próprio e se traduzem no primeiro uso com sucesso, com as variações de cada comando.
- **Feitiço em três tempos:** o Pingo cospe uma gota, o nome do comando se escreve em runas sobre o alvo e solta fagulhas. O círculo de conjuração fica para a conclusão de cada missão.
- **A árvore de pastas vira movimento:** a câmera desce ao entrar numa pasta e sobe ao voltar.
- **Primeiro minuto guiado** pelo Pingo, e depois dicas em três degraus: pelo botão, depois de dois erros seguidos ou de um tempo parado.
- **Mapa como habilidade encontrada:** desenha os lugares visitados e só marca "você está aqui" depois de um `pwd`.
- **Relatório do estagiário** ao final, com os comandos aprendidos.

A arte é de conceito: sprites de poucos pixels desenhados no próprio código. Ainda não há som nem progresso salvo.

## 4. Arquitetura

```mermaid
flowchart LR
    J["Jogador digita no grimório"] --> T["Terminal (xterm.js)"]
    T --> S["Shell simulado: tokenizador e comandos"]
    S --> V["Sistema de arquivos em memória"]
    S --> E["Barramento de eventos"]
    V --> M["Missões: predicados sobre o estado"]
    E --> W["Mundo (Phaser): Pingo, salas, feitiços"]
    E --> G["Livro: páginas, mapa, dicas"]
    M --> E
```

| Componente | Responsabilidade |
| --- | --- |
| Sistema de arquivos | Árvore em memória com pastas, arquivos e ocultos. Nenhum comando do jogador toca arquivos reais |
| Shell simulado | Separa a linha em palavras, respeita aspas, recusa o que ainda não existe e chama o comando |
| Comandos | Um módulo por comando (`pwd`, `ls`, `cd`, `cat`, `rm`, `clear`, `help`), com as mensagens de erro do Linux |
| Sessão | Guarda o lugar atual, os fatos observados (listou, leu, visitou) e as missões em sequência |
| Missões | Predicados sobre o estado: existe, não existe, está em, listou, leu. Aceitam caminhos diferentes para a mesma solução |
| Conteúdo | Capítulo, páginas do grimório e textos como dados, sem regra de jogo |
| Interface | Mundo, livro, guia e tela inicial. Só reagem a eventos; nunca alteram o estado |

## 5. Estrutura do código

O código é privado por enquanto. A árvore mostra como ele está organizado.

```text
runeshell/
├── src/
│   ├── core/              núcleo sem interface
│   │   ├── vfs.ts         sistema de arquivos em memória
│   │   ├── parse.ts       tokenizador e aspas
│   │   ├── commands.ts    pwd, ls, cd, cat, rm, clear, help
│   │   ├── session.ts     estado do jogo, fatos, armadilhas, habilidades
│   │   ├── mission.ts     missões como predicados sobre o estado
│   │   ├── events.ts      barramento de eventos
│   │   └── gloss.ts       traduções do Pingo para as mensagens de erro
│   ├── content/
│   │   ├── capitulo1.ts   mundo, missões, dicas, abertura e final do capítulo 1
│   │   └── sala-viva.ts   páginas do grimório e cenário usado nos testes
│   └── ui/
│       ├── terminal.ts    terminal (xterm.js)
│       ├── world.ts       caverna, Pingo, feitiços e câmera (Phaser)
│       ├── grimoire.ts    livro, páginas rúnicas e mapa
│       ├── guide.ts       balões, bilhete do objetivo e dicas
│       ├── intro.ts       tela inicial, história e relatório
│       ├── runes.ts       alfabeto rúnico
│       └── sprites.ts     sprites desenhados em código
├── tests/                 56 casos do núcleo e do capítulo, sem navegador
└── docs/
    ├── adr/               registros de decisão
    ├── roteiro-de-teste.md
    └── midia/
```

## 6. Dialeto do shell

O shell é simulado e cobre só o que está listado aqui. As mensagens de erro copiam as do Linux de propósito, em inglês.

| Comando | Suportado | Ainda não |
| --- | --- | --- |
| `pwd` | sem opções | `-L`, `-P` |
| `ls` | `-a`, `-l`, vários caminhos | demais opções |
| `cd` | caminho, `..`, `~`, sem argumento | `cd -` |
| `cat` | um ou mais arquivos | leitura da entrada padrão, opções |
| `clear` | limpa a tela | |
| `help` | lista os comandos do grimório | ajuda por comando |
| `rm` | um ou mais arquivos | `-r`, `-f`, `-i` |

O `rm` existe no núcleo e tem testes, mas fica fora da primeira parte do capítulo: cada capítulo declara os comandos que oferece.

Aspas simples, aspas duplas e barra invertida funcionam. Variáveis, curingas, pipes e redirecionamento ainda não existem: ao encontrar `|`, `>`, `<`, `*`, `?`, `&`, `;` ou `$` fora de aspas, o shell avisa com uma mensagem iniciada por `runeshell:` e não executa nada.

No `ls -l`, tipo, tamanho e nome são reais. Permissões, dono e data são fixos, porque o mundo simulado ainda não tem esses conceitos.

## 7. Decisões e trade-offs

**Navegador em vez de engine.** Jogar por um link elimina instalação, e um terminal em HTML é melhor que um terminal dentro de uma engine. Godot foi considerado e ficou de fora por isso e por dividir o código em duas linguagens.

**Shell simulado em vez de Linux real.** Um Linux em WebAssembly ou em contêiner daria fidelidade total, mas com download pesado ou servidor, e o mundo teria dificuldade em observar o estado. O custo da escolha é ter um dialeto pequeno, que precisa ser documentado e ampliado aos poucos.

**Sem caminhada livre.** O Pingo está onde o `pwd` diz, e só o `cd` o move. Se o jogador pudesse andar com as setas, o comando perderia o motivo.

**Missões conferidas por estado, não pelo texto digitado.** "Leu o bilhete" é um fato registrado pelo núcleo, seja com `cat bilhete.txt` ou com `cat ./bilhete.txt`. O custo é registrar fatos que o Linux não guarda.

**O prompt começa vazio.** Com o caminho sempre à vista, o `pwd` seria inútil. O prompt completo virou recompensa, e o mapa só marca a posição depois de um `pwd`. Depois da bússola o `pwd` volta a ser pouco necessário, como no Linux de verdade, e o jogo não finge o contrário.

**O erro do Linux não muda.** Traduzir ou suavizar a mensagem ensinaria algo que o jogador não vai encontrar no trabalho. O humor fica numa linha à parte, que sempre termina ensinando algo.

**Sem IA em tempo de jogo.** Respostas previsíveis, nenhum custo por partida e nenhum dado do jogador enviado para fora.

Cada decisão tem um registro próprio no repositório do código, com contexto, alternativas descartadas e o que ficou em aberto.

## 8. Onde a IA entrou

O jogo foi construído com um assistente de IA (Claude) escrevendo o código, os testes e os registros de decisão. As decisões de produto, de design e de escopo ficaram comigo: o público, a história, o que cada missão ensina, o que entra e o que fica para depois.

Cada mudança foi conferida de duas formas: pelos testes do núcleo e por uma partida completa num navegador sem tela, com capturas quadro a quadro que eu revisava antes de aceitar.

## 9. Stack

| Camada | Ferramenta |
| --- | --- |
| Linguagem | TypeScript |
| Mundo e animação | Phaser, em modo pixel art |
| Terminal | xterm.js |
| Build e servidor local | Vite |
| Testes | Vitest |
| Fontes | Pixelify Sans, JetBrains Mono e Nunito |

## 10. Próximos passos

1. Testar com três pessoas que nunca usaram terminal, com um roteiro de observação já escrito.
2. Segunda parte do Capítulo 1: `ls -l`, `mkdir`, `cp`, `mv` e `rm` com curinga.
3. Som, progresso salvo e o Pingo crescendo a cada gota recuperada.
4. Mais adiante: logs, bancos de dados, APIs e incidentes inspirados no dia a dia de equipes de tecnologia, e jornadas que empresas possam montar com as próprias ferramentas.
