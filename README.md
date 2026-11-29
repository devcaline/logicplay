# LogicPlay

Jogo educativo de aventura para aprender **conjuntos** e **tabela-verdade**. O jogador explora o
Mundo da Lógica ao lado do **Pipo**, um patinho ciborgue gentil, e restaura a organização do mundo
completando desafios. Feito para crianças a partir de 5 anos, pré-adolescentes e adolescentes.

> Versão 0.1: os dois mundos completos para a faixa de 5 a 8 anos — a Floresta dos Conjuntos (conjuntos, pertinência, interseção e união) e o Laboratório da Verdade (verdadeiro e falso, E, OU, NÃO e tabela-verdade), com dez fases jogáveis.

📘 **[Documentação técnica (PDF)](docs/Documentacao-tecnica-LogicPlay.pdf)**: trabalho de Modelagem e Simulação Matemática, Ciência da Computação, UNIJORGE.

📄 **[Relatório resumido do projeto](RELATORIO.md)**: conceitos matemáticos, didática por faixa etária e níveis de dificuldade.

![Tela inicial do LogicPlay](docs/prints/01-inicio.png)

## Prints

| Escolha da faixa etária | Mapa da aventura |
|---|---|
| ![Escolha da faixa etária](docs/prints/02-faixa-etaria.png) | ![Mapa da aventura](docs/prints/03-mapa.png) |

| Fase 1: introdução | Fase 1: arrastar e soltar |
|---|---|
| ![Introdução da fase 1](docs/prints/04-fase1-introducao.png) | ![Fase 1 em andamento](docs/prints/05-fase1-jogo.png) |

| Fase 1: acerto | Missão concluída |
|---|---|
| ![Comemoração de acerto](docs/prints/06-fase1-acerto.png) | ![Tela de missão concluída](docs/prints/07-missao-concluida.png) |

| Fase 2: pertence ou não pertence? | Fase 3: introdução à interseção |
|---|---|
| ![Fase 2 em andamento](docs/prints/08-fase2-jogo.png) | ![Introdução da fase 3](docs/prints/12-fase3-introducao.png) |

| Fase 3: A Ponte do E | Fase 4: introdução à união |
|---|---|
| ![Fase 3 em andamento](docs/prints/13-fase3-jogo.png) | ![Introdução da fase 4](docs/prints/14-fase4-introducao.png) |

| Fase 4: O Portal do OU | Fase 5: O Guardião da Floresta |
|---|---|
| ![Fase 4 em andamento](docs/prints/15-fase4-jogo.png) | ![Fase 5 em andamento](docs/prints/16-fase5-jogo.png) |

| Fase 5: o Guardião acordado |
|---|
| ![Guardião acordado no fim da fase 5](docs/prints/17-fase5-guardiao-acordado.png) |

| Laboratório: Luzes da Verdade | Laboratório: A Máquina do E |
|---|---|
| ![Fase 1 do Laboratório da Verdade](docs/prints/18-lab1-jogo.png) | ![Fase 2 do Laboratório da Verdade](docs/prints/19-lab2-maquina-do-e.png) |

| Laboratório: A Máquina do OU | Laboratório: O Espelho do NÃO |
|---|---|
| ![Fase 3 do Laboratório da Verdade](docs/prints/20-lab3-maquina-do-ou.png) | ![Fase 4 do Laboratório da Verdade](docs/prints/21-lab4-espelho-do-nao.png) |

| Laboratório: A Tabela Mestra | 13+: notação de conjuntos |
|---|---|
| ![Fase 5 do Laboratório da Verdade](docs/prints/22-lab5-tabela-mestra.png) | ![Aquecimento da fase 1 para 13 anos ou mais](docs/prints/23-teen-notacao.png) |

### No celular

<p>
  <img src="docs/prints/09-celular-inicio.png" alt="Tela inicial no celular" width="250">
  <img src="docs/prints/10-celular-mapa.png" alt="Mapa no celular" width="250">
  <img src="docs/prints/11-celular-fase1.png" alt="Fase 1 no celular" width="250">
</p>

## Funcionalidades

