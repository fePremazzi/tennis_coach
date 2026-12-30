# Pesquisa: como detectar e rastrear a raquete no Esqueleto

Ticket: [#3](https://github.com/fePremazzi/tennis_coach/issues/3) (mapa [#1](https://github.com/fePremazzi/tennis_coach/issues/1)).
Data: 2026-12-29.

## Pergunta

Modelos de pose humana não detectam a raquete. Existem datasets/modelos que deem posição e orientação da raquete (cabo e cabeça) quadro a quadro? Qual o esforço para treinar/adaptar, e qual a precisão esperada no momento do contato?

## Resposta curta

- **Sim, existe um modelo pronto e aberto de pose de raquete**: o **RacketVision** (AAAI 2026, Oral) publica dataset, código e pesos sob **licença MIT** para um pipeline de dois estágios **RTMDet-M (caixa da raquete) + RTMPose-M (5 keypoints: `top`, `bottom`, `handle`, `left`, `right`)**, treinado com tênis, tênis de mesa e badminton. É o melhor ponto de partida para o projeto. [1][2][3]
- **Precisão reportada (tênis, imagens de transmissão 1080p)**: PCK@0.2 = **89,6%**, erro médio por keypoint (MPJPE) ≈ **5,3 px**, mAP@50 da detecção = **79,4%**. Os keypoints estruturais (`top`, `bottom`, `handle`) passam de **92–99%**; os laterais (`left`, `right`) ficam em **~80%**, por oclusão da mão, borrão de movimento e ângulo de visão. [1]
- **O que dá para extrair com confiança**: o **eixo cabo→cabeça em 2D** (ângulo da raquete no plano da imagem), a posição da cabeça e a trajetória dela. A **orientação da face** (aberta/fechada, fora do plano da imagem) é bem menos confiável: depende justamente dos keypoints laterais e da perspectiva, e não há como recuperá-la com rigor de um único vídeo 2D.
- **No momento do contato a precisão cai**: a cabeça da raquete se move a dezenas de m/s no impacto [7], o que, a 30 fps, significa ~1 m de deslocamento entre quadros e borrão forte; a 240 fps são ~15 cm por quadro. Para o saque e o contato, **filmar a 120–240 fps** é o que mais melhora a qualidade, mais do que qualquer ajuste de modelo.
- **Recomendação**: usar o RacketPose do RacketVision **zero-shot** no MVP, tanto nos Clipes de Referência (domínio igual ao do treino: transmissões) quanto nos vídeos do Jogador; avaliar em ~50 quadros anotados à mão do próprio Jogador; só fazer **fine-tuning** (200–500 quadros anotados, algumas horas de GPU) se a precisão nos vídeos de celular for ruim. A raquete deve ser um **componente opcional do Esqueleto** (o glossário já diz "quando disponível"): a Comparação e a nota não devem depender criticamente dela no MVP.

## Opções avaliadas

### 1. RacketVision / RacketPose (recomendado)

- **O que é**: benchmark com 1.672 clipes (435 mil quadros) de 942 transmissões profissionais do YouTube; para tênis, 431 clipes, 150.399 quadros e **7.395 raquetes anotadas** com caixa + 5 keypoints (anotação esparsa: 20% dos quadros de cada clipe). [1]
- **Modelo**: RTMDet-M detecta a raquete (3 classes por esporte); RTMPose-M estima os 5 keypoints. Treino multiesporte supera treino só em tênis (PCK 89,6 vs. 83,7). Avaliação é **single-frame** (sem contexto temporal). [1][3]
- **Licença**: repositório MIT [2]; dataset no Hugging Face marcado como MIT [4]. Observação: as imagens vêm de transmissões do YouTube, então o uso é coerente com o escopo pessoal do app, sem redistribuição.
- **Pesos**: `python download_checkpoints.py --module RacketPose` (HF `linfeng302/RacketVision-Models`) [2].
- **Dependências**: MMEngine/MMCV/MMDetection/MMPose, PyTorch 2.1.2 no README. O próprio README avisa que `mim install mmcv` pode falhar com CUDA ≥ 12.8 e exigir build de MMCV a partir do fonte [2]. No PC do Jogador (Windows), isso é o principal **risco de esforço**: provavelmente melhor rodar em WSL2/Docker, ou exportar o modelo para ONNX e rodar sem MMCV (a verificar no protótipo).
- **Adequação ao projeto**:
  - Clipes de Referência (transmissões de pros): domínio quase idêntico ao do treino. Boa expectativa.
  - Vídeos do Jogador (celular em tripé, mais perto, 30–240 fps): raquete maior na imagem (ajuda), mas outro ângulo, iluminação e câmera (domain gap). Precisa ser medido.
- **Esforço de fine-tuning**: o repositório já traz os configs de treino (`rtmdet_m_racket.py`, `rtmpose_m_racket.py`) [3]. Anotar no mesmo esquema COCO de 5 keypoints (CVAT ou Label Studio exportam COCO keypoints), 200–500 quadros do próprio Jogador cobrindo todos os Tipos de Golpe, e retreinar a partir dos pesos do RacketVision. Estimativa: 1–2 dias de anotação + algumas horas de GPU por rodada (estimativa nossa, não reportada no paper).

### 2. Detector genérico COCO (classe `tennis racket`) + rastreamento por máscara

- Qualquer detector treinado em COCO (ex.: família YOLO da Ultralytics, RTMDet) tem a classe **`tennis racket`** — mas só dá **caixa**, não cabo/cabeça.
- Para obter orientação, combinar com **SAM 2** (Meta, código e pesos **Apache 2.0**): clicar/inicializar a raquete num quadro e propagar a máscara pelo vídeo; a orientação sai do eixo principal da máscara (PCA) e a cabeça do lado mais largo. [5]
- Prós: zero anotação, licenças permissivas (SAM 2). Contras: a caixa COCO é ruidosa com borrão; máscara de raquete com cordas "vazadas" e borrada no contato é instável; ambiguidade cabo/cabeça precisa de regra (o cabo fica perto do punho do Esqueleto). SAM 2 é pesado para vídeos longos a 240 fps (precisa GPU).
- Ultralytics YOLO é **AGPL-3.0** — aceitável para uso pessoal, mas é uma restrição a registrar se o app algum dia for distribuído.
- Uso sugerido: **fallback** e ferramenta de **pré-anotação** para o fine-tuning da opção 1.

### 3. Treinar um modelo de keypoints próprio do zero

- Ex.: YOLO-pose com 5 keypoints customizados, ou RTMPose com dataset próprio. Existem datasets pequenos públicos (ex.: dataset de keypoints de raquete no Roboflow Universe, CC BY 4.0, poucas centenas de imagens) [6].
- Não se justifica: o RacketVision já dá pesos treinados em ~7,4 mil raquetes de tênis com licença MIT; partir dele e fazer fine-tuning é estritamente melhor.

### 4. Inferir a raquete só pelo Esqueleto (punho/antebraço)

- Prolongar o vetor cotovelo→punho dá uma aproximação grosseira do cabo, mas ignora a pronação e o ângulo do pulso, que são exatamente o que importa no contato. Útil só como **restrição/sanidade** (o `handle` previsto deve estar perto do punho da mão dominante) e para preencher lacunas curtas.

### 5. Pose 6DoF / 3D da raquete

- Trabalhos recentes fazem pose 6DoF de raquete (tênis de mesa) com keypoints + ajuste de orientação, mas com câmeras dedicadas/alta velocidade ou múltiplas vistas [8]. Fora do alcance do MVP com um único celular; registrar como possível evolução.

## Precisão esperada no momento do contato

| Fator | Efeito |
|---|---|
| Keypoints `top`/`bottom`/`handle` | PCK@0.2 de 92–99% em transmissões [1] — eixo 2D da raquete é confiável fora do contato. |
| Keypoints `left`/`right` | ~80% [1] — orientação da face e largura da cabeça são menos confiáveis. |
| Borrão de movimento | Pior justamente no contato; o paper cita o borrão como causa de erro nos laterais [1]. |
| Taxa de quadros | 30 fps: ~1 m de deslocamento da cabeça entre quadros no impacto (velocidade de dezenas de m/s [7]); o quadro exato do contato pode não existir. 240 fps: ~15 cm/quadro, contato capturado em 1–2 quadros. |
| Domínio (celular vs. transmissão) | Não medido em nenhuma fonte; precisa de avaliação própria. |

Consequências práticas:

- Determinar o **quadro de contato** pela raquete sozinha é frágil; combinar com o rastreamento da bola (outro ticket do mapa) e o pico de velocidade do punho no Esqueleto.
- Aplicar **suavização temporal** (ex.: filtro de Savitzky–Golay/Kalman) e interpolação nos quadros com baixa confiança; o modelo é single-frame e não usa contexto temporal [1].
- Tratar orientação da face como **qualitativa** (ex.: "face aberta demais") e não como ângulo numérico preciso.

## Recomendação para o MVP

1. Pipeline: detector de pessoa + pose do Esqueleto (outro ticket) → **RacketPose do RacketVision** na região do Jogador → associar a raquete ao Jogador (caixa mais próxima do punho dominante) → suavização temporal → salvar `handle`, `top`, `bottom`, `left`, `right` + confiança no Esqueleto.
2. Métricas derivadas da raquete: ângulo 2D do eixo cabo→topo, trajetória da cabeça (laço do forehand, "coçar as costas" no saque), posição da cabeça relativa ao corpo no contato, altura do contato.
3. Protótipo de validação (antes de travar): rodar zero-shot em 2–3 Sessões reais do Jogador (30 fps e 240 fps) e 2–3 Clipes de Referência; anotar ~50 quadros e medir PCK. Se PCK nos vídeos de celular < ~80%, fazer fine-tuning.
4. Protocolo de filmagem: recomendar **120–240 fps** pelo menos para saque, boa iluminação (exposição curta reduz borrão) e câmera de lado/atrás com a raquete visível.

## Questões em aberto para o plano

- **Ambiente de execução no Windows**: MMCV/MMPose com CUDA recente é frágil [2]. Decidir entre WSL2/Docker, exportar para ONNX, ou outro runtime — afeta o ticket de stack do servidor.
- **Precisão em vídeo de celular**: nenhuma fonte mede o RacketPose fora de transmissões; é preciso um protótipo com vídeos do Jogador.
- **Quadro de contato**: depende do rastreamento da bola e/ou de áudio (som do impacto) — vale considerar o áudio como sinal barato para o recorte e a Fase de contato.
- **Custo de processamento a 240 fps**: detector + pose de raquete + pose humana por quadro em vídeos de 240 fps pode ser lento no PC; talvez processar a 240 fps só a janela em torno do contato.
- **Peso da raquete na Comparação/nota**: como lidar com quadros sem raquete detectada sem penalizar a nota.

## Fontes

1. Dong et al., *RacketVision: A Multiple Racket Sports Benchmark for Unified Ball and Racket Analysis*, AAAI 2026 — arXiv:2511.17045, https://arxiv.org/abs/2511.17045 (Tabelas 2, 4 e 5; seção "Racket Pose Estimation").
2. Repositório oficial RacketVision (MIT, instalação, checkpoints, aviso sobre MMCV/CUDA ≥ 12.8): https://github.com/OrcustD/RacketVision
3. Módulo RacketPose (RTMDet-M + RTMPose-M, 5 keypoints, configs de treino): https://github.com/OrcustD/RacketVision/tree/main/source/RacketPose
4. Dataset no Hugging Face (licença MIT, anotações COCO de detecção e pose): https://huggingface.co/datasets/linfeng302/RacketVision
5. SAM 2 (Meta) — rastreamento de máscara em vídeo, checkpoints e código Apache 2.0: https://github.com/facebookresearch/sam2
6. Roboflow Universe, dataset de keypoints de raquete (CC BY 4.0): https://universe.roboflow.com/tennis-racket/racket-e0cnb/dataset/4
7. Elliott, Marshall & Noffal, *Contributions of Upper Limb Segment Rotations during the Power Serve in Tennis*, J. Appl. Biomech. 11(4), 1995 — https://doi.org/10.1123/jab.11.4.433 (velocidade da cabeça da raquete no impacto; ordem de grandeza usada nos cálculos de deslocamento por quadro, que são nossos).
8. Exemplos de pose 6DoF de raquete em tênis de mesa: PETTS-55K, arXiv:2612.44575 (https://arxiv.org/abs/2612.44575); TT4D, arXiv:2605.01234 (https://arxiv.org/abs/2605.01234).
