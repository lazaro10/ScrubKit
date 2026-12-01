# ScrubKit: plano de estudo em 20 dias

Este é o plano de 20 dias × 4h (~80h) para voltar a dominar Swift moderno
construindo uma biblioteca open source de verdade. O foco é **conseguir
explicar em voz alta**: Swift Concurrency (o ponto mais forte do plano),
memória e thread safety, SwiftUI e testes de UI.

Os dias não precisam ser corridos. Cada dia é uma sessão fechada, e você
retoma de onde parou.

---

## 1. O que vamos construir

**ScrubKit** é um Swift Package com um componente SwiftUI de **timeline de
vídeo**. Você passa um vídeo local e ele desenha:

```
┌───────────────────────────────────────────────┐
│ [▓▓][▓▓][▓▓][▓▓][▓▓][▓▓][▓▓][▓▓]  ← miniaturas │
│ ▁▃▅▇▅▃▁▂▅▇▆▃▁▁▃▅▇▅▃▂▁▃▅▇▅▃▁▂▃▅▇  ← onda áudio  │
│              ┃ 00:42.3            ← playhead   │
└───────────────────────────────────────────────┘
   arrastar = scrub · pinça = zoom
```

Quem usa a biblioteca recebe o tempo escolhido (por `Binding` ou callback) e
liga no próprio `AVPlayer`. **O ScrubKit não toca vídeo.** Ele desenha a
timeline e informa o tempo.

**Quem usaria:** apps de edição, de corte de clipes, players com preview de
scrub e ferramentas de revisão de vídeo.

### Objetivos
- Treinar e conseguir explicar Swift Concurrency em profundidade: async/await,
  Task, TaskGroup, actors, `@MainActor`, Sendable, isolamento, cancelamento,
  AsyncStream/AsyncSequence, reentrância e Swift 6 strict.
- Memória e thread safety: ARC, retain cycles, weak/unowned, captura em
  closures e Tasks, data races, locks × actors.
- SwiftUI com profundidade: identidade, ciclo de vida, `@Observable`, `.task`,
  `Layout`, `Canvas`, gestos, animação e acessibilidade.
- Testes: Swift Testing, testes determinísticos de código concorrente,
  snapshot, testes de view e XCUITest.
- Publicar no GitHub uma lib usável, com README, DocC, demo e CI. A
  publicação só acontece quando você pedir.

### Não-objetivos
- Networking. Fica para outro projeto.
- Edição, corte, export ou player. O ScrubKit só desenha a timeline.
- Device físico. Tudo roda no simulador e no Mac.

### Anti-objetivos (o que faria o plano fracassar mesmo com a lib pronta)
- Terminar com código funcionando e **continuar embolando ao explicar**.
- Copiar padrões sem saber defender o porquê na entrevista.
- Testes frágeis, que dependem de tempo real ou de vídeo real para passar.

---

## 2. Como trabalhamos (regras do jogo)

- **Você digita todo o código da biblioteca**, linha por linha. Eu explico a
  teoria e o porquê, reviso, rodo os testes e aponto problemas. Você diz
  **"next"** para avançar.
- **Commit** só quando você pedir ou quando combinarmos no fim do dia.
  **Push** para o GitHub só quando você pedir.
- **Downloads** (por exemplo, a dependência de snapshot no Dia 17) só com a
  sua permissão.
- Só simulador e Mac. Nada de device físico.
- Todo dia gera um documento de estudo em `notes/dia-NN.md`, no estilo da
  Sessão 1 do maestro-study, descendo um nível: o que o runtime faz por baixo.
  Escrevo o documento no começo do dia, não todos agora, para que ele reflita
  o código que existe de verdade.

### O formato de um dia (4h)

```
0:00–0:15  revisão espaçada: explicar SEM OLHAR conceitos de 1, 3 e 7 dias atrás
0:15–1:30  teoria (documento do dia) + laboratório: prever → rodar → explicar
1:30–3:15  código do ScrubKit (você digita, eu reviso)
3:15–3:45  testes do pedaço do dia
3:45–4:00  resposta de 60s em voz alta + 3 perguntas de entrevista
```

**Dias de simulado (5, 10, 15 e 20):**
- 0:00–1:30: entrevista simulada. Eu pergunto como entrevistador, você
  responde em voz alta e eu anoto onde embolou.
- 1:30–4:00: tapamos os buracos, refatoramos o que você não soube defender e
  fazemos uma parte menor de conteúdo novo.