- **Três faixas etárias:** 5–8 anos vai direto ao mapa; 9–12 e 13+ escolhem a dificuldade (Fácil, Médio, Difícil).
- **Mapa de aventura** com dois mundos (Floresta dos Conjuntos e Laboratório da Verdade), fases bloqueadas, concluídas com estrelas e "Em breve".
- **Fase 1 — Conhecendo os Grupos:** arrastar e soltar os animais que vivem na água para dentro do conjunto, num cenário subaquático. Funciona com mouse, toque, e também tocando no animal e depois no destino.
- **Fase 2 — Quem Pertence Aqui?:** um elemento por vez, a criança decide se ele *pertence* ou *não pertence* ao grupo das frutas.
- **Fase 3 — A Ponte do E:** dois grupos que se cruzam (vermelhos e frutas). A criança descobre a *interseção*: o que é vermelho **e** fruta fica no meio.
- **Fase 4 — O Portal do OU:** bolhas mágicas sobem pela tela e a criança estoura as que têm animal **ou** coisa roxa. Passa o que é só animal, o que é só roxo e também o que é os dois (o polvo): a *união* inclui a interseção. Cada acerto acende o portal e aparece no mini diagrama. Dois erros seguidos deixam as bolhas certas douradas, e o brilho some no próximo acerto. Com movimento reduzido ativado no sistema, as bolhas ficam paradas.
- **Fase 5 — O Guardião da Floresta:** desafio final do mundo. O Guardião é uma árvore gigante, dormindo e sem cor: no celular ela ocupa o fundo da tela; em tablet e computador fica numa faixa à esquerda (35% da tela), com o jogo à direita. Cinco perguntas rápidas aparecem no meio da tela e revisam tudo: conjunto, pertence, não pertence, E (vermelho e fruta) e OU (animal ou roxo, escolhendo várias respostas). Cada acerto acende uma pedra mágica nas raízes, e o Guardião vai acordando enquanto a floresta recupera as cores.
- **Laboratório, fase 1 — Luzes da Verdade:** uma máquina com quatro lâmpadas. Ao tocar numa lâmpada, a tela aproxima o desafio dela (como nos jogos de puzzle): uma frase ilustrada, como "O peixe vive na água" ou "A banana é vermelha", e a criança escolhe verdadeiro (a lâmpada acende) ou falso (fica apagada). Depois liga a máquina para conferir; as lâmpadas erradas piscam e o Pipo dá uma dica.
- **Laboratório, fase 2 — A Máquina do E:** quatro máquinas no laboratório; ao tocar numa delas, a tela aproxima a máquina, com duas frases ligadas por fios a uma porta "E" e uma lâmpada grande. A criança dá o palpite (acende ou não acende?) e a máquina mostra o resultado: as frases verdadeiras acendem, a energia corre e a lâmpada grande só acende se as duas forem verdade. As quatro máquinas cobrem a tabela-verdade do E.
- **Laboratório, fase 3 — A Máquina do OU:** uma máquina de engrenagens com duas alavancas (azul e rosa). Em cada rodada o jogo mostra uma combinação de alavancas ligadas e desligadas, e a criança diz se a máquina funciona: se funcionar, as engrenagens giram e saem bolhas; se não, ela trava e solta fumaça. As quatro rodadas cobrem a tabela-verdade do OU, e na última a alavanca azul emperra e a própria criança liga a outra.
- **Laboratório, fase 4 — O Espelho do NÃO:** um espelho mágico que mostra tudo ao contrário. Primeiro com objetos: a criança toca nos reflexos para virá-los (lâmpada acesa vira apagada, alavanca ligada vira desligada, porta fechada vira aberta) e olha no espelho para conferir. Depois com frases, uma por vez: a frase de verdade aparece com a luz já respondida, o espelho mostra a frase com NÃO e a criança escolhe se a luz do espelho acende ou apaga. "O peixe NÃO vive na água" apaga, e "A banana NÃO é vermelha" acende.
- **Laboratório, fase 5 — A Tabela Mestra:** desafio final do mundo, com um circuito por vez: duas alavancas (verdes quando ligadas, sem cor quando desligadas) mandam energia por fios até a porta E ou OU e uma lâmpada. A criança diz se a luz acende e a energia verde corre pelos fios: no E, com uma alavanca só, a energia chega fraca e a lâmpada só pisca fraquinho; com as duas, acende. Primeiro as quatro combinações do E, depois as do OU. No fim, a Tabela Mestra aparece completa com tudo o que a criança descobriu.
- **9 a 12 anos (completo):** meio-termo entre o 5–8 e o 13+: a mesma dinâmica lúdica de arrastar e tocar, mas com bolinhas numeradas e coloridas, e os símbolos de verdade apresentados aos poucos. Pronta: fase 1, três missões com as mesmas bolinhas (pela cor, por uma regra do número e pelas duas juntas, como "os ímpares que pertencem ao grupo das vermelhas"); depois de cada uma, o quadro "Como os matemáticos escrevem" mostra o grupo com chaves, ∈ e ∉. Fase 2: as bolinhas chegam uma por vez e o jogador responde com os botões ∈ pertence / ∉ não pertence, em três grupos (por uma regra, escrito com chaves e com duas condições); cada resposta certa vira uma frase no caderno, como "7 ∉ P", com o porquê. Fase 3: o diagrama de Venn de arrastar do 5–8 com as bolinhas, em duas missões (cor e regra, depois duas regras); ao terminar, aparece a interseção escrita com ∩. Fase 4: as bolhas da fase 4 do 5–8 com as bolinhas, em duas missões; o portal só deixa passar quem está em um grupo OU no outro, e ao terminar aparece a união escrita com ∪, ao lado da interseção ∩ para comparar. Fase 5, o Guardião da Floresta: cinco desafios com bolinhas, um por pedra mágica (chaves, pertence, interseção, união e um desafio final de tocar em todas as bolinhas de uma interseção); a árvore acorda aos poucos. Com ela, a Floresta dos Conjuntos fica completa para 9–12. Laboratório, fase 1: a máquina de lâmpadas do 5–8 com frases sobre as bolinhas, cada uma com um nome (p, q, r, s) e resposta V ou F; a segunda máquina usa frases com ∈, ∉ e (no Difícil) ∩, e ao ligar aparece o quadro com as proposições e seus valores. Laboratório, fase 2: as Máquinas do E do 5–8 com duas frases sobre bolinhas (p e q) e a porta marcada com ∧; as quatro máquinas cobrem V/F, e no fim viram a tabela do E. Laboratório, fase 3: a máquina de alavancas do 5–8 com as alavancas p e q ligadas a frases sobre bolinhas e a porta ∨; quatro rodadas de palpite, uma rodada prática (p emperrou no F e o jogador escolhe para q uma frase verdadeira) e a tabela do OU no fim. Laboratório, fase 4: o Espelho do NÃO do 5–8, uma frase por vez, com a frase p sobre uma bolinha e o reflexo ¬p; depois "dois espelhos", ¬(¬p), e a tabela do NÃO no fim. Laboratório, fase 5, a Tabela Mestra: o circuito de energia do 5–8 com as alavancas p e q em V/F, primeiro com a porta ∧ e depois com ∨; no fim aparece a Tabela Mestra e o jogador completa sozinho a coluna ¬p. Com ela, a faixa 9–12 fica completa nos dois mundos. A voz do Pipo nunca lê os símbolos.
- **13 anos ou mais (completo):** visual sóbrio, notação matemática de verdade e exercícios sorteados a cada partida. A dificuldade muda o universo de números, a forma de descrever os conjuntos e a ajuda (toda questão tem dica, sempre disponível; Fácil: erros marcados; Médio: só os elementos a mais são marcados; Difícil: a dica explica a notação sem dar elementos, e os erros aparecem só como contagem). Estrelas por desempenho: 3 sem erros, 2 com até 2 erros, 1 concluindo. Cada fase começa com um aquecimento guiado (igual em todas as dificuldades, sem valer estrelas): a notação aparece dividida em peças coloridas que o Pipo explica, e o jogador monta um conjunto simples com ajuda total. Um botão "Símbolos" com a legenda (∈, ℕ, ℕ*, |, <, ≤, n(A)) fica sempre disponível. Prontas: fase 1, notação de conjuntos (montar A a partir da descrição), e fase 2, pertinência (completar afirmações como 7 _ A com ∈ ou ∉; no Difícil também {2, 3} _ A com ⊂ ou ⊄). Depois de cada resposta aparece o porquê. No Fácil o conjunto aparece listado, no Médio só por propriedade com a leitura em palavras e no Difícil só a notação, com ℤ, x² e 2n + 1. Fase 3, interseção: cada número do universo vai para a região certa de um diagrama de Venn (só em A, A ∩ B, só em B ou fora) e A ∩ B se forma no meio; no Difícil, o universo é sorteado entre números maiores e há uma pergunta final sobre a propriedade que descreve A ∩ B. Fase 4, união: o jogador leva as fichas de A e de B para a caixa A ∪ B (um número repetido não entra duas vezes) e diz n(A ∪ B); no Médio e no Difícil entram problemas com quantidades resolvidos com n(A ∪ B) = n(A) + n(B) − n(A ∩ B), e no Difícil também o problema inverso (descobrir n(A ∩ B)). Fase 5, o Guardião da Floresta: cinco desafios de revisão (notação, pertinência, interseção, união e um desafio final com operações combinadas, como (A ∪ B) ∩ C); cada acerto acende uma pedra mágica e a árvore acorda aos poucos. Laboratório, fase 1, proposições: cada frase é V, F ou não é proposição (perguntas, ordens, exclamações, sentenças abertas como x + 1 = 5 e, no Difícil, frases com “todo”/“existe” e o paradoxo “Esta frase é falsa.”), com o porquê depois de cada resposta. Laboratório, fase 2, conjunção: avaliar V(p ∧ q) (no Fácil, passo a passo; no Difícil, também p ∧ q ∧ r), encontrar os valores de x que tornam V uma sentença como “x é par ∧ x > 6” (Médio e Difícil) e completar a tabela-verdade do ∧ (no Difícil, junto com q ∧ p). Laboratório, fase 3, disjunção, com uma dinâmica nova: Monte (escolher cartas-frase para p, q e r e montar uma expressão com o valor pedido, como “p ∨ q falsa” ou, no Difícil, “(p ∧ q) ∨ r verdadeira com r falsa”) e Detetive (pelas pistas, como V(p ∨ q) = V e V(p) = F, deduzir o valor de outra parte: V, F ou “não dá para saber”). Laboratório, fase 4, negação, com mais duas dinâmicas: Pares (ligar cada frase à sua negação) e Negação certa (escolher a negação entre frases parecidas, com armadilhas como “5 < 3” no lugar de “5 ≤ 3” e “nenhum” no lugar de “existe um que não”); no Difícil, De Morgan: ¬(p ∧ q) = ¬p ∨ ¬q. Laboratório, fase 5, a Tabela Mestra: tabelas-verdade completas (8 linhas, com p, q e r, no Difícil) em três dinâmicas: Qual fórmula? (a coluna de resultados está pronta e o jogador escolhe a fórmula que a gera), tautologia/contradição/contingência e Equivalentes? (se não forem, o jogador aponta a linha que prova a diferença); a tabela tem um rascunho que não vale ponto. Com ela, a faixa 13+ fica completa nos dois mundos.
- **Pipo, o mascote:** ilustração própria em SVG, com expressões (feliz, curioso, comemorando, incentivando) e bico que se mexe enquanto fala.
- **Feedback sem punição:** dicas gentis a cada erro e dica visual depois de algumas tentativas.
- **Voz e sons:** narração em português, botão de ouvir em todas as falas, efeitos sonoros suaves e botão para silenciar. Nada toca antes do primeiro toque do jogador.
- **Progresso salvo** no navegador, separado por faixa etária e dificuldade.
- **Responsivo:** pensado primeiro para celular.

