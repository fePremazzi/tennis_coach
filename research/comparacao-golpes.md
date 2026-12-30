# Pesquisa: como comparar o Golpe do Jogador com o de um Pro de Referência

Ticket: [#5](https://github.com/fePremazzi/tennis_coach/issues/5) · Mapa: [#1](https://github.com/fePremazzi/tennis_coach/issues/1) · Vocabulário: [GLOSSARY.md](../GLOSSARY.md)

> Pergunta: qual método usar para a Comparação de dois Esqueletos do mesmo Tipo de Golpe (alinhamento temporal, normalização por tamanho do corpo e ângulo de câmera, detecção automática das Fases, métricas biomecânicas por Fase e por Tipo de Golpe) e como derivar uma nota de similaridade de 0 a 100?

## Resumo e recomendação

1. **Comparar ângulos e posições-chave, não coordenadas de pixel.** Converter os dois Esqueletos para um **referencial do corpo** (origem no centro do quadril, escala pelo comprimento do tronco, orientação alinhada por rotação rígida em torno do eixo vertical) e trabalhar com **ângulos articulares e de segmentos** (joelho, cotovelo, inclinação do tronco, rotação de quadril e de ombros, separação ombro-quadril). Ângulos não dependem do tamanho do corpo nem da posição na imagem.
2. **Usar 3D "levantado" a partir do 2D** (2D → 3D por modelo de *lifting*, ex.: MotionBERT, ou os `worldLandmarks` do MediaPipe) para tirar a dependência do ângulo de câmera, **e ainda assim** pedir no protocolo de filmagem uma vista parecida com a dos Clipes de Referência (por trás da linha de base). Métricas no plano transversal (rotação de quadril/ombros) são as menos confiáveis em câmera única e recebem peso menor.
3. **Fases por eventos cinemáticos, não por aprendizado.** Detectar eventos-chave por regras sobre a trajetória do punho dominante, joelhos e mão do lançamento (ex.: fim do *backswing* = inversão da velocidade horizontal do punho; contato = pico da velocidade do punho, refinado pelo **som do impacto** no áudio). Os eventos delimitam as Fases do app (preparação, carregamento, aceleração/contato, terminação), mapeadas para modelos da literatura (8 estágios do saque de Kovacs & Ellenbecker; 3 fases dos golpes de fundo de Ryu, via Genevois et al.).
4. **Alinhamento temporal em dois níveis:** (a) os eventos viram âncoras rígidas e cada Fase é normalizada para 0–100 % (prática padrão em biomecânica); (b) **dentro** de cada Fase, DTW com banda de Sakoe-Chiba sobre o vetor de ângulos, para o vídeo lado a lado sincronizado. O *timing* (durações das Fases, ordem e atraso dos picos de velocidade angular) é medido **à parte**, porque o DTW apaga justamente a diferença de ritmo que separa jogadores de níveis diferentes (Landlinger et al.).
5. **Nota 0–100 explicável e hierárquica:** nota de cada métrica = função de tolerância sobre o desvio em relação ao Pro; nota da Fase = média ponderada das métricas-chave da Fase + termo de forma da trajetória (DTW); nota do Golpe = média ponderada das Fases (pesos por Tipo de Golpe, mais peso em carregamento e contato). A tolerância de cada métrica vem da **variabilidade do próprio Pro entre vários clipes** (≥ 3 por Tipo de Golpe) com piso tirado dos desvios-padrão publicados. Métricas com baixa visibilidade das articulações são descartadas e a nota mostra um indicador de confiança.

## 1. Entrada: o que o Esqueleto traz e o que falta

- Modelos de pose dão as articulações principais (ombros, cotovelos, punhos, quadris, joelhos, tornozelos). O MediaPipe Pose Landmarker devolve 33 pontos em coordenadas de imagem normalizadas **e** 33 pontos em "coordenadas de mundo" em **metros**, com origem no **ponto médio dos quadris**, cada um com `visibility` e `presence` ([Google, Pose Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker)). Isso já resolve translação e dá uma estimativa 3D.
- **O que o Esqueleto de corpo não mede bem:** rotação externa/interna do ombro, pronação do antebraço, flexão do punho e ângulo da face da raquete. A literatura mostra que são justamente esses movimentos que geram a velocidade da bola no saque ("ball velocity is determined by shoulder internal rotation and wrist flexion", [Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)). Sem a raquete detectada, eles ficam fora da Comparação ou entram só como aproximação. Isso reforça o ticket de raquete do mapa.
- **Taxa de quadros:** no saque, jogadores avançados vão da rotação externa máxima do ombro ao contato em menos de 1/100 s ([Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)); os estudos de referência usam 200–400 Hz ([Fleisig et al. 2003](https://pubmed.ncbi.nlm.nih.gov/14658245/); [Landlinger et al. 2010](https://pubmed.ncbi.nlm.nih.gov/24149792/)). A 30 fps a aceleração do saque cabe em 1–2 quadros. **Recomendação:** filmar a 60 fps no mínimo (ideal 120/240 fps em câmera lenta do celular) e não pontuar métricas de velocidade angular de pico quando o vídeo for de 30 fps.

## 2. Normalização: tamanho do corpo e ângulo de câmera

### Tamanho do corpo
- Ângulos articulares são invariantes a escala; são a base da Comparação.
- Para posições (altura do contato, distância do contato à frente do pé, profundidade do *racket drop*), dividir por uma medida do próprio corpo: comprimento do tronco (meio dos ombros ao meio dos quadris) ou altura em pé estimada. A largura dos ombros também é usada para escala em comparação de trajetória de punho jogador × pro ([Liu, Stanford EE367 2025](https://web.stanford.edu/class/ee367/Winter2025/report/report_Jeffrey_Liu.pdf)), mas varia com a rotação do tronco em 2D, então o tronco é preferível.
- Opcional: "retargeting" — reescalar os ossos do Pro para os comprimentos do Jogador antes de desenhar o Esqueleto sobreposto.

### Ângulo de câmera (2D × 3D)
- Em 2D, um ângulo medido fora do plano perpendicular à câmera sai distorcido pela projeção. Estudos de validação de sistemas sem marcadores relatam erro maior fora do plano sagital ([ex.: validação multi-câmera vs. sensores inerciais](https://pmc.ncbi.nlm.nih.gov/articles/PMC13568409/)). O tênis é cheio de rotação no plano transversal (quadril, ombros), justamente o pior caso.
- Clipes de Referência vêm em geral de transmissão de TV (atrás da linha de base, câmera elevada); o Jogador filma de tripé. As vistas vão diferir.
- **Recomendação:**
  1. Levantar o Esqueleto para 3D (MotionBERT sobre 17 pontos COCO, ou MediaPipe `worldLandmarks`). Há precedente direto: um dataset de 5.966 saques do US Open 2024 foi construído com RTMDet → RTMPose (2D) → **MotionBERT (3D)** → **DTW contra um saque-modelo** ([jasnwag/tennis_serve_dataset](https://github.com/jasnwag/tennis_serve_dataset)); MotionBERT: [Zhu et al., ICCV 2023](https://github.com/walter0807/motionbert); lifting temporal: [Pavllo et al., VideoPose3D, CVPR 2019](https://github.com/facebookresearch/VideoPose3D).
  2. Canonizar a orientação: estimar **uma única** rotação rígida (em torno do eixo vertical) + escala por Golpe que melhor sobrepõe o Esqueleto do Jogador ao do Pro, pelo método de Umeyama/Kabsch (rotação, translação e escala de mínimos quadrados entre dois conjuntos de pontos, [Umeyama 1991](https://ieeexplore.ieee.org/document/88573)). Uma rotação por Golpe (e não por quadro) preserva as rotações do corpo dentro do golpe, que são o que queremos medir. Alternativa mais simples: orientar pelo eixo dos quadris na posição inicial.
  3. Não espelhar: o Perfil de Jogador já garante mesma mão dominante e mesmo tipo de backhand.
  4. Modelos de *lifting* são treinados majoritariamente em movimentos de laboratório; a profundidade do braço em posições extremas de tênis é a parte mais incerta. Por isso: peso menor para métricas no plano transversal e protocolo de filmagem pedindo vista semelhante à do Pro (por trás, centralizado), de modo que até o 2D seja comparável.
- Suavizar as séries de pontos (filtro passa-baixa ou Savitzky-Golay) antes de derivar velocidades; usar `visibility` para mascarar articulações ocultas.

## 3. Detecção automática das Fases

Princípio: Fases = intervalos entre **eventos-chave** detectáveis por regras simples na cinemática. É o que a própria literatura usa para definir as fases, é explicável e não exige dados rotulados. O Tipo de Golpe já é conhecido (vem da segmentação/classificação).

Fases usadas na literatura:
- **Saque:** 3 fases e 8 estágios — preparação (1 início, 2 soltura da bola, 3 carregamento, 4 armação/*cocking*), aceleração (5 aceleração, 6 contato), terminação (7 desaceleração, 8 finalização/aterrissagem) ([Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)).
- **Golpes de fundo (backhand, e por extensão forehand):** preparação = do início do recuo da raquete até a inversão de sentido; aceleração = do início do movimento para a frente até o contato; terminação = do contato ao fim do movimento para a frente (Ryu et al. 1988, apud [Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)).

Mapeamento para as Fases do app e eventos detectáveis (punho dominante como substituto da raquete quando ela não for detectada):

| Tipo de Golpe | Preparação | Carregamento | Aceleração → Contato | Terminação |
|---|---|---|---|---|
| Saque | início → soltura da bola (pico de altura do punho não dominante) | soltura → posição de troféu (flexão máxima do joelho da frente) → *racket drop* (punho dominante no ponto mais baixo atrás das costas) | *racket drop* → contato (punho dominante na altura máxima + pico de velocidade + som) | contato → aterrissagem (pé da frente toca o chão: tornozelo para de descer) |
| Forehand, backhand 1 mão, backhand 2 mãos | início do giro dos ombros / recuo do punho | fim do *backswing* (inversão da velocidade horizontal do punho; separação ombro-quadril máxima) | início do movimento à frente → contato (pico da velocidade do punho + som) | contato → fim do avanço do punho / punho cruzando o ombro oposto |
| Slice | igual aos de fundo, mas com *backswing* mais alto | fim do *backswing* | trajetória descendente até o contato | terminação curta e à frente |
| Dropshot | igual ao slice (o disfarce exige preparação parecida) | fim do *backswing* | desaceleração do punho antes do contato | terminação muito curta |
| Voleio | *split step* (aterrissagem dos dois pés) → giro de unidade | curto (a raquete quase não recua) | passo à frente + "punch" até o contato | curta |
| Smash | giro lateral + braço não dominante apontando para cima | posição de troféu / *racket drop* | até o contato (altura máxima do punho) | contato → aterrissagem |

Detalhes práticos:
- **Contato é o evento mais importante** e o mais difícil: o pico de velocidade da raquete/punho ocorre um pouco **antes** do impacto ([Elliott & Marsh 1989](https://pubmed.ncbi.nlm.nih.gov/2621759/)). Recomendação: combinar o pico de velocidade do punho com o **pico de energia no áudio** (o "toc" da bola), que é muito mais preciso em tempo; quando houver bola detectada, usar a mudança de direção da bola.
- Eventos devem ser corrigíveis à mão na UI (mesma filosofia da correção manual de Golpes).

## 4. Alinhamento temporal

- **Âncoras + normalização por Fase.** Os eventos dos dois Golpes são casados entre si (contato com contato etc.). Cada Fase é reamostrada para 0–100 %. Assim um erro de alinhamento não "vaza" de uma Fase para outra.
- **DTW dentro de cada Fase** sobre o vetor de ângulos (e não sobre pixels), com banda de Sakoe-Chiba (ex.: 10–20 % do comprimento) para impedir deformações absurdas ([Sakoe & Chiba 1978](https://ieeexplore.ieee.org/document/1163055)). O caminho de DTW alimenta a reprodução sincronizada lado a lado; a distância de DTW alimenta o termo de "forma" da nota. Soft-DTW ([Cuturi & Blondel 2017](https://proceedings.mlr.press/v70/cuturi17a)) só é útil se um dia for preciso treinar modelos com perda diferenciável; não é necessário no MVP.
- **Timing medido à parte.** O que mais separou profissionais ATP de jogadores de alto rendimento no forehand foi o **momento** dos picos de velocidade angular de pelve e tronco antes do impacto (pelve −0,075 s vs −0,093 s; tronco −0,057 s vs −0,075 s), e não os valores de pico ([Landlinger et al. 2010](https://pubmed.ncbi.nlm.nih.gov/24149792/)). No saque, a ordem dos picos foi: inclinação do tronco, rotação do tronco superior, rotação da pelve, extensão do cotovelo, flexão do punho, rotação interna do ombro ([Fleisig et al. 2003](https://pubmed.ncbi.nlm.nih.gov/14658245/)). Por isso as métricas de timing (duração relativa das Fases, ordem e atraso dos picos em relação ao contato) entram como métricas próprias.

## 5. Métricas biomecânicas por Fase e por Tipo de Golpe

Legenda de viabilidade com Esqueleto de corpo: **A** = robusta (ângulo no plano da imagem ou posição); **B** = precisa de 3D, ruidosa; **C** = precisa da raquete/mão (fora do MVP ou aproximada).

Princípio geral: profissionais têm **posições-chave repetíveis** (ex.: ângulos de punho e cotovelo no impacto do forehand), mas chegam a elas por padrões de velocidade variáveis ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/)). Logo, pesar mais as posições nos eventos-chave do que a forma exata da trajetória inteira.

### Saque (prioridade)
| Fase | Métrica | Referência na literatura | Viab. |
|---|---|---|---|
| Carregamento | Flexão máxima do joelho da frente | > 15° recomendado para "leg drive" eficaz ([Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)) | A |
| Carregamento | Amplitude de extensão dos joelhos da frente e de trás; velocidade de pico de extensão do joelho de trás | melhores discriminadores do *leg drive* e da base (pé-junto vs pé-atrás); sem *leg drive* a raquete é mais lenta (39,4 vs ~43 m/s) ([Reid, Elliott & Alderson 2008](https://pubmed.ncbi.nlm.nih.gov/18202570/)) | A |
| Carregamento | Inclinação lateral para trás da linha dos ombros e da pelve ("ombro sobre ombro") | característica de sacadores potentes ([Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)) | A/B |
| Carregamento | Posição do lançamento (punho não dominante na soltura, relativa ao corpo) | local do lançamento afeta abdução do braço ([Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)) | A |
| Carregamento (*cocking*) | Flexão do cotovelo na armação | ~104° ([Fleisig et al. 2003](https://pubmed.ncbi.nlm.nih.gov/14658245/)) | A |
| Carregamento (*cocking*) | Rotação externa máxima do ombro | ~172° ([Fleisig et al. 2003](https://pubmed.ncbi.nlm.nih.gov/14658245/)) | C (aprox. pela profundidade do *racket drop*) |
| Contato | Inclinação do tronco acima da horizontal | 48° ± 7° | B |
| Contato | Abdução do braço | ~101° (faixa sugerida 110° ± 15°) | A/B |
| Contato | Flexão do cotovelo / joelho da frente | 20° ± 4° / 24° ± 14° | A |
| Contato | Altura do contato ÷ altura do corpo | derivada (sem valor normativo aqui) | A |
| Aceleração | Ordem e atraso dos picos de velocidade angular (tronco → pelve/ombros → cotovelo) | sequência de Fleisig et al. 2003 | B |
| Terminação | Aterrissagem (pé, equilíbrio), braço cruzando o corpo | estágios 7–8 de Kovacs & Ellenbecker | A |

(Valores de contato: [Fleisig et al. 2003](https://pubmed.ncbi.nlm.nih.gov/14658245/) via [Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/).)

### Forehand
| Fase | Métrica | Referência | Viab. |
|---|---|---|---|
| Preparação | Base (aberta/semiaberta/fechada): ângulo da linha dos pés | variação de base e direção altera ângulos de quadril e separação ([Landlinger et al. 2010](https://pubmed.ncbi.nlm.nih.gov/24149792/)) | A/B |
| Carregamento | Rotação dos ombros e do quadril no fim do *backswing*; **separação ombro-quadril** | separação = diferença entre alinhamento dos ombros e do quadril ([Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)); giro de ombros maior que o do quadril pré-tensiona a musculatura ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/)) | B |
| Carregamento | Flexão dos joelhos | uso do *leg drive* nos golpes de fundo ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/)) | A |
| Aceleração | Timing dos picos de rotação da pelve e do tronco antes do contato | elite: −0,075 s e −0,057 s ([Landlinger et al. 2010](https://pubmed.ncbi.nlm.nih.gov/24149792/)) | B (exige ≥ 60 fps) |
| Contato | Ângulos de cotovelo e punho no impacto | repetíveis em profissionais ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/)) | A (punho: C) |
| Contato | Distância do contato à frente do pé da frente | topspin ~0,26 m à frente vs backspin ~0,05 m (aproximação) ([Elliott & Marsh 1989](https://pubmed.ncbi.nlm.nih.gov/2621759/)) | A |
| Contato | Trajetória do punho antes do contato (de baixo para cima) | topspin sobe ~0,48 rad (~27°) ([Elliott & Marsh 1989](https://pubmed.ncbi.nlm.nih.gov/2621759/)) | A |
| Terminação | Rotação do tronco completada; punho termina sobre o ombro oposto | convenção de coaching | A |

### Backhand de uma mão / de duas mãos
- Mesmas Fases do forehand. Diferença central: o **2 mãos depende mais da rotação do tronco**; o **1 mão depende mais das rotações segmentares do braço** ([Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)).
- Separação ombro-quadril no *backswing*: ~30° (uma mão) e ~20° (duas mãos) ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/)).
- Rotação durante a aceleração (até o contato): ombros ~30° e quadril ~19° no 1 mão vs ~71° e ~47° no 2 mãos (Stepien et al. 2011, tabela em [Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)).
- 2 mãos: um dos modelos descreve os cotovelos relativamente estendidos durante a aceleração; o braço não dominante tem papel ativo (velocidades lineares do lado não dominante maiores) ([Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)).
- Métricas: separação no fim do *backswing* (B), rotação de ombros e quadril na aceleração (B), extensão do cotovelo dominante no contato (A), distância do contato à frente do corpo (A), (1 mão) abertura do braço não dominante para trás no contato (A, convenção de coaching).

### Slice
- Comparado ao topspin: raquete recua menos (fim do *backswing* diferente), trajetória **descendente** antes do contato (~0,34 rad ≈ 19° para baixo), contato mais perto do pé da frente (~0,05 m), face aberta e raquete mais lenta (16,6 vs 26,5 m/s) ([Elliott & Marsh 1989](https://pubmed.ncbi.nlm.nih.gov/2621759/), forehand de aproximação; tomar como aproximação para o slice de backhand).
- O slice de backhand é um golpe de **uma mão** mesmo para quem joga backhand de duas mãos, com padrão de coordenação próprio ([Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)).
- Métricas: altura do punho no fim do *backswing* em relação ao ombro (A), ângulo da trajetória do punho antes do contato (A), contato à frente do pé (A), rotação de tronco pequena (B), terminação à frente e baixa (A). Ângulo da face da raquete: C.

### Dropshot
- **Evidência fraca:** não há estudo biomecânico primário do dropshot de fundo nas fontes consultadas; há estudo do *drop volley* vs voleio, que difere na trajetória da cabeça da raquete ([Furuya et al. 2021](https://pubmed.ncbi.nlm.nih.gov/34520488/)).
- Proposta: tratar como variação do slice. Métricas: semelhança da **preparação** com o slice do próprio Jogador (disfarce), desaceleração do punho nos últimos quadros antes do contato (A), terminação curta (A). Face da raquete: C.

### Voleio
- Golpe de precisão: menos segmentos, que se movem como unidade (giro de ombros, passo à frente com a perna da frente e avanço do braço juntos) ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/), Tabela 1). O *split step* faz parte da preparação ([Elliott 2006](https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/)).
- Tempos de referência: reação 205–226 ms; tempo de golpe 381–803 ms conforme a velocidade da bola; 75 % dos voleios têm um avanço nítido da raquete logo antes do impacto ([Chow et al. 1999](https://pubmed.ncbi.nlm.nih.gov/10378913/)).
- Métricas: presença e momento do *split step* (A), *backswing* curto: deslocamento do punho para trás ÷ tronco (A), passo à frente no contato (A), contato à frente do corpo (A), cotovelo/punho estáveis no contato (A), terminação curta (A).

### Smash
- Sem fonte primária sólida de tênis nas buscas (achado: estudo de *soft-tennis*, [Ida et al. 2005](https://pubmed.ncbi.nlm.nih.gov/16498179/)). Proposta: reaproveitar as métricas do saque das Fases carregamento → terminação (cotovelo na armação, abdução do braço e inclinação do tronco no contato, altura do contato), sem as métricas do lançamento, mais o giro lateral e o braço não dominante apontando para a bola na preparação. Marcar como "heurística, sem norma publicada".

## 6. Nota de similaridade (0–100)

Estrutura hierárquica, para que o Claude e a UI possam explicar a nota:

1. **Nota por métrica** `m`: desvio `d_m = valor_Jogador − valor_Pro` (no evento ou como média na Fase). Nota `s_m = 100 · exp(−½ · (d_m / τ_m)²)`, onde `τ_m` é a tolerância. Com `d = τ` a nota é ~61; com `d = 2τ`, ~14.
2. **Tolerância `τ_m`:** `max(DP_intra_Pro, piso_m)`, onde `DP_intra_Pro` é o desvio-padrão da métrica entre **vários Clipes do mesmo Pro** (recomendar ≥ 3 por Tipo de Golpe; com um clipe só não há como separar estilo de ruído) e `piso_m` é o ruído de medição esperado da pose (ex.: 5° para ângulos A, 10° para B) ou o DP publicado entre profissionais (ex.: inclinação do tronco no contato ± 7°, cotovelo ± 4°, joelho ± 14°; [Kovacs & Ellenbecker 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/)).
3. **Termo de forma por Fase:** distância de DTW normalizada pelo comprimento do caminho, sobre o vetor de ângulos, convertida com o mesmo núcleo gaussiano (τ calibrado).
4. **Nota da Fase** = `0,7 · média ponderada das métricas-chave + 0,3 · forma` (posições-chave pesam mais, ver princípio de Elliott 2006).
5. **Nota do Golpe** = média ponderada das Fases. Pesos iniciais sugeridos: saque — preparação 10 %, carregamento 35 %, aceleração/contato 40 %, terminação 15 %; golpes de fundo — 15/30/40/15; voleio — 30 (preparação/*split step*)/10/45/15.
6. **Confiança:** métricas com `visibility` média < limiar, ou que dependem de velocidade com fps < 60, são excluídas e o peso é redistribuído; a UI mostra "confiança baixa" se mais de ~30 % do peso foi excluído.
7. **Calibração:** ajustar `τ` e pesos para que (a) clipes do mesmo Pro entre si deem ~90–100, (b) dois Pros compatíveis diferentes deem ~75–90 e (c) iniciantes fiquem bem abaixo. Isso exige um pequeno conjunto de calibração (ver perguntas em aberto).

Por que não um número único "de pose" (ex.: distância média de articulações após Procrustes): não diz **o que** corrigir, mistura estilo legítimo com erro técnico e não conversa com a literatura. Esse número pode ficar como termo de forma, não como nota principal.

## 7. Saída da Comparação (para a UI e o prompt do Claude)

Por Golpe: eventos detectados (com quadros), caminho de alinhamento para o vídeo sincronizado, tabela de métricas por Fase (valor do Jogador, valor do Pro, tolerância, nota, confiança), métricas de timing, notas por Fase e nota final. As 2–3 métricas com maior perda ponderada viram as "correções" a serem explicadas pelo Claude.

## Perguntas em aberto que a pesquisa levantou

1. **Slice e dropshot sem lado:** o Tipo de Golpe "slice" (e "dropshot") não diz se é de forehand ou de backhand, e as mecânicas são diferentes. Dividir em slice de forehand / slice de backhand?
2. **Filtro por tipo de backhand no slice:** o slice de backhand é de uma mão mesmo para quem joga backhand de duas mãos ([Genevois et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/)). Para o slice, o filtro do Perfil de Jogador deveria considerar só a mão dominante.
3. **Raquete:** sem a raquete, as métricas que mais explicam a velocidade (rotação do ombro, pronação, punho, face da raquete) ficam de fora. Depende do ticket de detecção de raquete.
4. **Protocolo de filmagem:** fps mínimo (≥ 60, ideal 120/240), vista recomendada (igual à dos Clipes de Referência, por trás) e se o áudio será gravado (necessário para o contato preciso).
5. **Número de Clipes de Referência por Pro e por Tipo de Golpe:** ≥ 3 para estimar a tolerância; isso afeta o trabalho de curadoria do Jogador.
6. **Conjunto de calibração da nota:** quem rotula / com que vídeos se calibram os `τ` e os pesos? Sugestão: Pro vs ele mesmo, Pro vs Pro e Jogador vs Pro com avaliação subjetiva do próprio Jogador.
7. **Qualidade do 3D levantado em movimentos de tênis:** precisa de verificação prática (protótipo) comparando métricas 2D e 3D no mesmo golpe filmado de duas vistas.
8. **Smash e dropshot** não têm referência biomecânica primária sólida; suas métricas serão heurísticas e as notas deveriam ser marcadas como "experimentais".

## Fontes

- Kovacs M., Ellenbecker T. (2011). *An 8-Stage Model for Evaluating the Tennis Serve.* Sports Health 3(6):504–513. https://pmc.ncbi.nlm.nih.gov/articles/PMC3445225/
- Elliott B. (2006). *Biomechanics and tennis.* Br J Sports Med 40:392–396. https://pmc.ncbi.nlm.nih.gov/articles/PMC2577481/
- Fleisig G., Nicholls R., Elliott B., Escamilla R. (2003). *Kinematics used by world class tennis players to produce high-velocity serves.* Sports Biomech 2(1):51–64. https://pubmed.ncbi.nlm.nih.gov/14658245/
- Reid M., Elliott B., Alderson J. (2008). *Lower-limb coordination and shoulder joint mechanics in the tennis serve.* Med Sci Sports Exerc. https://pubmed.ncbi.nlm.nih.gov/18202570/
- Landlinger J. et al. (2010). *Key factors and timing patterns in the tennis forehand of different skill levels.* J Sports Sci Med 9:643–651. https://pubmed.ncbi.nlm.nih.gov/24149792/
- Genevois C., Reid M., Rogowski I., Crespo M. (2015). *Performance factors related to the different tennis backhand groundstrokes: a review.* J Sports Sci Med 14:194–202. https://pmc.ncbi.nlm.nih.gov/articles/PMC4306773/
- Elliott B., Marsh T., Overheu P. (1989). *A biomechanical comparison of the topspin and backspin forehand approach shots in tennis.* J Sports Sci 7(3):215–227. https://pubmed.ncbi.nlm.nih.gov/2621759/
- Chow J.W. et al. (1999). *Movement characteristics of the tennis volley.* Med Sci Sports Exerc 31(6). https://pubmed.ncbi.nlm.nih.gov/10378913/
- Furuya R. et al. (2021). *Difference in racket head trajectory and muscle activity between the standard volley and the drop volley in tennis.* https://pubmed.ncbi.nlm.nih.gov/34520488/
- Sakoe H., Chiba S. (1978). *Dynamic programming algorithm optimization for spoken word recognition.* IEEE TASSP 26(1):43–49. https://ieeexplore.ieee.org/document/1163055
- Cuturi M., Blondel M. (2017). *Soft-DTW: a Differentiable Loss Function for Time-Series.* ICML. https://proceedings.mlr.press/v70/cuturi17a
- Umeyama S. (1991). *Least-squares estimation of transformation parameters between two point patterns.* IEEE TPAMI 13(4). https://ieeexplore.ieee.org/document/88573
- Google AI Edge. *MediaPipe Pose Landmarker.* https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker
- Zhu W. et al. (2023). *MotionBERT.* ICCV. https://github.com/walter0807/motionbert
- Pavllo D. et al. (2019). *3D human pose estimation in video with temporal convolutions (VideoPose3D).* CVPR. https://github.com/facebookresearch/VideoPose3D
- Wang J. et al. *Tennis Serve Analysis Dataset* (US Open 2024; RTMPose + MotionBERT + DTW). https://github.com/jasnwag/tennis_serve_dataset
- Liu J. (2025). *Automated Tennis Swing Analysis Using Pose Estimation and Optical Flow.* Stanford EE367 (relatório de curso; fonte secundária, usada só como exemplo de normalização). https://web.stanford.edu/class/ee367/Winter2025/report/report_Jeffrey_Liu.pdf