**Revisão espaçada:** o que você embolar entra na lista `notes/revisao.md` e
volta no dia seguinte, depois em 3 dias e depois em 7.

### Laboratórios

A pasta `Labs/` é um Swift Package separado, com um executável por
experimento. Fica separada para não sujar a biblioteca. Cada lab **quebra de
propósito**: um data race que o Thread Sanitizer pega, um retain cycle no
Memory Graph, uma reentrância que dá resultado errado. Você **prevê** o que
vai acontecer, roda e explica a diferença. É isso que faz o conceito não ser
esquecido.

---

## 3. Arquitetura (decisões tomadas)

```
ScrubKit/                       (repo)
├── Package.swift               swift-tools 6.x, Swift 6 language mode
├── Sources/
│   ├── ScrubCore/              sem SwiftUI: fontes de frame/áudio, cache, pipeline, waveform
│   └── ScrubKit/               SwiftUI: model @Observable, views, gestos
├── Tests/
│   ├── ScrubCoreTests/         Swift Testing, fakes, ManualClock
│   └── ScrubKitTests/          model + snapshots (Dia 17)
├── Labs/                       Package separado, executáveis por experimento
├── Tools/make-fixture/         gera vídeos de teste determinísticos (AVAssetWriter)
├── Demo/                       app SwiftUI + UI tests (XCUITest)
├── notes/                      documentos de estudo dia-NN.md + revisao.md
└── docs/                       este plano
```

| Decisão | Escolha | Por quê |
|---|---|---|
| Camadas | `ScrubCore` (lógica) + `ScrubKit` (UI) | Mesmo desenho do `StageCore`/`StageKit`. Permite testar o core sem UI. |
| Plataformas | iOS 27+, macOS 27+ (o SDK instalado: Xcode 27.2) | Estudar o Swift e o SwiftUI mais novos, sem `if #available`. Custo: menos apps podem adotar a lib hoje, o que é aceitável para um projeto de estudo e vira assunto de entrevista. No macOS, o `swift test` roda rápido no terminal. |
| Linguagem | Swift 6 language mode (strict concurrency completo) desde o Dia 1 | O compilador vira professor: cada erro de Sendable é uma aula. |
| Fontes de dados | protocolos `FrameSource` e `AudioSampleSource` (Sendable) | Implementação real com AVFoundation e fakes determinísticos nos testes. |
| Tempo | `Clock` injetado e um `ManualClock` escrito por nós | Debounce e timeouts testáveis sem `sleep` real. |
| Dependências | Nenhuma em runtime. Só `swift-snapshot-testing` nos testes (Dia 17, com permissão) | Uma lib open source leve é mais fácil de adotar. |
| Fixture de vídeo | Gerado por nós (barras + número do frame + tom senoidal) | Testes determinísticos, sem baixar vídeo e sem binário grande no repo. |

### O mais moderno, de propósito

Mesmo sendo um SDK, a regra é **usar o que há de mais novo** e saber explicar
o que veio antes e por que mudou. Onde cada novidade entra:

| Novidade | Onde entra | O que ensina |
|---|---|---|
| *Approachable concurrency* (Swift 6.2+): `nonisolated(nonsending)` por padrão e `@concurrent` | Dia 4, ligado no `Package.swift` desde o Dia 1 | Onde uma função async roda, e como pedir paralelismo de forma explícita |
| *Default actor isolation* (`.defaultIsolation(MainActor.self)`) | Dia 13, só no target `ScrubKit` (UI) | Por que a UI pode ser MainActor por padrão e o core não |
| `Task.immediate` | Dia 3 | Quando a Task começa síncrona, sem esperar a fila |
| `Observations` (stream de mudanças de um `@Observable`) | Dia 13 | Observar estado fora do SwiftUI sem Combine |
| `Mutex` (Synchronization) | Dia 12 | O lock moderno, com `Sendable` correto |
| `Span` / `InlineArray` | Dia 9 (buffers da forma de onda) | Acesso seguro a memória contígua sem cópia nem `unsafe` |
| Swift Testing atual: parametrizados, `confirmation`, *exit tests*, *attachments* | Dias 1, 6, 17 | Testar crashes esperados e anexar imagens/diffs ao resultado |
| APIs async do AVFoundation (`load`, `images(for:)`) | Dia 2 | Nada de callbacks nem KVO para carregar mídia |
| SwiftUI mais novo (o que o SDK 27 trouxer de layout, gestos e instrumentos) | Dias 13–16 | Conferimos no SDK, no começo de cada dia, o que é novo de verdade |

