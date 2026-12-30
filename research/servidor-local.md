# Pesquisa: arquitetura do servidor local de análise

Ticket: [#8](https://github.com/fePremazzi/tennis_coach/issues/8) · Mapa: [#1](https://github.com/fePremazzi/tennis_coach/issues/1) · Data: 2026-12-29

> Documento descartável (branch de pesquisa, nunca mesclada). Vocabulário conforme [GLOSSARY.md](../GLOSSARY.md).

## Pergunta

Como estruturar o servidor Python que roda no PC do Jogador: framework de API, fila assíncrona de processamento de vídeo, armazenamento de Sessões/Golpes/Esqueletos, uso de GPU, descoberta pelo celular na rede local, segurança na LAN, chamada ao Claude para o texto explicativo, e requisitos de hardware.

## Resposta curta

**Um único processo FastAPI (uvicorn) + um processo worker separado, com fila persistente em SQLite (Huey `SqliteHuey`, 1 worker), metadados em SQLite e arquivos (vídeos e Esqueletos) no disco; inferência de pose na GPU NVIDIA via CUDA (PyTorch ou ONNX Runtime CUDA EP), com CPU como fallback; o servidor anuncia-se por mDNS (`_tenniscoach._tcp`) e também mostra um QR code com IP+token; autenticação por token Bearer de pareamento; Claude chamado pelo worker com o SDK oficial `anthropic` depois da Comparação.** O PC do Jogador (RTX 4090 Laptop 16 GB, i9-13900HX, 64 GB RAM) sobra para o MVP.

## Hardware do PC do Jogador (medido)

Coletado com `Get-CimInstance` e `nvidia-smi` em 2026-12-29:

| Componente | Valor |
|---|---|
| GPU dedicada | NVIDIA GeForce RTX 4090 Laptop GPU, **16 376 MiB VRAM**, driver 610.88 |
| GPU integrada | Intel UHD Graphics |
| CPU | Intel Core i9-13900HX, 24 núcleos / 32 threads |
| RAM | 63,7 GB |
| Disco | C: 3,8 TB (1,8 TB livres); G: 400 GB (230 GB livres) |
| Software já presente | Python 3.12.2, FFmpeg 9.1 (gyan.dev full build) |
| SO | Windows 11 Home |

Observação: o `AdapterRAM` do WMI reporta 4 GB para a 4090 (campo de 32 bits, truncado); o valor correto é o do `nvidia-smi`.

## Recomendação por tema

### 1. Framework de API: FastAPI + uvicorn

- FastAPI dá upload multipart, validação Pydantic, OpenAPI automático (útil para gerar o cliente TypeScript do app React Native/web) e servir arquivos estáticos (o próprio webapp pode ser servido pelo servidor, eliminando CORS e descoberta para o navegador).
- **Não** usar `BackgroundTasks` do FastAPI para o processamento de vídeo. A própria documentação diz que, para "computação pesada em background" que não precisa rodar no mesmo processo, é melhor uma ferramenta de fila dedicada ([FastAPI — Background Tasks, seção *Caveat*](https://fastapi.tiangolo.com/tutorial/background-tasks/)). `BackgroundTasks` roda no mesmo processo do servidor, morre com ele e não tem persistência.
- Endpoints mínimos: `POST /sessoes` (upload, retorna id + status `na_fila`), `GET /sessoes/{id}` (status/progresso), `GET /sessoes/{id}/golpes`, `PATCH /golpes/{id}` (correção manual de Tipo/limites), `GET /golpes/{id}/esqueleto`, `GET /golpes/{id}/comparacao`, `GET /midia/...` (vídeo com suporte a Range para o player), `GET /health`.
- Progresso: polling a cada 1–2 s é suficiente para um usuário; SSE (`text/event-stream`) é um bônus opcional.

### 2. Fila assíncrona: Huey com backend SQLite, 1 worker

- **Celery está fora**: "Does Celery support Windows? **No.** Since Celery 4.x, Windows is no longer supported" ([Celery FAQ](https://docs.celeryq.dev/en/stable/faq.html)). Além disso exige broker (Redis/RabbitMQ), que é infraestrutura demais para um PC pessoal.
- **Huey** suporta "redis, postgres, **sqlite**, file-system, or in-memory storage" e tem zero dependências obrigatórias ([Huey docs](https://huey.readthedocs.io/en/latest/)). Com `SqliteHuey` a fila sobrevive a reinícios do PC sem nenhum serviço extra.
- **1 worker** (concorrência 1): a GPU é o gargalo e processar Sessões em série evita disputa de VRAM; o ONNX Runtime com DirectML, inclusive, não aceita chamadas `Run` concorrentes na mesma sessão ([ORT DirectML EP](https://onnxruntime.ai/docs/execution-providers/DirectML-ExecutionProvider.html)).
- Pipeline de uma Sessão como tarefas encadeadas (cada etapa grava seu resultado, então dá para reprocessar a partir de qualquer etapa):
  1. `normalizar` — FFmpeg: transcodifica para H.264/CFR, extrai fps/duração, gera proxy de baixa resolução para o player.
  2. `extrair_esqueletos` — pose quadro a quadro na GPU (modelo decidido no ticket de visão computacional).
  3. `recortar_golpes` — segmentação da Sessão em Golpes + classificação do Tipo de Golpe.
  4. `comparar` — por Golpe, Comparação fase a fase com o Pro de Referência compatível com o Perfil de Jogador.
  5. `explicar` — chamada ao Claude (ver §6).
- Alternativa equivalente se Huey incomodar: uma tabela `jobs` no próprio SQLite + um processo worker que faz polling. O ponto essencial é: **fila persistente + processo separado + concorrência 1**.

### 3. Armazenamento: SQLite para metadados, disco para mídia e Esqueletos

```
%LOCALAPPDATA%\TennisCoach\   (ou um diretório configurável, p.ex. no G:)
  tennis.db                     SQLite em modo WAL
  sessoes\{sessao_id}\
    original.mp4                vídeo enviado (intocado)
    proxy.mp4                   versão leve para o player do Coaching
    esqueletos.npz              array [quadros × articulações × (x,y,z,conf)] da Sessão inteira
  referencias\{pro}\{golpe_id}.npz   só Esqueletos de Clipes de Referência (nada de vídeo de terceiros)
```

- Tabelas: `sessao`, `golpe` (sessao_id, tipo, quadro_inicio, quadro_fim, corrigido_manualmente), `fase` (golpe_id, nome, quadro_inicio, quadro_fim), `comparacao` (golpe_id, golpe_referencia_id, nota, metricas JSON, texto_claude), `perfil_jogador`, `pro_referencia`, `job`.
- O Esqueleto **não** vai em linhas do SQLite: um vídeo de 60 fps com 33 pontos × 4 floats ≈ 32 KB/s; um arquivo `.npz` (ou Parquet) por Sessão é simples e rápido. O Golpe só guarda o intervalo de quadros.
- Ordem de grandeza: vídeo de celular 1080p60 ≈ 100–200 MB/min; 1 h de treino por semana ≈ 6–12 GB/semana → os 1,8 TB livres duram anos, mas convém uma política de apagar `original.mp4` antigos mantendo proxy + Esqueleto.
- SQLite em WAL aguenta tranquilamente o API (leitura) e o worker (escrita) em processos diferentes.

### 4. GPU: CUDA na NVIDIA, CPU como fallback

- Com uma RTX 4090 Laptop, o caminho natural é **CUDA**: PyTorch com wheels CUDA para Windows ([pytorch.org/get-started](https://pytorch.org/get-started/locally/)) ou ONNX Runtime com CUDA EP.
- **DirectML** só faz sentido se um dia houver GPU não‑NVIDIA; ele está "in sustained engineering", com o desenvolvimento novo migrado para WinML ([ORT DirectML EP](https://onnxruntime.ai/docs/execution-providers/DirectML-ExecutionProvider.html)). Não apostar nele.
- **MediaPipe Pose Landmarker** (33 pontos 3D, [docs](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker/python)) é uma opção de pose; no pacote Python para Windows ele roda na prática em CPU (o delegate de GPU do Python não é suportado no Windows — **confirmar no protótipo**). No i9-13900HX isso ainda deve ser mais rápido que tempo real para 1 pessoa, então é um fallback aceitável.
- Desenhar o módulo de pose atrás de uma interface `extrair_esqueletos(video) -> array` com backends `cuda` / `cpu` escolhidos na inicialização (`torch.cuda.is_available()` ou `onnxruntime.get_available_providers()`), registrando no log qual foi usado.
- O worker deve carregar o modelo **uma vez** (no início do processo) e reutilizar; 16 GB de VRAM cabem com folga qualquer modelo de pose top‑down (detector + RTMPose/ViTPose) e até um rastreador de bola na fase 2.

### 5. Descoberta na rede local e acesso do celular

Três camadas, da mais automática à mais robusta:

1. **mDNS/DNS‑SD**: o servidor anuncia `_tenniscoach._tcp.local.` com `python-zeroconf` (pip, CPython 3.11+, sem depender de Bonjour/Avahi — [PyPI zeroconf](https://pypi.org/project/zeroconf/)). No app, `react-native-zeroconf` faz a busca em iOS/Android e suporta Expo SDK 55+ ([repo](https://github.com/balthazar/react-native-zeroconf)) — é módulo nativo, então exige **development build** do Expo (não roda no Expo Go).
2. **QR code de pareamento**: o servidor mostra (no console/na página `/` do PC) um QR com `http://<ip>:<porta>` + token. Resolve descoberta **e** autenticação em um gesto, e funciona mesmo se mDNS falhar (redes com isolamento de clientes, VPN etc.).
3. **IP fixo**: reserva DHCP no roteador para o PC; o app guarda o último endereço que funcionou e só redescobre se falhar.

- **Webapp**: navegadores não fazem DNS‑SD; a solução é o próprio servidor servir o webapp (`http://<ip>:8000/`), então "descoberta" = abrir o endereço/QR.
- **iOS**: acessar a rede local exige `NSLocalNetworkUsageDescription` no Info.plist (prompt de permissão) ([Apple](https://developer.apple.com/documentation/bundleresources/information-property-list/nslocalnetworkusagedescription)) e, para Bonjour, declarar o tipo de serviço em `NSBonjourServices`. HTTP sem TLS para IP local precisa da exceção ATS `NSAllowsLocalNetworking`.
- **Android**: tráfego HTTP em claro é bloqueado por padrão para apps modernos; liberar via network security config / `usesCleartextTraffic` (no Expo, via `expo-build-properties`) ([Android — cleartext](https://developer.android.com/privacy-and-security/risks/cleartext-communications)).
- **Windows**: o primeiro bind em `0.0.0.0` dispara o prompt do Firewall; criar regra de entrada só para a porta do servidor e só no perfil **Privado**; a rede Wi‑Fi de casa precisa estar marcada como Privada (no perfil Público o mDNS e a porta ficam bloqueados).

### 6. Chamada ao Claude

- Feita pelo **worker**, depois da Comparação, nunca no request HTTP do app. Resultado gravado em `comparacao.texto_claude`; se a API falhar, a Comparação continua válida e o texto fica "pendente" para retentativa.
- SDK oficial Python `anthropic`; chave em variável de ambiente `ANTHROPIC_API_KEY` no PC (nunca no app).
- Entrada: só dados numéricos (métricas por Fase, nota, diferenças de ângulos vs. Pro), nunca o vídeo — barato e privado. Saída com **structured outputs** (`output_config.format` / `client.messages.parse()`) para obter `{resumo, correcoes[], pontos_fortes[]}` em PT‑BR.
- Modelos atuais (preço por 1M tokens entrada/saída): `claude-opus-5-5` $4/$20, `claude-sonnet-5-5` $2/$10, `claude-haiku-5-5` $0,10/$0,50. Para ~5k tokens de entrada e ~1k de saída por Golpe: Opus ≈ US$ 0,04, Sonnet ≈ US$ 0,02, Haiku ≈ US$ 0,001. A escolha do modelo/prompt fica para o ticket de **Feedback do Claude**; arquiteturalmente basta deixar o id do modelo configurável.
- Cachear o prompt de sistema (descrição das Fases, critérios técnicos) com prompt caching reduz custo quando várias análises rodam em sequência.

### 7. Segurança na LAN

- Servidor escuta na LAN, mas **toda rota exige `Authorization: Bearer <token>`**; o token é gerado na primeira execução, guardado no PC e transferido ao celular pelo QR de pareamento. Rotas de mídia aceitam o token também em query string assinada de curta duração (players de vídeo nem sempre mandam header).
- Limite de tamanho de upload e validação de tipo (ffprobe) antes de enfileirar; nomes de arquivo gerados pelo servidor (nunca o nome enviado) para evitar path traversal.
- HTTP em claro é aceitável no MVP (rede doméstica, um usuário, token). TLS na LAN exige certificado autoassinado + pinning no app — complexidade que só compensa junto com **acesso remoto** (ver perguntas abertas).
- Nunca expor a porta no roteador (sem port forwarding).

### 8. Requisitos de hardware (estimativa)

| Nível | Requisito | Efeito |
|---|---|---|
| Mínimo | CPU 6+ núcleos, 16 GB RAM, sem GPU, SSD com 100+ GB livres | Pose em CPU; uma Sessão de 10 min pode levar alguns minutos a dezenas de minutos dependendo do modelo |
| Recomendado | GPU NVIDIA com 8+ GB VRAM (CUDA), 32 GB RAM | Pose mais rápida que tempo real com modelos top‑down de boa precisão |
| PC do Jogador | RTX 4090 Laptop 16 GB, i9‑13900HX, 64 GB | Sobra para o MVP e para a fase 2 (rastreamento de bola) |

Estimativas de throughput são de ordem de grandeza; devem ser medidas no protótipo de visão computacional, porque dependem do modelo escolhido.

Observação prática: notebook com GPU híbrida — garantir que `python.exe` use a GPU NVIDIA (Painel NVIDIA / Configurações de Gráficos do Windows → "Alto desempenho") e que o PC esteja na tomada; em bateria a 4090 Laptop reduz muito o clock.

### 9. Execução no dia a dia

- Dois processos: `uvicorn app:api --host 0.0.0.0 --port 8000` e o consumidor Huey (1 worker). Um script `iniciar.ps1` (ou um pequeno launcher Python) sobe ambos; para iniciar com o Windows, Agendador de Tarefas "ao fazer logon" é o mais simples (serviço Windows complica acesso à GPU/sessão do usuário).
- Gerenciar dependências com `uv` e um `pyproject.toml` com extras `[cuda]`/`[cpu]`.
- Impedir que o Windows suspenda durante um job longo (`SetThreadExecutionState` no worker enquanto houver job).

## Diagrama

```
 Celular (Expo) / Navegador ──HTTP+Bearer──▶ FastAPI (uvicorn, :8000)
        ▲  mDNS _tenniscoach._tcp / QR          │  grava Sessão, enfileira job
        │                                       ▼
        │                               SQLite (WAL): metadados + fila Huey
        │                                       │
        │                                       ▼
        │                          Worker Huey (1) ── GPU CUDA (pose)
        │                           normalizar → esqueletos → golpes → comparar → explicar
        │                                       │                              │
        └──── polling status / mídia ◀── disco: vídeos, proxy, .npz      API Claude
```

## Perguntas abertas que a pesquisa levantou

1. **Acesso remoto** (já listado no mapa): se o Jogador quiser enviar Sessões da quadra pelo 4G, a opção mais simples é uma VPN mesh (ex.: Tailscale) em vez de expor o PC; isso também resolve TLS. Decidir antes de investir em TLS na LAN.
2. **Expo development build é obrigatório** se usar mDNS no app (módulo nativo). Isso conversa com o ticket de stack do app: se a decisão for ficar no Expo Go, a descoberta fica só por QR/IP manual.
3. **Política de retenção de vídeos**: apagar originais após N dias mantendo proxy + Esqueleto? Afeta a possibilidade de reprocessar com um modelo de pose melhor no futuro.
4. **Upload de vídeos grandes pela Wi‑Fi**: Sessões de 1 h em 4K podem passar de 10 GB; avaliar upload retomável (chunks) ou compressão no celular antes do envio.
5. **MediaPipe vs. modelo CUDA**: a escolha do modelo de pose (ticket de visão computacional) define se a GPU é realmente usada; confirmar no protótipo o throughput real no PC.
6. **PC desligado/dormindo**: o celular deve permitir gravar/enfileirar localmente e enviar quando o servidor aparecer?

## Fontes

- FastAPI — Background Tasks: https://fastapi.tiangolo.com/tutorial/background-tasks/
- Celery FAQ — suporte a Windows: https://docs.celeryq.dev/en/stable/faq.html
- Huey — documentação: https://huey.readthedocs.io/en/latest/
- ONNX Runtime — DirectML Execution Provider: https://onnxruntime.ai/docs/execution-providers/DirectML-ExecutionProvider.html
- PyTorch — instalação local: https://pytorch.org/get-started/locally/
- MediaPipe Pose Landmarker (Python): https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker/python
- python-zeroconf (PyPI): https://pypi.org/project/zeroconf/
- react-native-zeroconf: https://github.com/balthazar/react-native-zeroconf
- Apple — NSLocalNetworkUsageDescription: https://developer.apple.com/documentation/bundleresources/information-property-list/nslocalnetworkusagedescription
- Android — Cleartext communications: https://developer.android.com/privacy-and-security/risks/cleartext-communications
- Claude API — modelos e preços: referência do SDK oficial (`claude-api` skill, tabela de modelos em cache de 2026-11-03); preços atuais em https://platform.claude.com/docs/en/about-claude/pricing
- Hardware: `Get-CimInstance Win32_VideoController/Win32_Processor/Win32_ComputerSystem/Win32_LogicalDisk` e `nvidia-smi`, executados no PC do Jogador em 2026-12-29.
