# Pesquisa: recortar uma Sessão em Golpes e classificar o Tipo de Golpe

Ticket: [#4](https://github.com/fePremazzi/tennis_coach/issues/4) · Mapa: [#1](https://github.com/fePremazzi/tennis_coach/issues/1) · Data: 2026-12-29

## Pergunta

Como detectar automaticamente os instantes de cada **Golpe** num vídeo longo (**Sessão**) e classificar o **Tipo de Golpe** entre saque, forehand, backhand de uma mão, backhand de duas mãos, slice, dropshot, voleio e smash? Quais datasets públicos, abordagens e precisão esperada? Diferenciar slice de dropshot é viável?

## Resposta curta

1. **Recorte em duas etapas**: (a) detectar o *instante de contato* de cada Golpe; (b) recortar uma janela fixa em volta dele (≈ 1 s antes, 0,5 s depois) e classificar essa janela. Não é preciso um modelo de "segmentação temporal" genérico.
2. **Detecção do contato**: combinar o **pico de velocidade do punho** no Esqueleto (que já vamos extrair para o Coaching) com o **transiente de áudio do impacto**. Um detector só cinemático chega a F1 ≈ 86 % com erro médio de 81 ms; áudio é o sinal clássico e mais barato para isso.
3. **Classificação**: classificador leve sobre a **sequência do Esqueleto** (GRU / 1D-CNN / ST-GCN), não um modelo de vídeo pesado. Pré-treinar com THETIS e, principalmente, **re-treinar com os Golpes corrigidos pelo próprio Jogador**.
4. **Backhand 1 mão × 2 mãos não precisa ser classificado**: o Perfil de Jogador já diz qual o Jogador usa. O classificador vê só "backhand"; o tipo vem do Perfil. O mesmo vale para a mão dominante (espelhar o Esqueleto de canhotos).
5. **Slice × dropshot**: pelo movimento do corpo, **não é confiável**. O dropshot é um slice com swing mais curto e desacelerado; a diferença está no resultado da bola (curta, perto da rede). Recomendação: no MVP, uma classe "slice" com subtipo **dropshot marcado pelo Jogador** (ou sugerido depois, quando houver rastreamento da bola na fase 2).
6. **Precisão esperada**: saque / forehand / backhand / voleio / smash: alta (>90 % é comum em 3–4 classes grossas). Classes finas para jogadores *nunca vistos*: 63–74 % em 12 classes do THETIS. Para **um único jogador** com dados próprios, a literatura mostra ganho grande (+13 pontos no THETIS ao incluir o mesmo jogador no treino), por isso o ciclo de correção manual é a peça central.

## Datasets públicos

| Dataset | O que é | Tipos de Golpe cobertos (dos 8) | Licença / acesso | Uso para nós |
|---|---|---|---|---|
| **THETIS** (Gourgari et al., CVPRW 2013) | 8 374 sequências Kinect, 55 jogadores (31 iniciantes, 24 experientes), indoor, **sem bola**, cada clipe = 1 golpe já recortado. RGB 640×480, profundidade, silhueta, esqueleto 2D/3D (Kinect). 12 classes. | saque (flat, kick, slice), forehand (flat, open stance), **backhand 1 mão**, **backhand 2 mãos**, **slice** (forehand e backhand), **voleio** (forehand e backhand), **smash**. **Falta dropshot.** | Repositório sem arquivo de licença; pede citação. Tratar como uso acadêmico/pessoal. | Melhor base para **pré-treino do classificador**. Re-extrair o Esqueleto dos vídeos RGB com o *mesmo* estimador de pose que usaremos (o esqueleto Kinect é de outro domínio). |
| **F3Set-Tennis** (Liu et al., ICLR 2025) | 114 partidas de transmissão (YouTube), 75 jogadores, 11 584 clipes, eventos com *timestamp* por quadro e rótulos multi-nível. | saque, forehand (fh), backhand (bh), **slice**, **voleio**, **smash**, **drop (dropshot)**, lob. Não separa backhand 1×2 mãos. | Repo sem licença declarada; vídeos baixados do YouTube pelo usuário (lista de IDs). Só anotações no repo. | Único público com **dropshot** anotado. Útil como referência e para *spotting* de eventos, mas é ângulo de transmissão (jogador pequeno, câmera alta), diferente do celular em tripé. |
| **TenniSet** (Faulkner & Dick, DICTA 2017) | 5 partidas de transmissão, eventos temporais densos (saque e "hit"), 11 categorias de evento, legendas de comentário. | saque, golpe genérico (hit) por lado/jogador. Sem tipos finos. | Código MIT; dados no Google Drive do autor. | Referência para detecção de eventos em vídeo longo; pouco útil para tipo de golpe. |
| **E2E-Spot / "Tennis"** (Hong et al., ECCV 2022) e derivado **OSL-cls-tennis-public** (Hugging Face) | Partidas US Open etc.; eventos de *swing*/*serve*/quique por quadro. O derivado tem 17 511 clipes em 4 classes: `near/far_court_serve`, `near/far_court_swing`. | saque × golpe (sem forehand/backhand). | Código E2E-Spot: BSD-3-Clause. | Referência de método para *spotting* (detectar o quadro exato do evento). |
| Coleções pequenas em repositórios pessoais (ex.: `antoinekeller/tennis_shot_recognition`) | Anotação própria por teclado em vídeos do YouTube; MoveNet + RNN; classes forehand, backhand, saque, **neutro**. | saque, forehand, backhand. | Sem licença. | Bom **modelo de fluxo** (anotador por teclado + janela de 30 quadros + classe "neutro"), não como dado. |

**Conclusão sobre dados**: nenhum dataset público cobre os 8 Tipos de Golpe no ângulo que vamos filmar. THETIS cobre 7 dos 8 (falta dropshot) e é o melhor ponto de partida; o dado que realmente importa será o do próprio Jogador, rotulado via correção manual.

## Abordagens

### 1. Detectar o instante de cada Golpe (recorte)

| Sinal | Como | Evidência | Prós / contras |
|---|---|---|---|
| **Cinemático (Esqueleto)** | Pico da velocidade do punho dominante acima de um limiar, com supressão de não-máximos (≥ ~0,8 s entre golpes). | Hazarika et al. 2026: detector cinemático autônomo, **F1 85,65 %**, erro médio de **80,6 ms** contra 206 impactos de consenso (melhoria de +3,24 % sobre limiar simples). | Grátis (o Esqueleto já é extraído). Falsos positivos em gestos sem bola (*shadow swing*, pegar bola). |
| **Áudio do impacto** | Detecção de *onset* / transiente curto e de alta frequência no áudio. | Huang et al. 2011 (áudio + vídeo para *ball hits*); Baughman et al. MMSports 2019 (eventos de tênis só por áudio); Decorte et al. (padel, áudio + pose, F1 92 % para hits, citado em MDPI 2026). | Muito preciso no tempo quando o microfone está perto. Em quadra com vários jogadores, ouve impactos das quadras vizinhas e do adversário. |
| **Fusão** (recomendado) | Candidato = pico de punho; confirma/ajusta com transiente de áudio numa janela de ±150 ms; sem áudio → aceita só se a confiança cinemática for alta. | Huang et al. 2011 mostram que modo único é insuficiente e que a fusão e o intervalo entre golpes ajudam. | Simples, sem treino pesado; filtra golpes do adversário (sem pico de punho do Jogador). |
| **Spotting end-to-end** (E2E-Spot, F3ED) | Rede sobre os quadros que prevê o quadro do evento. | E2E-Spot (ECCV 2022), F3Set/F3ED (ICLR 2025). | Estado da arte em transmissão, mas precisa de GPU e de muitos dados anotados do nosso ângulo. Exagero para o MVP. |
| **Bola** (TrackNet etc.) | Mudança brusca de direção da bola perto da raquete. | TrackNet / TrackNetV3. | Pertence à fase 2 (Estatísticas). Útil depois para dropshot e para validar contatos. |

Depois do contato, o **Golpe** é a janela `[contato − 1,0 s, contato + 0,5 s]` (saque: janela maior, ~2 s antes, para pegar o lançamento da bola). As **Fases** (preparação, carregamento, contato, terminação) são definidas dentro dessa janela pelo módulo de Comparação, não pelo recorte.

### 2. Classificar o Tipo de Golpe

| Abordagem | Resultado reportado | Observação |
|---|---|---|
| Vídeo RGB, transformers (TimeSformer, Swin3D, MViT) no THETIS, **jogadores disjuntos** | 63–67 % (12 classes); saques são as classes mais difíceis | MDPI Appl. Sci. 2027, 17(1):160. Mesmo estudo: **87,75 %** quando o mesmo jogador está no treino (+13,4 pp em média). |
| SlowFast no THETIS | 74 % de generalização (12 classes) | Hovad et al., arXiv 2402.02545. |
| CNN-LSTM no THETIS consolidado em 6 classes | alta (forehand, backhand, voleio fh/bh, saque, smash) | Projeto `chow-vincent/tennis_action_recognition` (baixa confiança). |
| Pose monocular (MediaPipe) + Transformer, *leave-one-player-out*, 7 jogadores | Tipo de golpe: 74,27 % de acurácia, 65,37 % balanceada | Hazarika et al. 2026; desbalanceamento forte de classes. |
| Pose (MoveNet) + GRU, 4 classes (fh, bh, saque, neutro) | funcional em vídeo contínuo | `antoinekeller/tennis_shot_recognition`. |
| VideoMAE fine-tuned em TenniSet, 5 classes (topspin, slice, voleio, flat, smash) | 88–90 % (alegado pelo autor) | Modelo comunitário no Hugging Face; baixa confiança. |

**Por que Esqueleto e não vídeo**: o Esqueleto já é o artefato central do app (Glossário); um classificador sobre ~17 articulações × 45 quadros treina em segundos na CPU, é invariante a roupa/fundo e é fácil de espelhar para canhotos. Modelos de vídeo ganham alguns pontos por ver a raquete, mas custam GPU e muito mais dados.

### 3. Slice × dropshot

- O artigo da Springer (2026, "Vision foundation model based ... tennis movement recognition") afirma que golpes como dropshot e voleio "compartilham cinemática quase idêntica" e não se distinguem só por pistas visuais do corpo.
- O único dataset com *drop* anotado (F3Set) rotula pelo resultado da jogada em vídeo de transmissão, não pelo movimento.
- No THETIS, mesmo slice × golpe chapado (e saque flat × kick × slice) é onde os modelos mais erram.
- **Conclusão**: não é viável de forma confiável só pelo Esqueleto. Opções: (a) o Jogador marca "dropshot" na correção manual (subtipo de slice); (b) na fase 2, regra pela bola: velocidade baixa de saída + quique perto da rede.

## Recomendação para o projeto

Servidor Python no PC do Jogador; câmera de celular em tripé; um único Jogador.

1. **Estimativa de pose por quadro** (decidida no ticket de modelos de pose), rastreando só o Jogador (o maior/mais próximo da câmera).
2. **Detector de contato** = pico de velocidade do punho + confirmação por áudio (`librosa.onset` ou filtro passa-alta + envelope). Sem treino. Gera candidatos com confiança.
3. **Classificador de Tipo de Golpe** sobre a janela do Esqueleto, normalizado (centro no quadril, escala pelo tronco, espelhado se canhoto). Classes do modelo: `saque`, `forehand`, `backhand`, `slice`, `voleio`, `smash`, `nenhum`. Mapeamento para o Glossário:
   - `backhand` → backhand de uma mão ou de duas mãos conforme o **Perfil de Jogador**;
   - `slice` → slice, com subtipo **dropshot** escolhido pelo Jogador;
   - `nenhum` → descarta (falso positivo do detector).
   Começar com GRU/1D-CNN pequeno (ou ST-GCN via PYSKL/MMAction2 se precisar). Pré-treino: THETIS com Esqueleto re-extraído pelo nosso estimador de pose, juntando classes (forehand flat+open → forehand; backhand slice + forehand slice → slice; voleio fh+bh → voleio; 3 saques → saque).
4. **Ciclo de correção**: toda correção do Jogador (tipo, início/fim, "não é golpe") vira rótulo salvo junto com o Esqueleto. Re-treinar quando houver N novos rótulos (barato: segundos/minutos na CPU). Mostrar a confiança e pedir confirmação só nos golpes de baixa confiança (aprendizado ativo).
5. **Heurísticas como plano B / sanity check**: saque = ambos os punhos acima da cabeça antes do contato + primeiro golpe após pausa longa; smash = punho acima da cabeça no meio do ponto; voleio = pouco *backswing* e distância curta até a rede (exige calibração da quadra, fase 2).

## Novas perguntas para o plano

- **Ângulo da câmera do protocolo de filmagem** afeta tudo: o THETIS é frontal/lateral indoor, transmissões são de trás e do alto. O protocolo (ticket de filmagem) deve fixar um ângulo e o classificador deve ser treinado nesse ângulo.
- **Golpes do adversário / outras quadras**: o detector precisa saber qual pessoa é o Jogador (rastreamento + escolha manual na primeira vez?).
- **Áudio disponível?** Vídeos de terceiros (Clipes de Referência) às vezes vêm sem áudio útil (trilha/narração). Para Clipes de Referência o recorte provavelmente é manual mesmo.
- **Voleio vs. golpe de fundo** depende da posição em quadra; sem calibração da quadra (fase 2) só dá para usar a forma do swing. Aceitar erro no MVP?
- **Formato do rótulo**: guardar correções num formato exportável (ex.: JSON por Sessão com `frame_contato`, `inicio`, `fim`, `tipo`, `subtipo`, `origem: auto|manual`) para virar dataset de treino.
- **Lob** não está nos 8 Tipos de Golpe, mas aparece em F3Set e no jogo real. Classificar como forehand/backhand ou criar o tipo?

## Fontes

- THETIS — repositório e descrição: https://github.com/THETIS-dataset/dataset ; artigo: Gourgari et al., CVPRW 2013, https://openaccess.thecvf.com/content_cvpr_workshops_2013/W08/papers/Gourgari_THETIS_Three_Dimensional_2013_CVPR_paper.pdf
- F3Set — Liu et al., ICLR 2025, https://arxiv.org/abs/2504.08222 ; repositório e lista de elementos (`serve, return, stroke, fh, bh, gs, slice, volley, smash, drop, lob, ...`): https://github.com/F3Set/F3Set/tree/main/data/f3set-tennis
- TenniSet — Faulkner & Dick, DICTA 2017, https://github.com/HaydenFaulkner/Tennis (MIT), dados: https://github.com/HaydenFaulkner/Tennis/tree/master/data
- E2E-Spot — Hong et al., ECCV 2022, https://github.com/jhong93/spot (BSD-3-Clause); OSL-cls-tennis-public: https://huggingface.co/datasets/OpenSportsLab/OSL-cls-tennis-public
- Comparativo subject-independent no THETIS (TimeSformer 67,13 %, Swin3D 63,25 %, 87,75 % subject-dependent): MDPI Appl. Sci. 2027, 17(1):160, https://www.mdpi.com/2076-3417/17/1/160
- SlowFast no THETIS (74 %): Hovad et al., https://arxiv.org/abs/2402.02545
- Detector cinemático (F1 85,65 %, 80,6 ms) e classificação por pose LOPO (74,27 %): Hazarika et al., https://arxiv.org/abs/2606.15992
- Áudio + vídeo para detecção de golpes: Huang et al., AVSP 2011, https://isca-archive.org/avsp_2011/huang11_avsp.pdf ; eventos só por áudio: Baughman et al., MMSports 2019, https://shiqiang.wang/papers/AB_MMSports2019.pdf ; revisão citando padel áudio+pose F1 92 %: https://mdpi.com/2076-3417/16/14/7340
- Dropshot × voleio com cinemática quase idêntica: https://link.springer.com/article/10.1007/s44443-026-00741-3
- Pose + RNN com classe "neutro" e anotador por teclado: https://github.com/antoinekeller/tennis_shot_recognition
- VideoMAE em TenniSet (comunitário, baixa confiança): https://huggingface.co/vishnushenoy09/videomae-tennis-shottype
- TrackNetV3: https://github.com/qaz812345/TrackNetV3