Regra de honestidade: antes de cada dia eu confirmo no SDK instalado que a
API existe e se comporta como descrito. Se não tiver certeza, digo.

### As peças principais (o que existirá no fim)

**ScrubCore**
- `FrameSource`: protocolo. Pede uma miniatura num tempo, com tamanho máximo.
  - `AVFrameSource`: implementação real com `AVAssetImageGenerator`, nas APIs
    async `image(at:)` e `images(for:)`.
- `Thumbnail`: valor Sendable que embrulha a imagem. Discutimos se e por que
  ele precisa de `@unchecked Sendable`.
- `ThumbnailCache`: actor com LRU em memória e deduplicação de pedidos em
  andamento (*in-flight*).
- `ThumbnailPipeline`: gera as miniaturas da faixa visível em paralelo, com
  limite de concorrência, prioridade para o que está na tela e cancelamento
  quando o zoom muda.
- `AudioSampleSource` + `WaveformAnalyzer`: lê o PCM com `AVAssetReader`,
  reduz para N barras e publica o progresso por `AsyncStream`.
- `Debouncer` sobre um `Clock` injetado, e o `ManualClock` para os testes.
- `ScrubMetrics`: contadores síncronos (hits, misses, cancelamentos)
  protegidos por lock. É o caso em que o lock ganha do actor.

**ScrubKit**
- `TimelineModel`: `@MainActor @Observable`. Guarda zoom, faixa visível,
  playhead e o estado das miniaturas e da forma de onda.
- `ScrubTimeline`: a view pública. Por dentro tem `ThumbnailStrip` (com um
  `Layout` próprio), `WaveformView` (`Canvas`) e `Playhead`.
- Gestos de scrub e zoom, animação e acessibilidade (VoiceOver com ação
  ajustável).

---

## 4. A trilha

Cada dia lista: **conceitos**, **laboratório**, **entregável no ScrubKit**,
**testes** e **perguntas de entrevista** (as que você precisa responder em voz
alta no fim do dia).

### Fase 1 — Concurrency: os fundamentos (Dias 1–5)

#### Dia 1 — O modelo mental: threads, pool cooperativo e pontos de suspensão
- **Conceitos:**
  - Thread × fila × tarefa.
  - Por que GCD sofria com *thread explosion*.
  - O **cooperative thread pool** (uma thread por núcleo).
  - O que é um **ponto de suspensão**.
  - Por que `await` não bloqueia a thread.
  - O que é uma *continuation* em alto nível.
  - Swift 6 language mode: o que "strict concurrency" checa.
- **Lab:**
  1. Bloquear o pool com `DispatchSemaphore` dentro de Tasks e ver tudo
     travar.
  2. Imprimir em que thread o código roda antes e depois de um `await` (e
     entender por que pode mudar).
- **Entregável:**
  - Repo com `Package.swift` (dois targets e dois test targets, Swift 6
    mode).
  - Tipos base `MediaTime`/`TimeRange`, o protocolo `FrameSource` e o
    `Thumbnail`.
- **Testes:**
  - Swift Testing do zero: `@Test`, `#expect`, `#require`, testes
    parametrizados e `@Suite`.
  - Comparação com XCTest.
- **Perguntas:**
  1. O que acontece, passo a passo, quando seu código chega num `await`?
  2. async/await é multithreading? Por que "não bloquear" é diferente de
     "rodar em paralelo"?
  3. Por que é proibido usar semáforo para esperar trabalho async?
  4. Swift Testing × XCTest: o que muda e por que migrar?

#### Dia 2 — Continuations e a ponte com APIs antigas
- **Conceitos:**
  - `withCheckedThrowingContinuation`.
  - A regra "resumir exatamente uma vez".
  - Checked × unsafe.
  - Como uma API de callback vira `async`.
  - As APIs async do AVFoundation: `load(.duration)`, `image(at:)` e
    `images(for:)`.
- **Lab:**
  1. Uma continuation resumida duas vezes, para ver o crash.
  2. Uma continuation nunca resumida, para ver o aviso de leak e a Task
     presa para sempre.
- **Entregável:**
  - `Tools/make-fixture`: gera um vídeo de 10s com o número do frame
    desenhado e um tom de áudio conhecido.
  - `AVFrameSource`, primeiro com a ponte de callback por continuation (como
    exercício) e depois com a API async moderna.
- **Testes:**
  - O `AVFrameSource` contra o fixture: tamanho da miniatura e tempo pedido ×
    tempo real (`actualTime`).
