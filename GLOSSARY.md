# Glossário — Tennis Coach

Linguagem do domínio. Sem detalhes de implementação.

## Jogador e referências

**Jogador**
O dono do app: a pessoa cujos golpes são analisados.

**Perfil de Jogador**
A configuração do jogo do Jogador: mão dominante (destro/canhoto) e tipo de backhand (uma mão / duas mãos). Determina quais Pros de Referência são comparáveis.
_Evitar_: cadastro, conta

**Pro de Referência**
Um jogador profissional (ex.: Alcaraz, Djokovic, Sinner) cujos Golpes servem de modelo. Só é comparável com o Jogador se o seu perfil (mão dominante, tipo de backhand) for compatível com o Perfil de Jogador.
_Evitar_: profissional, atleta modelo

**Clipe de Referência**
Um trecho de vídeo escolhido manualmente pelo Jogador mostrando um Golpe de um Pro de Referência. Dele se extrai o Esqueleto; o vídeo em si não é o artefato de referência.

## Análise

**Sessão**
Um vídeo enviado pelo Jogador (treino ou jogo), que contém zero ou mais Golpes.
_Evitar_: upload, gravação

**Golpe**
Um único movimento de bater na bola, recortado de uma Sessão ou de um Clipe de Referência, com um Tipo de Golpe.
_Evitar_: shot, jogada

**Tipo de Golpe**
A categoria de um Golpe: saque, forehand, backhand de uma mão, backhand de duas mãos, slice, dropshot, voleio, smash.

**Esqueleto**
A sequência, quadro a quadro, das posições das articulações do corpo (e da raquete, quando disponível) durante um Golpe. É o "wireframe" desenhado sobre o vídeo e a base de toda comparação.
_Evitar_: wireframe (na fala do usuário significa o mesmo), pose

**Fase**
Um trecho do Golpe com significado técnico (ex.: preparação, carregamento, contato, terminação). Golpes são comparados fase a fase.

**Comparação**
O confronto entre o Esqueleto de um Golpe do Jogador e o Esqueleto de um Golpe do mesmo Tipo de um Pro de Referência compatível, produzindo métricas, uma nota e correções.

## Seções do app

**Coaching**
A seção que analisa o movimento dos Golpes e os compara com Pros de Referência.

**Estatísticas**
A seção que mede a bola: velocidade, efeito (flat/topspin) e onde ela quicou na quadra.
