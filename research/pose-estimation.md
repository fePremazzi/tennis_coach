# Pesquisa: qual modelo de pose estimation usar para Golpes de tênis

> Ticket: [#2](https://github.com/fePremazzi/tennis_coach/issues/2) · Mapa: [#1](https://github.com/fePremazzi/tennis_coach/issues/1) · Data: 2026-12-29
> Branch descartável de pesquisa (não é mergeada).

## Pergunta

Qual modelo usar para extrair o **Esqueleto** de **Golpes** em (a) vídeos de celular do Jogador (30–240 fps) e (b) **Clipes de Referência** de transmissões, considerando: precisão em movimento rápido/borrado, 2D vs 3D, velocidade em PC sem GPU dedicada vs com GPU, viabilidade on-device futura (câmera ao vivo) e licença (uso pessoal).

## Resposta curta

- **MVP (servidor Python no PC): RTMPose via [`rtmlib`](https://github.com/Tau-J/rtmlib)** (detector YOLOX/RTMDet + RTMPose top-down, ONNX Runtime, sem PyTorch/MMCV). Começar com **RTMPose-m Body8, Halpe26 (26 pontos, inclui pés)** ou o conjunto 17 pontos COCO; subir para **RTMPose-l / 384×288** quando houver GPU ou quando o Clipe de Referência tiver jogador pequeno (fundo de quadra na transmissão).
- **3D: adiar.** Comparar em **2D normalizado + ângulos articulares**, com o vídeo filmado em ângulos padronizados (protocolo de filmagem). Se 3D for necessário depois, o caminho natural é *lifting* 2D→3D com **MotionBERT** (Apache-2.0) sobre a saída do RTMPose — exatamente o pipeline usado em pesquisa recente com 5.966 saques profissionais de transmissão.
- **Fase 2 (câmera ao vivo on-device): MediaPipe Pose Landmarker** (Apache-2.0, Android/iOS/Web/Flutter, modo live stream) é a opção pronta; **RTMPose-t/s via ncnn/ONNX Runtime Mobile** é a alternativa com melhor precisão, com mais trabalho de integração. Manter o formato do Esqueleto independente do modelo (mapear para um subconjunto comum de articulações) para permitir trocar.
- **Evitar YOLO-pose (Ultralytics)**: precisão menor que RTMPose em top-down e licença **AGPL-3.0** (aceitável para uso pessoal, mas contamina o código se um dia for distribuído).
- **ViTPose** é o mais preciso em COCO, mas pesado demais para CPU; útil só como "modo alta qualidade" offline em GPU (também disponível no `rtmlib`).

## Comparação dos candidatos

### Precisão e velocidade publicadas (COCO val2017, 17 pontos)

| Modelo | AP COCO | CPU | GPU | Mobile | Licença (código) | Fonte |
|---|---|---|---|---|---|---|
| RTMPose-t (256×192) | 68.5 | 3.2 ms (ORT, i7-11700) | 1.06 ms (TRT FP16, GTX 1660 Ti) | 9.0 ms (ncnn, Snapdragon 865) | Apache-2.0 | [MMPose RTMPose](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose) |
| RTMPose-s | 72.2 | 4.5 ms | 1.39 ms | 13.9 ms | Apache-2.0 | idem |
| **RTMPose-m** | **75.8** | **11.1 ms (90+ FPS)** | 2.29 ms (430+ FPS) | 26.4 ms | Apache-2.0 | idem |
| RTMPose-l | 76.5 | 18.9 ms | 3.46 ms | 45.4 ms | Apache-2.0 | idem |
| RTMPose-l 384×288 | 77.3 | – | 6.05 ms | – | Apache-2.0 | idem |
| RTMPose-x 384 (Body8) | 78.8 | – | – | – | Apache-2.0 | idem |
| RTMO-l (one-stage) | 74.8 | – | 141 FPS (V100) | – | Apache-2.0 | [RTMO, CVPR 2024](https://arxiv.org/abs/2312.07526) |
| ViTPose-B / L / H | 75.8 / 78.3 / 79.1 | lento (ViT) | – | – | Apache-2.0 | [ViTPose](https://github.com/ViTAE-Transformer/ViTPose) |
| ViTPose-G (576×432) | 81.0 | inviável | – | – | Apache-2.0 | idem |
| YOLO26n / m / x-pose (640) | 56.9 / 68.8 / 71.7 (mAP50-95) | 7.2 / 48.9 / 129 ms (ONNX, 8 núcleos EPYC) | 0.45 / 0.96 / 1.93 ms (TRT, RTX PRO 6000) | sim | **AGPL-3.0** | [Ultralytics Pose](https://docs.ultralytics.com/tasks/pose/) |

Notas:
- Latências do RTMPose são **só do modelo de pose** sobre o recorte da pessoa; o detector (YOLOX/RTMDet) soma custo, mas o `PoseTracker` do `rtmlib` roda o detector só a cada N quadros (`det_frequency`) ([rtmlib](https://github.com/Tau-J/rtmlib)). Num Golpe há um único jogador relevante, então isso funciona bem.
- O AP do YOLO-pose não é diretamente comparável (multi-pessoa bottom-up na imagem inteira de 640 px), mas mostra o ponto principal: em CPU, para a mesma faixa de precisão, RTMPose-m é bem mais rápido que YOLO26m-pose.
- Estimativa para o MVP (inferência própria, não medida): vídeo de 10 s a 240 fps = 2.400 quadros × ~15 ms (detector amortizado + RTMPose-m em CPU) ≈ **35–60 s por Sessão curta em CPU**; com GPU NVIDIA, poucos segundos. Aceitável para processamento por upload. **Validar no PC do Jogador** (questão aberta).

### MediaPipe Pose Landmarker (BlazePose GHUM)

- 33 pontos com coordenadas de imagem **e "world landmarks" 3D em metros** (origem no quadril); modelos Lite/Full/Heavy; Android, iOS, Web, Python e Flutter; modos image/video/live stream ([guia oficial](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker)).
- Licença Apache-2.0; uso pretendido: fitness single-person; **fora de escopo: pessoa a mais de ~4 m da câmera**, múltiplas pessoas, cabeça fora do quadro; Z relativo e não métrico ([model card Heavy](https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Heavy)).
- Velocidade (Pixel 3): Lite ~44 FPS CPU / ~49 GPU, Full ~18 / ~40, Heavy ~4 / ~19 FPS ([ML Kit pose model card](https://developers.google.cn/static/ml-kit/images/vision/pose-detection/pose_model_card.pdf)). PCK@0.2 em Yoga/Dance/HIIT: Heavy 96.4/97.2/97.5, Full 95.5/96.3/95.7, Lite 90.2/92.5/93.5 (docs MediaPipe Pose legadas) — datasets de fitness, não esporte rápido.
- **Problema para tênis**: o jogador filmado de trás da quadra de corpo inteiro com tripé normalmente está a mais de 4 m, e em transmissões está longe e pequeno. Usa tracking entre quadros (o detector só roda quando perde a pessoa), o que tende a "atrasar" em movimentos explosivos como o braço no saque. Bom para câmera ao vivo on-device; fraco como referência de precisão.

### 3D: lifting vs. métodos de malha

- **MotionBERT** (Apache-2.0): entra com 17 pontos 2D estilo H36M (x, y, confiança), janelas de até 243 quadros; MPJPE 39.2 mm (37.2 mm fine-tuned) no Human3.6M ([repo](https://github.com/Walter0807/MotionBERT)). Encaixa diretamente depois do RTMPose (converter COCO→H36M).
- Pipeline de pesquisa em **saques profissionais de transmissão** (workshop CVsports/CVBW 2026): RTMDet → **RTMPose** (2D) → **MotionBERT** (3D), aplicado a 5.966 saques — dados do resumo indexado; o PDF não foi lido na íntegra ([PDF](https://cvbw2026.github.io/assets/papers/11.pdf)). É a evidência mais próxima do nosso caso de uso de Clipe de Referência.
- **CalTennis** (Caltech, jun/2026): 11 M de quadros multi-view de tênis a 60 Hz; avalia PromptHMR, WHAM, GVHMR, TRAM, GENMO. Conclusões: "recuperação de ângulos articulares 3D já é bastante precisa", mas **todos erram profundidade e contato do pé**, e a maior discordância está em **mãos e pés**, em quadros com movimento/oclusão; nenhum modelo vence em tudo ([arXiv 2606.20542](https://arxiv.org/abs/2606.20542)). Esses modelos de malha (SMPL) são pesados, exigem GPU e várias têm licenças não comerciais/acadêmicas do SMPL — não são para o MVP.
- Também existe **RTMW3D** (133 pontos 3D) dentro do `rtmlib` ([rtmlib](https://github.com/Tau-J/rtmlib)); não encontrei benchmark independente — candidato a experimento.

### Movimento rápido e borrado

- **Não existe benchmark público que compare MediaPipe × RTMPose × ViTPose especificamente em golpes de tênis borrados** (busca feita; só há usos isolados). A comparação mais próxima é um relatório de ensino médio onde YOLOv8 e MediaPipe classificam fases do saque (carregamento/extensão) com acerto quase perfeito em transmissão, mas sem medir erro de articulação e citando borrão, mudança de câmera e baixa resolução como dificuldades ([NHSJS](https://nhsjs.com/wp-content/uploads/2026/09/Using-AI-Pose-Estimation-to-Characterize-Tennis-Serve-Phases-and-Explore-Serve-Speed-Prediction-1.pdf)).
- Consequência prática: o borrão é resolvido mais pela **captura** do que pelo modelo. Filmar em 120/240 fps (obturador curto) reduz muito o borrão do braço/raquete; para transmissões (25–60 fps, borrão inevitável no punho), aplicar **suavização temporal** (ex.: filtro One-Euro/Savitzky-Golay) sobre o Esqueleto e confiar mais em ombros/quadril/cotovelo que no punho no instante de contato.
- Modelos top-down (RTMPose/ViTPose) recortam o jogador e reescalonam — vantagem clara quando o jogador é pequeno no quadro (fundo de quadra), o caso mais comum em transmissão.

### Raquete

Nenhum modelo de corpo humano detecta a raquete. O Glossário prevê "raquete, quando disponível": isso exigirá um modelo separado (ex.: benchmark de keypoints de raquete [RacketVision](https://arxiv.org/abs/2511.17045)) — fora do escopo deste ticket.

## Licenças (uso pessoal)

| Item | Licença | Observação |
|---|---|---|
| MMPose / RTMPose / RTMO / rtmlib | Apache-2.0 | o README do rtmlib alerta que **pesos** treinados em datasets não comerciais (ex.: COCO-WholeBody) exigem revisão própria — irrelevante para uso pessoal |
| ViTPose, MotionBERT | Apache-2.0 | idem quanto a datasets (Human3.6M é só para pesquisa) |
| MediaPipe Pose Landmarker | Apache-2.0 | – |
| Ultralytics YOLO-pose | AGPL-3.0 ou licença Enterprise paga | ok para uso pessoal; evitar para não amarrar o projeto |
| Modelos SMPL (WHAM, GVHMR, PromptHMR...) | variam; SMPL é não comercial | só pesquisa |

Como o app é pessoal e nada é redistribuído, todas as opções são legalmente usáveis; a recomendação prefere Apache-2.0 para manter liberdade futura.

## Recomendação final

1. **Extrator do MVP**: `rtmlib` + `PoseTracker(Body/BodyWithFeet, mode="balanced")` com ONNX Runtime (CPU) ou `onnxruntime-gpu`/CUDA quando houver GPU. Mesmo extrator para Sessões do Jogador e Clipes de Referência (consistência é mais importante que precisão absoluta para a Comparação).
2. **Formato do Esqueleto**: guardar pontos 2D + confiança por quadro, com o fps original, em um esquema de articulações próprio (subconjunto COCO-17 + pés do Halpe26), independente do modelo.
3. **3D**: não no MVP; reavaliar MotionBERT (ou RTMW3D) se a Comparação 2D se mostrar sensível demais ao ângulo da câmera.
4. **Fase 2 on-device**: prototipar MediaPipe Pose Landmarker (rápido de integrar) e RTMPose-s via ncnn/ORT Mobile; comparar com o Esqueleto do servidor no mesmo vídeo.

## Questões abertas para o plano

- **Benchmark local**: medir RTMPose-m/l (e ViTPose-B) no PC real do Jogador, em CPU e GPU, com um vídeo de 240 fps — define se é preciso subamostrar quadros.
- **Protocolo de filmagem** depende disto: distância/ângulo da câmera e fps mínimo; e se Clipes de Referência de transmissão (câmera alta, atrás da quadra) são comparáveis com o vídeo do celular (ângulo diferente) sem 3D.
- **Raquete**: decidir se o Esqueleto inclui a raquete no MVP (exige outro modelo/dataset).
- **Integração on-device** com o stack escolhido (React Native/Expo): existe binding mantido para MediaPipe Tasks ou ncnn/ORT? Afeta o ticket de stack.
- **Suavização temporal e preenchimento** de quadros com baixa confiança (punho borrado no contato).

## Fontes

- MMPose RTMPose (tabelas oficiais): https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose
- rtmlib: https://github.com/Tau-J/rtmlib
- RTMO (CVPR 2024): https://arxiv.org/abs/2312.07526
- ViTPose: https://github.com/ViTAE-Transformer/ViTPose
- Ultralytics Pose (YOLO26): https://docs.ultralytics.com/tasks/pose/
- MediaPipe Pose Landmarker: https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker
- Model card MediaPipe Pose Heavy: https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Heavy
- ML Kit pose model card: https://developers.google.cn/static/ml-kit/images/vision/pose-detection/pose_model_card.pdf
- MotionBERT: https://github.com/Walter0807/MotionBERT
- CalTennis (arXiv 2606.20542): https://arxiv.org/abs/2606.20542
- Pipeline de saques em transmissão (CVBW 2026): https://cvbw2026.github.io/assets/papers/11.pdf
- NHSJS, fases do saque com MediaPipe/YOLOv8: https://nhsjs.com/wp-content/uploads/2026/09/Using-AI-Pose-Estimation-to-Characterize-Tennis-Serve-Phases-and-Explore-Serve-Speed-Prediction-1.pdf
- RacketVision: https://arxiv.org/abs/2511.17045