- **Perguntas:**
  1. Como você transforma uma API de completion handler em async? Quais são
     os riscos?
  2. Checked × unsafe continuation: quando usar cada uma?
  3. Por que o tempo da miniatura que volta não é exatamente o que você pediu?
     (Keyframes: lembra do encoderlab?)

#### Dia 3 — Task: estruturada × não estruturada
- **Conceitos:**
  - *Structured concurrency*: árvore de tarefas, filho não vive mais que o
    pai.
  - `async let`.
  - `Task {}`: o que ele **herda** (actor, prioridade, task-locals).
  - `Task.detached`: o que ele **não herda**.
  - Prioridade e escalonamento de prioridade.
  - `TaskLocal`.
  - `Task.immediate` (Swift 6.2+): quando começa síncrono.
- **Lab:**
  1. Um `Task {}` criado dentro de um `@MainActor` roda na main. O
     `Task.detached` não.
  2. O erro de um `async let` não aguardado.
  3. Uma Task "órfã" que continua viva depois que a função retornou.
- **Entregável:**
  - `AssetInfo.load(from:)`: carrega duração, tamanho natural e trilhas
    em paralelo com `async let`.
- **Testes:**
  - O `AssetInfo` contra o fixture.
  - Teste de erro: arquivo inexistente e vídeo sem trilha de áudio.
- **Perguntas:**
  1. Qual a diferença entre `async let`, `Task {}` e `Task.detached`? Quando
     cada uma?
  2. O que "estruturada" garante que a não estruturada não garante?
  3. Se eu crio um `Task {}` dentro de um método `@MainActor`, onde o corpo
     roda?

#### Dia 4 — Actors, isolamento e Sendable
- **Conceitos:**
  - Data race × race condition: não são a mesma coisa.
  - O actor como "dono" do estado e o **executor serial**.
  - Domínios de isolamento.
  - `nonisolated` e *global actors* (`@MainActor`).
  - `Sendable`: o que ele promete e como o compilador checa.
  - `sending` e *region-based isolation*.
  - `@unchecked Sendable` (quando é honesto).
  - Swift 6.2+: `nonisolated(nonsending)` por padrão, `@concurrent` e
    *default actor isolation*. O que mudou e por quê.
- **Lab:**
  1. Uma classe com dicionário compartilhado.
  2. O mesmo dicionário com `swift run --sanitize=thread`: o TSan aponta o
     data race.
  3. O conserto com actor. E o erro de compilação que o Swift 6 dá *antes*
     de rodar.
- **Entregável:**
  - `ThumbnailCache` como actor, com LRU em memória e limite por custo
    (bytes).
- **Testes:**
  - Hit, miss, despejo LRU e limite de custo.
  - Acesso concorrente com 1.000 Tasks.
- **Perguntas:**
  1. Data race × race condition: um actor resolve qual?
  2. O que é Sendable e por que o compilador exige isso para atravessar
     isolamento?
  3. Quando um `@unchecked Sendable` é aceitável? Como você justificaria num
     code review?
  4. O que mudou no Swift 6.2 sobre onde uma função `async` não isolada roda?

#### Dia 5 — SIMULADO 1 + Thread Sanitizer
- **Simulado:** Dias 1–4. "Explique o caminho de uma miniatura, do pedido até
  a imagem na mão, dizendo em que thread e em que isolamento cada passo
  roda."
- **Consolidação:**
  - Rodar toda a suíte com `swift test --sanitize=thread`.
  - Ler os relatórios do TSan.
  - Refatorar o que você não soube defender.
- **Novo (curto):** `Thumbnail` e o debate do `@unchecked Sendable` em
  `CGImage`. Verificamos no SDK o que a Apple declara hoje.

### Fase 2 — Concurrency avançada (Dias 6–10)

#### Dia 6 — Reentrância de actors e deduplicação
- **Conceitos:**
  - Actor **não** é uma fila serial de funções inteiras. Cada `await` dentro
    dele abre a porta para outra chamada entrar.
  - O padrão "checar → await → escrever" e por que ele quebra.
  - Invariantes antes de cada `await`.
  - O dicionário de `Task` em andamento.
- **Lab:**
  1. Um cache que gera a mesma miniatura 10 vezes para 10 pedidos
     simultâneos.
  2. Prever o resultado, rodar, explicar e consertar.
- **Entregável:**
  - Deduplicação *in-flight* no `ThumbnailCache`: pedidos iguais esperam a
    mesma `Task`.
