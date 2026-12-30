# Glossário — Tennis Coach

Linguagem do domínio. Sem detalhes de implementação.

## Jogador e referências

**Jogador**
O dono do app: a pessoa cujos golpes são analisados.

**Perfil de Jogador**
A configuração do jogo do Jogador. Tem dois **atributos de compatibilidade** (mão dominante: destro/canhoto; tipo de backhand: uma mão/duas mãos), que decidem quais Pros de Referência são comparáveis, e **atributos descritivos** (altura, empunhadura do forehand, nível), que só influenciam sugestões e o tom do feedback.
_Evitar_: cadastro, conta

**Pro de Referência**
Um jogador profissional, em atividade ou aposentado (ex.: Alcaraz, Djokovic, Federer), cujos Golpes servem de modelo. É **compatível** com o Jogador num Tipo de Golpe quando tem a mesma mão dominante e, no backhand com topspin, o mesmo tipo de backhand.
_Evitar_: profissional, atleta modelo

**Catálogo de Pros**
O conjunto de Pros de Referência disponíveis no app, cada um com seus atributos de compatibilidade e seus Clipes de Referência.

**Pro Padrão**
O Pro de Referência sugerido para um Tipo de Golpe quando o Jogador não escolheu outro.

**Referência Média**
O padrão de um Tipo de Golpe formado pelas métricas por Fase de vários Pros de Referência compatíveis com o Jogador, com a faixa de variação entre eles. Não é um Golpe nem uma pessoa: não tem Esqueleto nem vídeo próprios.
_Evitar_: modelo ideal, Pro médio, Pro virtual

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
O confronto entre o Esqueleto de um Golpe do Jogador e o Esqueleto de um Golpe do mesmo Tipo de um Pro de Referência compatível, ou com a Referência Média desse Tipo de Golpe, produzindo métricas, uma nota e correções.

## Seções do app

**Coaching**
A seção que analisa o movimento dos Golpes e os compara com Pros de Referência.

**Estatísticas**
A seção que mede a bola: velocidade, efeito (flat/topspin) e onde ela quicou na quadra.
