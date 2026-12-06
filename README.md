# fuga-do-museu
Projeto unidade 3 IMD3001 - INTRODUÇÃO À INTELIGÊNCIA ARTIFICIAL
Fuga do Museu 🥷
![feito com HTML/JS puro](https://img.shields.io/badge/feito%20com-HTML%20%2F%20JS%20puro-e34f26)
![dependências de JS](https://img.shields.io/badge/depend%C3%AAncias%20de%20JS-nenhuma-2f9e6e)
![licença](https://img.shields.io/badge/licen%C3%A7a-MIT-8b5cf6)
Jogo de furtividade em um único arquivo HTML, sem build e sem biblioteca de JavaScript. Você é um ninja 🥷 que invadiu um museu à noite: roube a relíquia 🏺 e chegue à saída 🚪 sem ser capturado. Os guardas patrulham o museu com máquina de estados finitos e calculam o caminho até você com A* (busca informada), reagindo a visão, barulho e ferramentas.
Projeto final desenvolvido para a disciplina ministrada pelo Prof. André Luis Fonseca Faustino, reutilizado também como peça de portfólio.


1 Sumário

2 Como executar

3 Como jogar

4 Fases

5 Inimigos e inteligência artificial

6 Ferramentas

7 Combate

8 Painel do laboratório

9 Estrutura do código

10 Determinismo e reprodutibilidade

11 Histórico de desenvolvimento

12 Capturas de tela

13 Como executar

Não há build nem instalação. Basta abrir o `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari), com dois cliques no arquivo.
Localmente: abra o `index.html` diretamente. A única dependência externa é a fonte Newsreader (Google Fonts); sem internet o jogo usa a fonte serif padrão e continua funcionando.
GitHub Pages: neste repositório, vá em Settings → Pages → Deploy from a branch, escolha o branch `main` e a pasta `/(root)`. O jogo fica publicado em `https://SEU-USUARIO.github.io/fuga-do-museu/` (troque `SEU-USUARIO` pelo seu usuário do GitHub).
Servidor estático opcional: se quiser testar com URL, qualquer servidor serve, por exemplo `python -m http.server` na pasta do projeto.
Como jogar
Objetivo: pegue a relíquia 🏺 e leve até a saída 🚪. A saída só abre com a relíquia na mochila. Sua vida é 5 corações ♥; se chegar a zero, você é capturado. São 10 fases; vença todas para esvaziar o museu.
Tecla	Ação
Setas ou WASD	Mover (andar contra um guarda ataca com a katana)
Espaço	Esperar um turno
E	Armar a ferramenta atual (depois escolha a direção)
Q	Trocar de ferramenta
F	Empurrar um guarda vizinho na direção escolhida
X	Postura de defesa e contra-ataque
V	Mostrar/esconder a IA dos guardas no mapa
R	Reiniciar a fase
G	Trocar o algoritmo de busca dos guardas
M	Trocar o modelo de custo dos guardas
H	Ligar/desligar o mapa de custos
U	Ligar/desligar o GPS do ladrão
P	Abrir o inspetor do A* de cada guarda
1 a 9 e 0	Pular para a fase correspondente (0 = fase 10)
Enter ou clique	Próxima fase (após vencer) ou tentar de novo (se capturado)
Também dá para jogar no celular ou tablet pelos botões na lateral.
O piso tem tipos de terreno com custo diferente (tapete ▤, piso molhado ≈, areia ∴), sensores 📹 e visitantes 👥 que encarecem cada casa, e vidro quebrado ✦ que faz barulho ao pisar e atrai guardas.
Fases
Salão Central
Galeria das Vitrines
O Cofre
Lago Congelado
Corredor das Câmeras
Canil
Quartel
Salão dos Ecos
Cofre Real
Museu Completo
As fases 5 a 10 são variações espelhadas das anteriores, geradas em tempo de execução pela função `mir()`, com outros guardas, ferramentas e zonas de terreno.
Inimigos e inteligência artificial
Cada guarda é um agente autônomo com uma máquina de estados finitos de três estados, exibida no painel lateral:
Patrulha (verde): anda entre os pontos de patrulha.
Busca (amarelo): investiga o último ponto visto ou um barulho.
Perseguição (vermelho): persegue o jogador enquanto o enxerga.
Comportamento detalhado:
Percepção limitada: cada guarda só enxerga para a frente, dentro de um cone de visão (abertura de 90° a 120° conforme o tipo) com alcance em distância de Manhattan, bloqueado por paredes e pela fumaça. A barra de suspeita sobre o guarda enche quando o jogador está no cone (mais rápido de perto) e, ao completar, o guarda reconhece o ninja e dispara o alarme, avisando os colegas.
Memória: ao perder o jogador de vista, o guarda persegue por alguns turnos o ponto previsto pela direção do último avistamento e, na busca, examina casas aleatórias próximas antes de desistir e voltar a patrulhar.
Audição: barulhos (moeda 🪙, vidro quebrado ✦, despertador ⏰, alarme) atraem guardas que não estão perseguindo, desde que o caminho até o barulho, calculado com A*, esteja dentro do alcance somado ao bônus de audição do tipo. Nem sempre o local é exato: o guarda pode investigar uma casa vizinha ao barulho.
Cão farejador: segue o rastro recente do jogador (as últimas 12 casas visitadas) e não é bloqueado pela fumaça.
Capitão blindado: lento (anda em turnos alternados), de frente a armadura reduz o dano da katana, e seu golpe derruba a defesa (X).
Câmera: fixa, gira o cone a cada dois turnos, enxerga longe e dispara alarme.
O caminho de cada guarda é planejado com A* sobre a grade (ver detalhes no painel do laboratório).
Tipo	Emoji	Características
Vigia	💂	Cone médio, dispara alarme ao ver, investiga barulho
Cão	🐕	Rápido (2 casas por turno na perseguição), fareja o rastro, morde na hora, adora carne 🍖
Escuta	👮	Ouve de longe (bônus alto), investiga barulho por 3 turnos
Capitão	🪖	5 de vida, armadura frontal, lento, golpe quebra defesa
Câmera	📹	Fixa, alcance 7, dispara alarme; o dardo a desliga por 6 turnos
Ferramentas
Ferramenta	Efeito
🪙 Moeda	Barulho que faz guardas investigarem a até 4 casas (mais o bônus de audição de cada tipo)
🍖 Carne	O cão corre até ela e come por 5 turnos, ignorando o resto
💤 Dardo	Dorme o guarda por 6 turnos (3 no Capitão); na Câmera, desliga por 6 turnos
🛢️ Óleo	Quem pisa escorrega por 3 turnos (o Capitão é imune e o cão desvia)
💨 Fumaça	Área 3×3 por 6 turnos que bloqueia a linha de visão
⏰ Despertador	Toca em 3 turnos e chama os guardas a até 9 casas
💥 Granada de luz	Atordoa guardas a até 2 casas (1 a 6 turnos conforme o tipo)
🪤 Armadilha	Quem pisa perde 2 de vida e fica preso por 3 turnos (1 no Capitão)
🌟 Shuriken	Voa em linha reta até 6 casas; 2 de dano (1 se o guarda já persegue ou está atordoado)
Combate
Andar contra um guarda ataca com a katana: 2 de dano de frente, 3 pelas costas, 4 se o guarda não reconheceu você ou está dormindo (golpe furtivo), 1 de dano na frente do Capitão (armadura) e crítico com 25% de chance, que causa +1 de dano e atordoa.
Um guarda adjacente em perseguição prepara o golpe (⚔️), que cai no turno seguinte: saia da frente, ataque primeiro ou use X para defender e contra-atacar. O golpe rápido do cão não avisa, e o golpe do Capitão quebra a defesa.
F (empurrão): joga o guarda vizinho 2 casas na direção escolhida (1 casa se ele tiver resistência); se bater na parede, ele sofre 1 de dano. O trajeto do empurrão pode acionar óleo, armadilha e vidro.
Painel do laboratório
O painel lateral funciona como um laboratório de IA, com os conceitos vistos em aula (busca e algoritmos da Aula 26/27):
G: troca o algoritmo de busca dos guardas entre A* (peso w = 1), Dijkstra (w = 0), BFS (ignora custos dos pisos), A* ponderado 2h e A* ponderado 3h.
M: troca o modelo de custo que os guardas usam ao se mover: C0 uniforme, C1 com terreno, C2 com terreno + sensores, C3 completo. O custo de entrar numa casa é `(terreno + 0,5 × sensores) × (1 + 0,5 × visitantes)`, com terreno: mármore 1, tapete 2, molhado 3,5, areia 5.
H: mapa de calor com o custo de cada casa.
U: GPS do ladrão: rota A* do jogador até a relíquia (ou até a saída, carregando a relíquia), recalculada a cada turno com custo `(terreno + 0,5 × guardas que veem a casa) × (1 + 1,5 se for vidro)`.
P: inspetor do A* de cada guarda, com um controle deslizante que percorre as iterações do algoritmo mostrando os conjuntos OPEN e CLOSED, o nó removido em cada iteração, os valores f dos nós abertos e o caminho final.
V: no mapa, mostra os nós explorados, a rota e o destino de cada guarda.
Métricas: passos, custo, custo real, nós explorados e tempo (ms) por decisão de cada guarda, além da média por algoritmo.
Estrutura do código
Tudo está em um único arquivo, `index.html` (HTML + CSS + JS puro):
Dados: `LV` (as 10 fases: mapas em texto, zonas de terreno, guardas e kits), `TY` (tipos de guarda), `TL`/`XK`/`FL` (ferramentas), `mir()` (fases espelhadas).
Percepção e busca: `los()` (linha de visão e cone), `astar()` (A* com heurística ponderada e custo por casa), `noise()` (propagação de barulho).
IA dos guardas: `think()` (máquina de estados, suspeita, memória, busca), `guardTurn()` (turno do guarda e ataques telegrafados), `plan()` (planejamento do caminho).
Turno e jogador: `step()`, `go()`, `use()` (ferramentas), `push()` (empurrão), `hit()` (katana), `act()` (teclado e botões).
Renderização e HUD: `draw()`, `terr()`, `over()` (GPS e inspetor do A*), `lab()` (painel do laboratório), `init()` (carrega a fase).
Sorteio: gerador congruencial linear (`rnd()`) com semente exibida no HUD.
Determinismo e reprodutibilidade
Cada partida sorteia uma semente para o gerador congruencial linear, exibida no HUD como `semente`. Anote a semente para se referir a uma partida específica; fixando a constante `SEED` no código, todas as partidas ficam determinísticas (mesma semente, mesmo comportamento aleatório).
Histórico de desenvolvimento
O repositório foi versionado em commits temáticos, na ordem em que o jogo foi construído: estrutura HTML/CSS e layout, mapas das fases, tipos de guardas e ferramentas, fases espelhadas, visão e A*, IA dos guardas, mecânicas do jogador e, por fim, renderização, HUD e controles. O histórico completo está na página de commits (troque `SEU-USUARIO` pelo seu usuário).