- **Testes:**
  - Um `FrameSource` fake que conta chamadas. 10 pedidos concorrentes do
    mesmo frame resultam em exatamente 1 chamada.
  - Teste de falha: um erro chega a todos que esperavam.
- **Perguntas:**
  1. O que é reentrância de actor? Dê um exemplo de bug.
  2. Por que actors são reentrantes e não bloqueiam até o fim da função?
  3. Como evitar trabalho duplicado em um cache async?

#### Dia 7 — Cancelamento cooperativo
- **Conceitos:**
  - Cancelamento é um **pedido**, não uma interrupção.
  - `Task.isCancelled` × `Task.checkCancellation()`.
  - `CancellationError`.
  - `withTaskCancellationHandler`: o handler roda em qualquer thread.
  - Propagação na árvore estruturada.
  - Tasks não estruturadas **não** são canceladas sozinhas.
  - O cancelamento na deduplicação: se um dos que esperam cancela, a Task
    compartilhada não pode morrer junto.
- **Lab:**
  1. Um loop pesado que ignora o cancelamento e continua gastando CPU.
  2. O mesmo loop consertado.
  3. Uma Task guardada que nunca é cancelada.
- **Entregável:**
  - Cancelamento no `ThumbnailPipeline`: mudou o zoom, cancela o que saiu
    da faixa visível.
  - Contagem de "quem ainda espera" na deduplicação.
- **Testes:**
  - Um fake que suspende até ser liberado.
  - Cancelar e checar que nada é entregue depois disso e que o
    `ScrubMetrics` conta o cancelamento.
- **Perguntas:**
  1. O que acontece quando você chama `cancel()` numa Task? E nos filhos?
  2. Como cancelar uma operação que não é Swift Concurrency (por exemplo, o
     AVFoundation)?
  3. Se dois clientes esperam o mesmo resultado e um cancela, o que deve
     acontecer?

#### Dia 8 — TaskGroup e paralelismo controlado
- **Conceitos:**
  - `withThrowingTaskGroup`: resultados em ordem de término.
  - O erro de um filho cancela os irmãos.
  - **Limite de concorrência** com janela deslizante: adiciona N, a cada
    `next()` adiciona mais um.
  - `withDiscardingTaskGroup`.
  - Prioridade por item (o visível primeiro).
  - Por que não disparar 300 Tasks de uma vez.
- **Lab:**
  1. Gerar 200 miniaturas sem limite e com limite 4.
  2. Medir tempo e memória.
  3. Ver no Instruments (Swift Concurrency template) quantas Tasks ficam
     vivas.
- **Entregável:**
  - `ThumbnailPipeline` paralelo com limite configurável, entregando cada
    miniatura assim que fica pronta.
- **Testes:**
  - Um fake que mede o pico de chamadas simultâneas, que nunca pode passar
    do limite.
  - Ordem de prioridade.
  - O erro de um item não derruba os outros (decisão de design que vamos
    discutir).
- **Perguntas:**
  1. `async let` × TaskGroup: quando cada um?
  2. Como você limita a concorrência em Swift Concurrency?
  3. O que acontece com os outros filhos quando um filho lança erro?

#### Dia 9 — AsyncSequence e AsyncStream
- **Conceitos:**
  - O protocolo `AsyncSequence` e o `for await`.
  - `AsyncStream.makeStream(of:)`.
  - `onTermination` (quando ele dispara).
  - `bufferingPolicy` e *backpressure*.
  - Um consumidor só.
  - `AsyncThrowingStream`.
  - Quem é dono da continuation e como isso cria ciclos.
  - `AVAssetReader` não é Sendable: como isolar.
- **Lab:**
  1. Um stream sem `onTermination` que deixa o produtor rodando depois que o
     consumidor sumiu.
  2. A diferença entre `.bufferingNewest(1)` e `.unbounded` com um produtor
     rápido.
- **Entregável:**
  - `AudioSampleSource` e `WaveformAnalyzer`: lê o PCM, reduz para N barras
    (pico/RMS) e publica um `AsyncStream` de progresso com o resultado no fim.
  - Cancelamento dentro do loop de leitura.
- **Testes:**
  - Uma fonte de áudio fake com uma senoide conhecida: as barras batem com o
    esperado.
  - A ordem e os valores do progresso.
  - Cancelar no meio para a leitura.
- **Perguntas:**
  1. Como você expõe um fluxo de eventos com async/await?
  2. O que acontece com o produtor quando o consumidor para de iterar?
  3. Que buffering policy você usa para progresso? E para eventos que não
     podem se perder?

