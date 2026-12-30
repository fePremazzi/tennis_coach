# Pesquisa: medir velocidade, efeito e quique da bola com uma câmera de celular

Ticket: [#6](https://github.com/fePremazzi/tennis_coach/issues/6) · Mapa: [#1](https://github.com/fePremazzi/tennis_coach/issues/1) · Data: 2026-12-29

**Pergunta.** Com uma única câmera de celular num tripé (30/60/120/240 fps), é viável: (1) rastrear a bola, (2) estimar a velocidade com erro aceitável, (3) distinguir flat de topspin, (4) localizar o quique na quadra com calibração pelas linhas? E rodar isso ao vivo no celular?

## Resumo (veredito)

| Capacidade | Veredito | Observação principal |
|---|---|---|
| 1. Rastrear a bola | **Viável** (estado da arte maduro, open-source) | Família TrackNet / WASB: F1 ≈ 94–98% em vídeo de transmissão; cai muito na metade distante da quadra se a resolução de entrada for baixa. |
| 2. Velocidade | **Viável como velocidade média** (erro ~10%); **não** como velocidade de pico tipo radar | Média golpe→quique pela homografia. SwingVision declara "±10%" e avisa que lê ~20% abaixo do radar da TV. |
| 3. Flat × topspin | **Parcialmente viável / incerto** | Ver a rotação da bola é inviável (bola com ~5 px). Inferir pelo formato da trajetória é possível em princípio (SwingVision classifica só *topspin/slice*), mas exige reconstrução 3D; nenhum projeto aberto de tênis faz isso bem. |
| 4. Quique na quadra | **Viável na metade próxima; fraco na metade distante** | Homografia pelas 14 linhas da quadra é robusta (≈96–99% dos pontos-chave dentro de 7 px). Detecção do quique F1 ≈ 0,7–0,9. Fundo da quadra adversária perde precisão. |
| 5. Ao vivo no celular | **Viável no iPhone recente; incerto no Android; inviável no webapp** | Rastreador WASB em CoreML roda em ~3–5 ms/quadro num A17 Pro. Mas o stack React Native/Expo complica muito o processamento por quadro. |

**Recomendação.** Fazer a fase 2 de Estatísticas **por upload, no servidor Python local** (mesma arquitetura do MVP de Coaching), com gravação a **1080p 60 fps**, celular **atrás da linha de base, elevado (cerca/tripé alto), quadra inteira no quadro**. Entregar primeiro: rastreamento + quiques (mapa de quiques) + velocidade média, com o rótulo honesto "velocidade média" e abstendo quando a qualidade for baixa. Tratar **efeito** como experimento posterior (classificador de trajetória topspin/slice/flat treinado com rótulos do próprio Jogador), não como requisito. **Câmera ao vivo** fica como fase 3 / spike nativo iOS separado; ao vivo, mostrar só o essencial (ex.: quique dentro/fora, contagem), deixando estatísticas completas para pós-processamento.

## 1. Rastreamento da bola

**Abordagem dominante: heatmap sobre quadros consecutivos.** O TrackNet (Huang et al., 2019) recebe 3 quadros consecutivos redimensionados para 640×360 e produz um mapa de calor da posição da bola; aprende não só a aparência mas o "padrão de voo" entre quadros. Em vídeo de transmissão de tênis atingiu precisão 99,7%, recall 97,3%, F1 98,5%; com validação cruzada em 10 vídeos (mais variados), precisão 95,3%, recall 75,7%, F1 84,3%. O diâmetro da bola nesses vídeos ia de 2 a 12 px (média ≈5 px), e o critério de acerto é erro < 5 px. Usar 3 quadros em vez de 1 subiu o F1 de 92,5% para 98,2%. — [TrackNet, arXiv 1907.03698](https://arxiv.org/abs/1907.03698)

**Sucessores.**
- TrackNetV2 (2020): entrada menor (512×288), arquitetura "3 entram, 3 saem", mais rápido. TrackNetV3 (2023): usa fundo estimado como entrada auxiliar e um módulo de retificação de trajetória que interpola posições ausentes. TrackNetV4 (2024): adiciona mapas de atenção de movimento (diferença entre quadros). Na base de tênis, V2 → F1 97,1%, V2+movimento → 97,5%; em peteca V3 → 97,5%, V3+movimento → 97,9%. — [TrackNetV4, arXiv 2409.14543](https://arxiv.org/abs/2409.14543)
- WASB (HRNet): 1,48 M parâmetros (vs 10,7 M do TrackNet), F1 94,0% em tênis segundo o repositório que o portou para iOS; 2,6 MB em CoreML. — [AtomGradient/Swing](https://github.com/AtomGradient/Swing) (cita [nttcom/WASB-SBDT](https://github.com/nttcom/WASB-SBDT))

**Câmera amadora atrás da linha de base é mais difícil que transmissão.** O projeto [kzheng18/court-vision](https://github.com/kzheng18/court-vision) (câmera única atrás da linha de base) mede só **~52% de detecção bruta**, porque com entrada 360×640 a bola na quadra distante tem 1–2 px. Ele sobe a cobertura exibida para ~99% com uma pilha: TrackNet → zoom em ROI na quadra distante → pista de movimento → fluxo óptico → suavizador RTS (forward-backward, possível porque o vídeo é gravado) → preenchimento balístico; e marca cada quadro como *medido / interpolado / previsto*, usando só os medidos nas métricas. O próprio autor aponta como alavanca principal re-treinar o TrackNet em 720×1280.

Um outro projeto, avaliado com rigor sobre a base do TrackNet (separação por partida, sem vazamento), obteve com o rastreador de 3 quadros precisão 0,853, recall 0,985, F1 0,914, erro mediano 2,05 px — contra F1 0,45 de um detector YOLO de quadro único. — [samitmohan/tennis-analysis](https://github.com/samitmohan/tennis-analysis)

**Conclusão.** Usar um modelo multi-quadro (TrackNetV2/V3 ou WASB) com pesos públicos, **fine-tune com alguns milhares de quadros rotulados das próprias Sessões do Jogador** (mesma quadra/ângulo), entrada em resolução maior que 640×360 ou recorte da quadra distante, e suavização offline. YOLO de quadro único não serve.

## 2. Velocidade

**Método prático (sem 3D):** distância no plano da quadra entre o ponto do golpe (pés do jogador projetados pela homografia) e o ponto do quique, dividida pelo tempo entre os dois eventos. Isso dá a **velocidade média** do trecho, não a de saída da raquete. O samitmohan/tennis-analysis faz exatamente isso e documenta que "lê abaixo do pico de um radar". A homografia só é válida para pontos *no chão*; projetar a bola no ar no plano da quadra dá posições erradas — por isso só pés e quiques são projetados.

**Números de referência:**
- SwingVision declara: "Shot speed is accurate within 10%" e "medimos a velocidade média da bola ao longo da trajetória, cerca de 20% mais lenta que o radar da TV". — [swing.vision (FAQ)](https://swing.vision/)
- Teste independente informal (YouTube, 50 saques, Pocket Radar): erro ~22–24% no geral, ~6% nos saques que entraram, até 42% quando a bola bate na rede (evidência fraca, só ilustrativa). — [vídeo](https://youtube.com/watch?v=fJdvIPkvd50)

**Fontes de erro e implicações de fps:**
- A 60 fps, uma bola a 150 km/h (≈42 m/s) anda ≈0,7 m entre quadros; a 30 fps, ≈1,4 m. O instante do golpe e do quique fica quantizado em ±½ quadro (±8 ms a 60 fps); num trecho de ~0,6 s isso é ~1–3% de erro de tempo. Ajustar uma curva à trajetória (sub-quadro) reduz isso.
- Erro de posição do quique na quadra distante (ver §4) entra direto na distância.
- **Velocidade de pico (estilo radar)** exige reconstruir a trajetória 3D (altura da bola) e modelar arrasto — não é obtível de forma confiável com a abordagem 2D. Se quiser número "comparável ao radar", aplicar um fator de correção empírico, calibrado pelo próprio Jogador com um radar barato (ex.: Pocket Radar), é mais realista.

**Conclusão.** Viável com erro ~10% para velocidade média; deixar claro na UI que é média.

## 3. Efeito: flat × topspin (× slice)

**Ver a rotação diretamente: inviável.** A bola ocupa ~2–12 px a essa distância (TrackNet, acima); não há textura visível para medir rotação. Medição direta de spin na literatura usa hardware especial (câmeras de alta velocidade, câmeras de evento) — citado no estado da arte de Kienzle et al. (WACV 2026).

**Inferir pela trajetória: possível em princípio, difícil na prática.** O efeito Magnus curva a trajetória (topspin mergulha mais, slice flutua e quica baixo). Em **tênis de mesa** já há pipeline monocular que faz "uplifting" 2D→3D e estima trajetória 3D e spin inicial a partir da trajetória 2D da bola + pontos-chave da mesa, treinado em dados sintéticos com generalização zero-shot para vídeo real e robusto a detecções ausentes e fps variados. — [Kienzle et al., "Uplifting Table Tennis", WACV 2026](https://openaccess.thecvf.com/content/WACV2026/papers/Kienzle_Uplifting_Table_Tennis_A_Robust_Real-World_Application_for_3D_Trajectory_WACV_2026_paper.pdf); também [TT4D, arXiv 2605.01234](https://arxiv.org/pdf/2605.01234). Não encontrei equivalente aberto e validado para tênis de quadra.

**Produtos e projetos de tênis:**
- SwingVision classifica efeito em **topspin / slice** (não "flat") — segundo o relatório de aprovação da ITF, que também registra que o app mede a posição 3D da bola no golpe, na rede e no quique. — [ITF PAT-25-037](https://itftennis.com/media/15294/pat-25-037-approval-report-swingvision.pdf). O método não é público.
- O court-vision declara que o efeito "não é determinável só pela trajetória" com câmera única atrás da linha de base e se abstém de rotular. — [kzheng18/court-vision](https://github.com/kzheng18/court-vision)

**Implicações.** Topspin × slice tende a ser separável (sinais grosseiros: arco sobre a rede, altura/ângulo do quique, e o próprio Golpe — o Coaching já sabe o Tipo de Golpe; slice é um Tipo de Golpe do MVP). **Flat × topspin é um contínuo** e é a distinção mais difícil: exige altura da bola (3D) com precisão. Caminho plausível: (a) começar com heurística/classificador sobre features da trajetória 2D + Tipo de Golpe + Esqueleto (ângulo da raquete na finalização), rotulado pelo próprio Jogador; (b) só investir em reconstrução 3D física (ajuste de modelo com arrasto + Magnus) se (a) for insuficiente.

**Conclusão.** Incerto. Não prometer flat × topspin no escopo da fase 2; tratar como experimento com critério de aceite medido.

## 4. Localização do quique

**Calibração da quadra.** Detectar os 14 pontos-chave da quadra e calcular a homografia imagem→quadra (em metros) por RANSAC é padrão e robusto:
- TennisCourtDetector (rede tipo TrackNet, 14 pontos + centro, 8.841 imagens de transmissão em quadras dura/saibro/grama): precisão 0,963 com refinamento + homografia, erro mediano 1,83 px (critério < 7 px). — [yastrebksv/TennisCourtDetector](https://github.com/yastrebksv/TennisCourtDetector)
- U-Net de heatmap + RANSAC: 0,993, erro mediano 1,37 px na mesma validação. — [samitmohan/tennis-analysis](https://github.com/samitmohan/tennis-analysis)
- Com câmera fixa (tripé), a calibração pode ser feita **uma vez por Sessão** (ou até manualmente, clicando 4+ cantos), o que elimina a maior parte do risco. Uma alteração de zoom/posição invalida a homografia.

**Detecção do quique.** É um evento na trajetória (mudança brusca de direção vertical na imagem). Um classificador MLP sobre janelas da trajetória obteve F1 de quiques 0,69 em partidas não vistas e 0,91 em validação cruzada por partida; com trajetórias perfeitas (limite superior) 0,93. — [samitmohan/tennis-analysis](https://github.com/samitmohan/tennis-analysis). Ou seja, o gargalo é a qualidade do rastreamento.

**Metade distante da quadra.** Com câmera atrás de uma linha de base, os quiques na quadra oposta ficam com poucos pixels e pior resolução de profundidade; o court-vision só considera "limpamente resolvíveis" ~20% dos quiques e se abstém do resto. — [kzheng18/court-vision](https://github.com/kzheng18/court-vision). O SwingVision mitiga com câmera **elevada** (Swing Stick acima da cerca) e opcionalmente um segundo aparelho na outra ponta. — [ITF PAT-25-037](https://itftennis.com/media/15294/pat-25-037-approval-report-swingvision.pdf)

**Referência de precisão de produto:** SwingVision declara 97% de acerto em linha para bolas que caem a até 10 cm da linha, na configuração recomendada. — [swing.vision (FAQ)](https://swing.vision/). (Afirmação do fabricante; a aprovação da ITF explicitamente **não** atesta a precisão.)

**Conclusão.** Viável para mapa de quiques (precisão de ~decímetros na metade próxima basta para um mapa de calor). Line calling preciso na metade distante não deve ser objetivo.

## 5. Requisitos de captura

- **fps: 60 é o mínimo útil.** Fundador do SwingVision: "se você não gravar a 60 fps, nem vê o quique da bola — ela é rápida demais". — [Apple Developer, Behind the Design: SwingVision](https://developer.apple.com/news?id=0pg4dthn). O SwingVision grava a 60 fps (ITF) e manda o usuário Android gravar 1080p 60 fps. — [guia Android](https://swing.vision/guides/analyze-your-session-on-android)
- **120/240 fps:** reduzem o deslocamento por quadro (e o borrão), mas no celular costumam vir com resolução menor/campo cortado e mais ruído em pouca luz, e multiplicam o custo de processamento. Não há evidência de que sejam necessários; podem ajudar para saque. Testar empiricamente antes de exigir.
- **Resolução:** 1080p. O fator limitante é pixels por bola na quadra distante; processar em resolução maior que 640×360 (ou recortar) é a principal alavanca (court-vision).
- **Posição:** atrás da linha de base, centralizado, paisagem, **o mais alto possível** (cerca/tripé alto), quadra inteira no quadro (usar ultra-wide 0,5× se preciso). — [guia SwingVision](https://swing.vision/guides/analyze-your-session-on-android). Câmera totalmente fixa durante a Sessão.
- **Compatibilidade com o Coaching:** o ângulo ideal para Estatísticas (alto, atrás da linha de base, quadra inteira) tende a deixar o Jogador distante e pequeno — pode conflitar com o ângulo ideal para Esqueleto. Ver perguntas abertas.

## 6. Ao vivo no celular

- **iOS nativo é viável.** O app open-source [AtomGradient/Swing](https://github.com/AtomGradient/Swing) roda tudo on-device em CoreML + Apple Vision: rastreador WASB ~3–5 ms/quadro, pose ~2–3 ms, detecção de quadra ~5–8 ms, medidos num iPhone 15 Pro Max (A17 Pro) — mas captura a 1280×720 **30 fps**. O SwingVision também processa ao vivo no iPhone ("em tempo real no iPhone ou de vídeo importado no Android") — [swing.vision](https://swing.vision/).
- **Android:** o próprio SwingVision **não grava nem processa ao vivo no Android** — só importa vídeo gravado. — [guia Android](https://swing.vision/guides/analyze-your-session-on-android). Sinal forte de que ao vivo no Android é bem mais difícil (fragmentação de NPU/GPU, TFLite/NNAPI).
- **Webapp:** sem acesso prático a câmera de alto fps + inferência por quadro com a latência necessária; descartar ao vivo no web.
- **React Native + Expo:** processamento por quadro exigiria plugins nativos (ex.: frame processors) e modelos em CoreML/TFLite, fora do "um único código". O MVP já processa no servidor Python local; manter isso.
- **Alternativa híbrida:** celular grava e envia trechos ao servidor local pela rede; "quase ao vivo" (segundos de atraso) sem ML no celular. Avaliar no ticket de câmera ao vivo.

## Fontes

- Huang et al., *TrackNet* (2019) — https://arxiv.org/abs/1907.03698
- Raj, Wang, Gedeon, *TrackNetV4* (2024) — https://arxiv.org/abs/2409.14543 (resume V2 e V3)
- ITF, *Player Analysis Technology Approval report — SwingVision*, PAT-25-037 (31/10/2025) — https://itftennis.com/media/15294/pat-25-037-approval-report-swingvision.pdf
- SwingVision, site/FAQ — https://swing.vision/ ; guia Android — https://swing.vision/guides/analyze-your-session-on-android
- Apple Developer, *Behind the Design: SwingVision* (2023) — https://developer.apple.com/news?id=0pg4dthn
- yastrebksv/TennisCourtDetector — https://github.com/yastrebksv/TennisCourtDetector
- kzheng18/court-vision — https://github.com/kzheng18/court-vision
- samitmohan/tennis-analysis — https://github.com/samitmohan/tennis-analysis
- AtomGradient/Swing (iOS on-device) — https://github.com/AtomGradient/Swing ; nttcom/WASB-SBDT — https://github.com/nttcom/WASB-SBDT
- Kienzle et al., *Uplifting Table Tennis* (WACV 2026) — https://openaccess.thecvf.com/content/WACV2026/papers/Kienzle_Uplifting_Table_Tennis_A_Robust_Real-World_Application_for_3D_Trajectory_WACV_2026_paper.pdf
- *TT4D* (2026) — https://arxiv.org/pdf/2605.01234
- Teste informal SwingVision × Pocket Radar (YouTube, baixa confiança) — https://youtube.com/watch?v=fJdvIPkvd50

## Perguntas abertas que surgiram

1. **Um ângulo serve para Coaching e Estatísticas?** Estatísticas pede câmera alta atrás da linha de base com a quadra inteira; Coaching pede o Jogador grande e nítido para o Esqueleto. Talvez seja preciso escolher por Sessão ou usar duas câmeras.
2. **Dataset próprio:** quantos quadros rotulados das Sessões do Jogador são necessários para o fine-tune do rastreador, e qual ferramenta de rotulagem usar.
3. **Velocidade "média" basta?** Ou o Jogador quer um número comparável ao radar (exigiria fator de calibração com radar ou reconstrução 3D)?
4. **Efeito:** aceitar topspin/slice (como o SwingVision) em vez de flat/topspin? Usar Tipo de Golpe + Esqueleto como sinal?
5. **Ao vivo:** limitar a iOS nativo, ou adotar o modelo híbrido (celular grava, servidor local processa com poucos segundos de atraso)?
6. **Licenças dos pesos/datasets** (TrackNet, TennisCourtDetector, WASB) para uso pessoal — verificar antes de adotar.
