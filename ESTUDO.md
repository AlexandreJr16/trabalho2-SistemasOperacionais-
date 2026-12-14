# Roteiro de estudo do código

Ordem sugerida pra equipe ler o trabalho antes da apresentação.

## Q1 e Q2 (C++ / pthread)

As duas têm a mesma forma, então quem entendeu uma entende a outra:

1. `comum.h`: gera os dados com semente fixa (sequencial e paralelo fazem a mesma conta) e mede o tempo.
2. `sequencial.cpp`: o laço simples.
3. `paralelo.cpp`, nesta ordem:
   - `struct Tarefa`: o que cada thread recebe (o pedaço dela).
   - `dividir`: corta o trabalho em blocos contíguos, um por thread.
   - `somarPedaco` (Q1) / `multiplicarLinhas` (Q2): o que cada thread executa.
   - `produtoEscalar` / `multiplicar`: `pthread_create` em todas e depois `pthread_join` em todas.

Não tem mutex porque cada thread escreve só no seu pedaço (Q1: na própria `Tarefa`; Q2: nas
suas linhas de C). A única sincronização é o `join`.

## Q3 (Java / Swing)

### Pastas

| Pasta | O que tem | Precisa estudar? |
|---|---|---|
| `roleta/`, `crash/`, `corrida/` | a lógica de cada jogo, com e sem threads | **sim** |
| `comum/` | carteira, jogador, placar e a moldura da janela (`JanelaJogo`) | sim, por cima |
| `tela/` | só desenho (roda, gráfico, pista, cores, feed, monitor) | não, só saber o que é |
| `Cassino.java` | o lobby | por cima |

### Ordem de leitura

1. **Roleta** (tem quase tudo): `Mesa` → `BotRoleta` → `Crupie` → `RoletaComThreads` → `RoletaSemThreads`.
2. **Corrida**: `Cavalo` → `CorridaComThreads` → `CorridaSemThreads`.
3. **Crash**: `Voo` → `BotCrash` → `CrashComThreads` → `CrashSemThreads`.
4. **`comum/JanelaJogo`**: o construtor (janela modal ou não) e `atualizarAgora` / `dormir`.
5. **`comum/Carteira`**: o exemplo de `synchronized`.

Em `Mesa` e `Voo`, cada método que acorda as threads (`signalAll`) está logo acima do método em
que elas dormem (`await`). Os getters ficam todos no fim.

### Da aula pro código

| Na aula (pthread) | No código (Java) | Onde |
|---|---|---|
| `pthread_create` | `new Thread(...).start()` | `MonitorThreads.iniciar` |
| `pthread_join` | `thread.join()` | `Crupie.apurar`, `CorridaComThreads.correr` |
| `pthread_mutex_lock/unlock` | `trava.lock()` / `trava.unlock()` (`ReentrantLock`) | `Mesa`, `Voo` |
| mutex do objeto inteiro | `synchronized` | `Carteira`, `Placar` |
| `pthread_cond_wait` | `condition.await()` dentro de `while` | `Mesa.esperarProximaRodada`, `Voo.esperarPassar` |
| `pthread_cond_broadcast` | `condition.signalAll()` | `Mesa.abrirRodada`, `Voo.subir` |
| barreira de largada | `CountDownLatch` | `Cavalo.run` / `CorridaComThreads.correr` |
| contador protegido por mutex | `AtomicInteger.incrementAndGet` | `Cavalo.cruzarAChegada` |
| variável compartilhada lida sem trava | `volatile` | `Cavalo.posicao`, `Jogador.status` |

### Onde fica cada coisa nas duas versões

| Jogo | Com threads | Sem threads (tudo na thread da interface) |
|---|---|---|
| Roleta: bots apostam | uma thread `BotRoleta` por bot, todas ao mesmo tempo | `RoletaSemThreads.vezDoBot`, um bot depois do outro |
| Roleta: rodada (abrir, fechar, girar) | thread `Crupie`, `conduzirRodada` | `abrirRodada` → `passarAVez` → `fecharGirarPagar` |
| Roleta: pagamento | uma thread por jogador (`Crupie.apurar`) | laço em `fecharGirarPagar` |
| Crash: voo | thread "Torre de controle", `CrashComThreads.umVoo` | laço em `CrashSemThreads.voar` |
| Crash: bots saem no alvo | cada `BotCrash` dorme em `Voo.esperarPassar` | `sacarQuemChegouNoAlvo`, a cada quadro |
| Crash: SACAR do humano | atendido na hora (`sacar`) | fica na fila até o laço do voo acabar |
| Corrida: cavalos | uma thread por `Cavalo`, cada uma no seu ritmo | `CorridaSemThreads.correr` / `passoDe`, um passo de cada vez |
| Corrida: chicotada | chega no cavalo durante a corrida | lida só depois da chegada |

### Perguntas prováveis

- **Por que a versão sem threads trava?** O Swing tem uma única thread (a EDT) que desenha a tela
  e trata os cliques. Na versão sem threads o jogo roda nela, então enquanto o laço do jogo não
  termina nenhum clique é tratado. `atualizarAgora` força o desenho no meio do laço; os cliques
  continuam na fila. A janela é modal pra travar o lobby também.
- **Como vocês mediram o atraso do clique?** `evento.getWhen()` é a hora em que o clique foi feito;
  a diferença pra hora em que ele foi lido é o tempo que ficou na fila.
- **Por que `while` em volta do `await`?** A thread pode acordar sem a condição ser verdadeira
  (outra thread chegou antes, ou acordou à toa); o `while` confere de novo.
- **Por que até um getter pega a trava?** Sem ela, a thread pode ver um valor velho ou a mesa no
  meio de uma mudança.
- **Por que a trava é reentrante?** `Mesa.trocar` chama `cancelarUltima` e `apostar`, que também
  pegam a trava; com `ReentrantLock` a mesma thread pode pegar de novo, e a troca inteira fica atômica.
- **Por que quase nenhuma caixinha do monitor fica vermelha ("bloqueada na trava")?** O Java só
  mostra `BLOCKED` pra quem espera um `synchronized` (a `Carteira`). Quem espera o `ReentrantLock`
  da `Mesa` ou do `Voo` aparece como `WAITING` (azul, "esperando sinal"), igual a quem está no
  `await`. Além disso, as travas ficam presas por microssegundos, então é raro pegar alguém esperando.
- **Por que `AtomicInteger` na chegada?** Dois cavalos chegando juntos fariam `colocacao++` ao mesmo
  tempo e poderiam pegar a mesma colocação.