#### Dia 10 — SIMULADO 2 + tempo determinístico
- **Simulado:** Dias 1–9, com foco em reentrância, cancelamento e TaskGroup.
  Exercício: um "code review ao vivo" de um trecho com 4 bugs de concorrência
  escondidos.
- **Novo:**
  - O protocolo `Clock`: `ContinuousClock` × `SuspendingClock`.
  - Escrevemos um `ManualClock` para testes.
  - O `Debouncer` do scrub (só gera a miniatura de alta qualidade quando o
    dedo para por 150 ms).
- **Testes:**
  - Debounce testado avançando o relógio manualmente, sem nenhum `sleep`.
- **Perguntas:**
  1. Como você testa código que depende de tempo sem deixar o teste lento ou
     instável?
  2. Por que `Task.sleep` em teste é um cheiro ruim?

### Fase 3 — Memória e thread safety (Dias 11–12)

#### Dia 11 — ARC a fundo e retain cycles
- **Conceitos:**
  - Contagem de referências: strong, weak e unowned, e o que acontece na
    memória (side table, zeroing).
  - Ciclos em closures.
  - **Tasks capturam e seguram `self`** até terminar: quando `[weak self]`
    ajuda e quando não muda nada.
  - Tasks infinitas (um `for await` num model) e quem as cancela.
  - `deinit` em classes isoladas.
  - `unowned` × `weak`: o custo do erro.
- **Lab:**
  1. Um model com `Task { for await ... }` que nunca morre.
  2. Ver o ciclo no Memory Graph Debugger (no simulador).
  3. Consertar e provar que consertou.
- **Entregável:**
  - O ciclo de vida do `TimelineModel`: `start()`/`stop()`, as Tasks
    guardadas e canceladas.
  - Nenhuma captura forte indevida.
- **Testes:**
  - Teste de vazamento: criar o model numa função, guardar uma referência
    `weak` e esperar `nil` depois.
- **Perguntas:**
  1. Uma `Task { self.algo() }` cria retain cycle? Explique com precisão.
  2. weak × unowned: quando cada um? O que acontece se o unowned estiver
     errado?
  3. Como você acha um vazamento num app real?

#### Dia 12 — Thread safety sem actors: locks, filas e quando cada um ganha
- **Conceitos:**
  - Locks: `Mutex` (módulo Synchronization, o que usamos), `NSLock` e
    `OSAllocatedUnfairLock` (o que você encontra em código mais antigo).
  - Atomics.
  - Filas seriais do GCD (o mundo legado).
  - **Lock × actor:**
    - o lock é síncrono e sem suspensão, bom para seções críticas curtas;
    - o actor é async e serializa por mensagens.
  - Deadlock e inversão de prioridade.
  - Por que nunca segurar um lock atravessando um `await`.
  - `NSCache` (é thread-safe; e por que não o usamos no cache principal).
- **Lab:**
  1. Um deadlock com `DispatchQueue.main.sync` vindo da main.
  2. Um lock não recursivo pego duas vezes.
  3. Comparar a latência de lock × actor num contador quente.
- **Entregável:**
  - `ScrubMetrics` (Sendable via `Mutex`) lido de forma síncrona pela UI.
- **Testes:**
  - Incremento concorrente sem perder contagem, sob TSan.
- **Perguntas:**
  1. Quando você escolheria um lock em vez de um actor?
  2. Como acontece um deadlock? E uma inversão de prioridade?
  3. Por que o compilador reclama de lock em contexto async (e o que é
     `withLock`)?

### Fase 4 — SwiftUI com profundidade (Dias 13–16)

#### Dia 13 — O modelo mental do SwiftUI
- **Conceitos:**
  - A view é **valor** e descrição, não objeto na tela.
  - **Identidade** estrutural × explícita.
  - **Tempo de vida** do estado.
  - Como o `@Observable` rastreia dependências (só o que o `body` leu) ×
    `ObservableObject`.
  - `@State`, `@Bindable`, `@Environment`.
  - Por que as views são `@MainActor`.
  - `.task` e `.task(id:)`: a ponte com concurrency (cancela sozinho ao
    sumir ou trocar o id).
- **Lab:**
  1. Contar quantas vezes um `body` roda com `ObservableObject` ×
     `@Observable` (`Self._printChanges()`).
  2. Um `if/else` que destrói o estado sem você perceber.