## Tecnologias

- [React 19](https://react.dev) + [Vite 8](https://vite.dev), em JavaScript
- CSS puro (layout responsivo e animações)
- [Lucide React](https://lucide.dev) para ícones
- Fontes Fredoka e Nunito via [Fontsource](https://fontsource.org)
- Web Speech API (voz), Web Audio API (efeitos sonoros), LocalStorage (progresso) e Pointer Events (arrastar e soltar)
- Todas as ilustrações são SVG feitos no próprio código, sem imagens externas

Não há backend, banco de dados nem login nesta versão.

## Como executar

Requer [Node.js](https://nodejs.org) 20 ou superior.

```bash
npm install
npm run dev
```

Abra o endereço mostrado no terminal (normalmente http://localhost:5173).

Para testar no celular na mesma rede Wi-Fi, rode `npm run dev -- --host` e acesse o endereço "Network" exibido.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Abre a versão de produção localmente |
| `npm run roteiro` | Gera o roteiro de gravação da voz do Pipo |

## Como publicar

O jogo é um site estático: `npm run build` gera a pasta `dist/`, que pode ser enviada para qualquer hospedagem
(na Hostinger, pelo Gerenciador de Arquivos, dentro de `public_html` ou de uma subpasta). Os caminhos são relativos,
então o site funciona tanto na raiz do domínio quanto dentro de uma pasta.

## Estrutura

```
src/
  App.jsx                  navegação entre telas e proteções de acesso
  config/                  faixas etárias, dificuldades, mundos e fases
  data/                    textos e conteúdo dos desafios, falas do Pipo
  logic/                   validação das respostas, progresso, armazenamento
  audio/                   narração (voz gravada ou sintetizada) e efeitos sonoros
  state/                   estado global e hooks de narração
  assets/voz/              gravações da voz do Pipo
  components/              mascote, ilustrações, cenários e componentes de interface
  screens/                 telas (início, idade, dificuldade, mapa, introdução, jogos, conclusão)
scripts/roteiro.mjs        gerador do roteiro de gravação
docs/prints/               prints do README
```

O conteúdo das fases fica separado da lógica: textos, elementos e dicas estão em `src/data/challenges.js`.

## Como expandir

**Nova fase:** adicione o conteúdo em `src/data/challenges.js` e ligue-o à fase em `src/config/worlds.js`:

```js
content: { '5-8': 'forest-3-kids' }
```

A fase passa a ser jogável para essa faixa etária. Um novo tipo de jogo precisa de um componente
registrado em `GAME_COMPONENTS` no `App.jsx`. O cenário de fundo de cada fase vem do campo `scene`
do desafio (`'forest'`, `'ocean'`...).

**Voz gravada do Pipo:** rode `npm run roteiro` para gerar o roteiro de gravação das três faixas etárias
([ROTEIRO_DE_GRAVACAO.md](ROTEIRO_DE_GRAVACAO.md), uma versão para imprimir em HTML e, com o Google Chrome
instalado, o `ROTEIRO_DE_GRAVACAO.pdf`), com todas as falas, o nome de cada arquivo, o tom sugerido e, nas falas
com símbolos, uma sugestão de leitura em palavras. Coloque as gravações em `src/assets/voz/` com esses nomes
(mp3, m4a, wav, ogg ou webm) e o jogo as usa automaticamente. Falas sem gravação usam a voz do navegador.
Os nomes `v-…` são falas sorteadas (como a missão com a cor da vez): o narrador procura a gravação pelo
código da fala e, se não achar, pelo texto. Frases montadas com números sorteados continuam com a voz do navegador.

**Telas sem rolagem:** só o mapa rola. As outras telas passam pelo `FitScreen`
(`src/components/layout/FitScreen.jsx`): quando o conteúdo fica mais alto que a tela (uma dica, uma tabela),
ele é reduzido por igual para caber. Ao criar uma tela, use `main`, `.screen__content`, `.game-layout` ou
`.teen-layout` como conteúdo principal dentro de `.screen`.

**Efeitos sonoros:** são sintetizados em `src/audio/sfx.js`. Para usar um arquivo gravado, mapeie o nome do som em `SFX_FILES`.

**Arte oficial do mascote:** substitua o SVG de `src/components/mascot/Mascot.jsx`, mantendo as props `mood`, `talking` e `size`.

## Próximos passos

- Gravação da voz oficial do Pipo

## Autoria

Desenvolvido por Victória Caroline Bittencourt ([@devcaline](https://github.com/devcaline)).