- **Entregável:**
  - `TimelineModel` `@MainActor @Observable`.
  - `ThumbnailStrip` que pede só as miniaturas visíveis com
    `.task(id: visibleRange)`.
- **Testes:**
  - O model testado sem view: zoom muda a faixa e a faixa muda os pedidos.
- **Perguntas:**
  1. Como o SwiftUI decide o que redesenhar?
  2. O que é identidade de view e por que ela importa para o estado?
  3. `.task` × `onAppear` + `Task {}`: qual a diferença no cancelamento?

#### Dia 14 — Layout e desenho
- **Conceitos:**
  - O algoritmo de layout: o pai propõe, o filho escolhe, o pai posiciona.
  - `GeometryReader` (e seus problemas) × `onGeometryChange` × o protocolo
    `Layout`.
  - `Canvas` para desenhar muita coisa barato.
  - `drawingGroup`.
  - Custo de redesenho e views `Equatable`.
- **Lab:**
  1. Desenhar 2.000 barras da forma de onda com 2.000 `Rectangle` × um
     `Canvas`.
  2. Medir com o instrumento de SwiftUI do Instruments.
- **Entregável:**
  - `WaveformView` com `Canvas`.
  - O `ThumbnailStrip` com um `Layout` próprio que encaixa as miniaturas
    pelo tempo.
- **Testes:**
  - O `Layout` testado direto: chamamos `sizeThatFits`/`placeSubviews` com
    propostas conhecidas.
  - A redução de barras para a largura.
- **Perguntas:**
  1. Explique o processo de layout do SwiftUI.
  2. Quando você usa `Canvas` em vez de views?
  3. Por que evitar `GeometryReader` e o que usar no lugar?

#### Dia 15 — SIMULADO 3 + performance
- **Simulado:**
  - Memória e SwiftUI.
  - "Esta tela trava no scrub: como você investiga?"
  - Revisão cruzada de concurrency.
- **Novo:**
  - O Instruments na timeline: Time Profiler, Hangs, SwiftUI e Swift
    Concurrency.
  - Achar e consertar um problema real de performance no nosso código, se
    existir; se não, num lab plantado.

#### Dia 16 — Gestos, animação e acessibilidade
- **Conceitos:**
  - `DragGesture` e `MagnifyGesture`.
  - `@GestureState` × `@State`.
  - Gestos simultâneos × exclusivos.
  - Animação, transação e `withAnimation`.
  - O que animar e o que não animar durante o scrub.
  - Acessibilidade: `accessibilityAdjustableAction`, `accessibilityValue`,
    VoiceOver e Dynamic Type.
- **Lab:**
  - Um gesto de zoom que briga com o drag. Prever qual ganha e por quê.
- **Entregável:**
  - A view pública `ScrubTimeline`, com a API final (`Binding` de tempo,
    callbacks e configuração).
  - Scrub e zoom.
  - Playhead animado.
  - VoiceOver funcionando.
- **Testes:**
  - A conversão de posição em tempo (a matemática pura, isolada da view).
  - A ação ajustável muda o tempo no passo certo.
- **Perguntas:**
  1. `@GestureState` × `@State`: por que existem os dois?
  2. Como você tornaria um componente de scrub acessível?
  3. Como você desenharia a API pública desse componente? (`Binding` ×
     callback, e o que fica configurável.)

### Fase 5 — Testes de UI e open source (Dias 17–20)

#### Dia 17 — Testando views: snapshot e alternativas
- **Conceitos:**
  - A pirâmide de testes de UI.
  - Testar o **model** primeiro (mais barato e estável).
  - **Snapshot testing** (`swift-snapshot-testing`): como funciona, record ×
    verify, determinismo (fonte fake, tamanho, escala, aparência, fuso).
  - Onde rodar: no simulador iOS fixo, porque o snapshot muda entre
    plataformas e versões.
  - ViewInspector: o que é, prós e contras (inspeciona a árvore por
    reflexão e quebra entre versões).
  - Por que vamos **discutir** o ViewInspector sem adotar.
  - `ImageRenderer` como alternativa sem dependência.
- **Lab:**
  - Um snapshot que quebra por causa de modo escuro e Dynamic Type. Tornar
    determinístico.
- **Entregável:**
  - `ScrubKitTests` com snapshots da timeline: vazia, carregando, com
    miniaturas, com forma de onda, dark e acessibilidade XL.
  - Adicionar `swift-snapshot-testing` **com a sua permissão**.
- **Testes:** os próprios snapshots e uma falha proposital para ler o diff.
- **Perguntas:**
  1. Como você testa uma view SwiftUI? O que você testa via model e o que
     via snapshot?
  2. Como deixar snapshot tests estáveis em CI?
  3. ViewInspector: usaria? Por quê?

#### Dia 18 — App demo + XCUITest
- **Conceitos:**
  - Como o XCUITest funciona: outro processo, árvore de acessibilidade.
  - `accessibilityIdentifier`.
  - Launch arguments para injetar uma fonte fake.
  - Esperas (`waitForExistence`) × flakiness.
  - Page object.
  - Gestos sintéticos (arrastar, pinça).
  - O que vale e o que não vale testar em UI test.
- **Lab:**
  - Um teste instável por espera fixa. Consertar com espera por condição.
- **Entregável:**
  - O app `Demo/` com um vídeo fixture e um player que obedece à timeline.
  - 3–4 UI tests: arrastar muda o tempo, zoom muda as miniaturas e o
    VoiceOver lê o valor.
- **Testes:** os próprios UI tests, rodando no simulador.
- **Perguntas:**
  1. Como você evita UI tests flaky?
  2. Como você injeta dependências num app sob XCUITest?
  3. Snapshot × UI test × unit test: onde fica cada um na pirâmide?

#### Dia 19 — Pronto para open source
- **Conceitos:**
  - Desenho de API pública: controle de acesso e o que fica `public`.
  - Estabilidade e versionamento semântico.
  - DocC: catálogo, artigos e tutorial.
  - README que vende em 30 segundos.
  - Licença (MIT × Apache).
  - CI com GitHub Actions: `swift test` no macOS e snapshots no simulador.
  - CHANGELOG e tag `0.1.0`.
- **Entregável:**
  - README com GIF do demo.
  - DocC.
  - LICENSE.
  - `.github/workflows/ci.yml` (escrito e validado localmente, **sem push**).
  - Revisão final de API.
- **Perguntas:**
  1. O que você leva em conta ao desenhar a API pública de um SDK?
  2. Como você evitaria quebrar quem já usa a lib?

#### Dia 20 — SIMULADO FINAL
- **Entrevista completa:**
  - Pitch de 2 minutos do ScrubKit.
  - *System design*: "desenhe um scrubber de vídeo com miniaturas para um app
    com milhões de usuários".
  - Rodada relâmpago das ~60 perguntas da trilha.
  - Code review ao vivo.
- **Depois:**
  - Publicar no GitHub **se e quando você pedir**.

---

## 5. Entregáveis de estudo (por dia)

- `notes/dia-NN.md`:
  - documento no estilo da Sessão 1, com 8–12 partes (A ideia, O problema,
    Analogia, Vocabulário, No nosso projeto, Exercício, Pra fixar);
  - "A história inteira em 60 segundos";
  - "As 10 perguntas, com respostas";
  - glossário;
  - checklist "Antes de seguir".

  Aqui ele desce um nível, até o que o runtime faz.
- `notes/revisao.md`: a lista viva da revisão espaçada (o que você embolou e
  quando revisar).
- No fim: `notes/cola-de-entrevista.md`, com todas as respostas de 60s e as
  perguntas da trilha num lugar só.

## 6. Riscos e como lidamos

| Risco | Mitigação |
|---|---|
| AVFoundation instável ou lento em teste | Toda lógica passa pelos protocolos `FrameSource`/`AudioSampleSource`, com fakes. O AVFoundation real é testado só contra o fixture gerado. |
| Snapshot muda entre versões de Xcode ou simulador | Simulador e configuração fixos, documentados no README. Gravar de novo ao trocar de Xcode é um passo explícito. |
| Teoria demais, código de menos (ou o contrário) | O formato do dia fixa o tempo. Os simulados mostram onde está o buraco. |
| Esquecer depois de 2 semanas | Revisão espaçada diária, a cola de entrevista e o lab de "quebrar de propósito". |
| API do Swift ou do SDK diferente do que eu lembro | O alvo é o SDK mais novo (iOS/macOS 27). Antes de cada dia, confirmo as APIs no SDK instalado (Xcode 27.2, Swift 6.4) e digo quando não tenho certeza. |

## 7. Decisões que ficam para a hora

- O nome final das APIs públicas (Dia 16, com você).
- Erro de um item no pipeline: falha silenciosa com placeholder ou erro
  exposto (Dia 8).
- Licença (Dia 19).
- Se o `Labs/` vai para o repo público ou fica só local (Dia 19).
