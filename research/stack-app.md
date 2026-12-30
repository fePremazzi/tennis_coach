# Pesquisa: stack do app (Android, iOS e web)

Ticket: [#7](https://github.com/fePremazzi/tennis_coach/issues/7) · Data: 29/12/2026 · Branch descartável, nunca mergeada.

## Pergunta

React Native + Expo atende (1) upload de vídeos grandes, (2) vídeo lado a lado sincronizado com overlay do Esqueleto em Android, iOS e web, (3) captura de câmera com processamento de quadros para a fase 2? Como fica Flutter nos mesmos pontos? Como buildar e instalar no iPhone a partir de um PC Windows, para uso pessoal?

## Resposta curta

**Sim: React Native + Expo (SDK 58, atual) atende o MVP e a fase 2.** Recomendação:

- **Expo SDK 58 + Expo Router**, um código só para Android, iOS e web, sempre com **development build** (não Expo Go) assim que entrar código nativo.
- **Vídeo**: `expo-video` (Android/iOS/web) com dois players controlados por um relógio mestre; o Esqueleto desenhado numa **camada transparente por cima** do `VideoView` (`react-native-svg` ou Skia), não dentro do Skia.
- **Upload**: protocolo **tus** (retomável) com `tus-js-client` + servidor tus no Python; `expo-file-system` `file.upload()` como alternativa simples com progresso.
- **Câmera ao vivo (fase 2)**: `react-native-vision-camera` v5 (`useFrameOutput`) no celular; na web, `getUserMedia` + modelo de pose no navegador. VisionCamera não tem web.
- **iPhone a partir do Windows**: **EAS Build** (plano grátis: 15 builds iOS/mês) + **Apple Developer Program (US$ 99/ano)** com distribuição *internal / ad hoc*. A conta Apple gratuita não serve sem Mac (exige Xcode e expira em 7 dias).
- **Caminho de custo zero no iPhone para o MVP**: usar o **webapp no Safari** (o MVP é só upload + visualização, que roda bem na web). O US$ 99 só passa a ser necessário quando a câmera ao vivo nativa (fase 2) entrar.

Flutter atenderia tecnicamente, mas não traz vantagem decisiva aqui e perde em web (detalhes abaixo).

## 1. Versões atuais (dez/2026)

| Item | Versão | Fonte |
| --- | --- | --- |
| Expo SDK | 58 (lançado em 15/10/2026); SDK 59 em beta desde 16/12/2026 | [Expo changelog](https://expo.dev/changelog) |
| `expo-video` | ~58.0.14 | [docs expo-video](https://docs.expo.dev/versions/latest/sdk/video/) |
| `expo-file-system` | ~58.0.18 | [docs FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/) |
| React Native Skia | v3 (pacote renomeado para `react-native-skia`; `@shopify/react-native-skia` parou na 2.14) | [guia de migração v3](https://wcandillon.github.io/react-native-skia/docs/getting-started/migration) |
| VisionCamera | v5 (Nitro Modules + `react-native-worklets`) | [docs Frame Output](https://react-native-vision-camera.com/docs/guides/frame-processors) |
| Flutter | 3.50.4 estável (21/12/2026), Dart 3.14 | [releases_linux.json](https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json) |

## 2. Upload de vídeos grandes (Sessões)

Uma Sessão de treino pode ter vários GB (4K/60 fps). Requisitos: progresso, cancelar, sobreviver a queda de Wi-Fi.

**Expo (`expo-file-system`, nativo)**

- `file.upload(url, { onProgress })` envia o arquivo com callback de bytes enviados; `file.createUploadTask()` dá estado e cancelamento. Métodos `POST | PUT | PATCH`, tipo `BINARY_CONTENT` (padrão) ou `MULTIPART`. No iOS exige `expo-file-system` ≥ 58.0.16 (versões anteriores podem travar o app). [Fonte](https://docs.expo.dev/versions/latest/sdk/filesystem/)
- No iOS a opção `sessionType: 'background'` (padrão) deixa a transferência continuar com o app suspenso, **mas** o `UploadTask` em JS não é restaurado se o app for encerrado. [Fonte](https://docs.expo.dev/versions/latest/sdk/filesystem/)
- **Não há retomada de upload** (pause/resume existe só para *download*). E `expo-file-system` não suporta web (plataformas listadas: Android, iOS, tvOS).

**tus (recomendado)**

- `tus-js-client` é um cliente puro JS do protocolo tus de upload retomável e roda em navegadores, Node e **React Native**; `findPreviousUploads()` + `resumeFromPreviousUpload()` retomam de onde parou. [Fonte](https://github.com/tus/tus-js-client)
- Vantagem: o **mesmo código** no web e no celular, e o servidor Python local só precisa de um endpoint tus (ex.: `tusd` ao lado do servidor, ou uma implementação tus em Python).
- Ponto a validar em protótipo: como o `tus-js-client` lê um arquivo de vários GB no React Native (em pedaços, sem carregar tudo na memória). Se não for bom, alternativa: upload em chunks próprio usando `FileHandle` do `expo-file-system` (leitura por stream) + `fetch`.

**Flutter**: `http`/`dio` com progresso e pacotes tus da comunidade; equivalente, sem vantagem.

## 3. Vídeo lado a lado sincronizado + overlay do Esqueleto

**Player: `expo-video`** (Android, iOS, tvOS, **Web**; incluso no Expo Go). [Fonte](https://docs.expo.dev/versions/latest/sdk/video/)

- Controle programático: `currentTime` (atribuir faz seek), `seekBy`, `playbackRate` (câmera lenta), `pause/play`, evento `timeUpdate` com intervalo configurável (`timeUpdateEventInterval`), `onFirstFrameRender`.
- **Seek exato por padrão** (`seekTolerance`), e há `ScrubbingModeOptions` para scrubbing rápido (muitos seeks seguidos) em Android/iOS — útil para o "arrastar quadro a quadro" do Coaching.
- `generateThumbnailsAsync` para miniaturas da linha do tempo.
- Problema conhecido no Android: dois `VideoView` **sobrepostos** com `contentFit="cover"` podem desenhar fora dos limites; usar `surfaceType="textureView"` nesses casos. Lado a lado sem sobreposição não é afetado, mas o overlay por cima do vídeo deve ser testado no Android.

**Sincronização**: não existe "player duplo" pronto em nenhuma stack. Padrão: um relógio mestre (o vídeo do Jogador ou um tempo lógico da Fase) e o segundo player seguindo com `currentTime`/`playbackRate`. Como os Golpes são comparados **por Fase** (durações diferentes entre Jogador e Pro), há duas opções:

1. **Sincronizar no cliente**: o servidor manda o mapeamento de tempo (Fase a Fase, ou alinhamento tipo DTW) e o app ajusta `playbackRate` por trecho ou faz seek por quadro. Mais flexível, mais trabalho de UI.
2. **Sincronizar no servidor**: o Python gera os dois clipes já reamostrados no tempo (mesma duração por Fase), e o app só toca dois vídeos iguais em duração. Sincronia trivial em todas as plataformas.

**Overlay do Esqueleto**

- **Mudança importante**: o React Native Skia v3 **removeu `useVideo()`/`Skia.Video()`** (vídeo agora passa por React Native WebGPU). O v3 exige Android API 26+ com Vulkan 1.1, iOS 15.1+, e **não roda no Expo Go**. [Fonte](https://wcandillon.github.io/react-native-skia/docs/getting-started/migration)
- Na web o Skia roda via CanvasKit (WASM de ~2,9 MB gzip, carregado de forma assíncrona; limite de 16 contextos WebGL por página). [Fonte](https://shopify.github.io/react-native-skia/docs/getting-started/web)
- **Recomendação**: não renderizar o vídeo dentro do Skia. Colocar um `<Canvas>` Skia (ou `react-native-svg`, mais leve e sem WASM na web) **transparente e absoluto por cima** do `VideoView`, desenhando as articulações do quadro correspondente ao `currentTime`. Para o Esqueleto (≈ 17–33 pontos + linhas) `react-native-svg` basta; Skia só se precisar de efeitos.
- Precisão quadro a quadro: o `timeUpdate` é por intervalo, não por quadro. Ler `player.currentTime` num loop de animação (Reanimated/`requestAnimationFrame`) e, na web, `HTMLVideoElement.requestVideoFrameCallback` se precisar de precisão de quadro. Validar a defasagem em protótipo.
- **Plano B garantido**: o servidor "queima" o Esqueleto no vídeo (OpenCV/ffmpeg) e o app toca o vídeo com Esqueleto e o sem Esqueleto. Sincronia perfeita em qualquer plataforma, ao custo de menos interatividade.

**Flutter**: `video_player` roda em Android, iOS, macOS e web, mas na web não aceita `VideoPlayerController.file` (sem `dart:io`) e formatos dependem do navegador. [Fonte](https://pub.dev/packages/video_player) Overlay com `CustomPaint` sobre o vídeo é natural e é um ponto forte do Flutter. A sincronização tem o mesmo problema e a mesma solução.

## 4. Câmera com processamento de quadros (fase 2, modo ao vivo)

**VisionCamera v5** (Android/iOS, **sem web**)

- O antigo *Frame Processor* virou **Frame Output**: `useFrameOutput({ onFrame(frame) { 'worklet' ... } })`, executado num runtime de worklet separado, de forma síncrona, com quadros em resolução e fps cheios. Exige `react-native-vision-camera-worklets` + `react-native-worklets`. [Fonte](https://react-native-vision-camera.com/docs/guides/frame-processors)
- Formatos `yuv` / `rgb` / `native`; a doc indica `rgb` para LiteRT (TensorFlow Lite), `yuv` para OpenCV e `native` para desenhar no Skia. É preciso chamar `frame.dispose()` ou o pipeline descarta quadros. [Fonte](https://react-native-vision-camera.com/docs/guides/frame-processors)
- Precisa de **development build** (código nativo + Nitro), não roda no Expo Go; tem config plugin para Expo.
- Rodar um modelo de pose on-device (LiteRT/MediaPipe/ML Kit) via plugin nativo é viável; a decisão "on-device vs. enviar ao servidor" é do ticket da fase 2.

**Web**: VisionCamera não tem web; o modo ao vivo na web seria `getUserMedia` + modelo de pose no navegador (ex.: MediaPipe Tasks para web). É uma implementação separada — aceitável, porque a câmera ao vivo faz mais sentido no celular no tripé.

**Flutter**: o plugin `camera` oferece *image stream* para Dart em Android (SDK 24+) e iOS (13+); a web tem limitações próprias (`camera_web`). [Fonte](https://pub.dev/packages/camera) Funciona, mas o processamento por quadro em Dart é menos maduro que o VisionCamera v5 com worklets.

## 5. Buildar e instalar no iPhone a partir do Windows

**Apple**

- **Conta gratuita (Personal Team)**: instala no próprio aparelho **pelo Xcode** (exige Mac); máximo de 3 apps por aparelho, 3 aparelhos e 10 App IDs; provisioning expira em **7 dias** e é preciso rebuildar e reinstalar. [Fonte](https://developer.apple.com/support/compare-memberships/) Sem Mac, não é um caminho oficial.
- **Apple Developer Program**: **US$ 99/ano** (individual), em moeda local onde disponível. [Fonte](https://developer.apple.com/support/enrollment/) Libera certificados/perfis, ad hoc (até 100 iPhones/ano) e TestFlight.
- Ferramentas de sideload no Windows (AltStore, Sideloadly) usam a conta gratuita com re-assinatura a cada 7 dias: não oficiais, frágeis, não recomendadas.

**EAS Build (Expo)**

- Builda na nuvem da Expo (macOS deles), então **não precisa de Mac**. Plano Free: **15 builds Android e 15 builds iOS** (fila de baixa prioridade). [Fonte](https://expo.dev/pricing)
- `"distribution": "internal"` gera APK no Android (instala direto) e, no iOS, perfil **ad hoc** com lista de UDIDs; registra o iPhone com `eas device:create` (QR code/URL) e instala pelo link do build. **Ad hoc exige conta Apple paga.** [Fonte](https://docs.expo.dev/build/internal-distribution/)
- Fluxo diário: um *development build* instalado uma vez; depois o código JS recarrega pelo `expo start --dev-client` (ou EAS Update), sem gastar builds. Rebuild só quando mudar código nativo.
- Expo Go (sem conta Apple, grátis) roda o app no iPhone enquanto só houver módulos incluídos no Expo Go (`expo-video`, `expo-file-system`, `react-native-svg`, Skia v2). Serve para começar, mas não para VisionCamera nem Skia v3.

**Flutter**: sem Mac, depende de CI de terceiros com macOS (ex.: Codemagic) e da mesma conta Apple de US$ 99. A Expo tem a integração mais redonda (credenciais e UDIDs gerenciados pelo EAS).

## 6. Comparação resumida

| Critério | React Native + Expo | Flutter |
| --- | --- | --- |
| Web | React DOM de verdade (`react-native-web`), leve, bom para o webapp do Coaching | Web renderiza em canvas (CanvasKit/Skwasm), mais pesado; `video_player` web sem arquivo local |
| Upload grande | `expo-file-system` (progresso, background no iOS) + `tus-js-client` (retomável, mesmo código web/nativo) | `dio` + tus da comunidade |
| Vídeo sincronizado + overlay | `expo-video` + SVG/Skia por cima; Skia v3 tirou vídeo do core | `video_player` + `CustomPaint`; overlay mais natural |
| Câmera ao vivo | VisionCamera v5 Frame Output (worklets, muito maduro); sem web | `camera` image stream; menos maduro para ML por quadro |
| iPhone sem Mac | EAS Build integrado (grátis até 15 builds iOS/mês) | CI terceirizado |
| Linguagem | TypeScript (mesma do eventual front web) | Dart |

## 7. Recomendação

Ficar com **React Native + Expo SDK 58**. É a preferência inicial e não há bloqueio: todos os requisitos têm solução de primeira parte ou biblioteca madura, e a web é melhor que a do Flutter para o webapp.

Decisões derivadas para o plano:

1. Overlay do Esqueleto como camada separada (SVG/Skia) por cima do `expo-video`; sincronização por Fase resolvida preferencialmente **no servidor** (clipes reamostrados), com o "queimar o Esqueleto no vídeo" como plano B.
2. Upload por **tus** com servidor tus ao lado do servidor Python.
3. MVP pode ser usado no iPhone **via webapp no Safari** (custo zero); assinar o Apple Developer Program (US$ 99/ano) quando a fase 2 (câmera ao vivo nativa) começar, ou antes se o app nativo no iPhone for desejado.
4. Usar development builds desde cedo (VisionCamera e Skia v3 não rodam no Expo Go).

## Perguntas em aberto

- **Sincronia por Fase**: o servidor deve entregar clipes já alinhados no tempo (mais simples no app) ou só o mapeamento de tempo (mais interativo)? Afeta a API servidor↔app.
- **Upload de GB no React Native com `tus-js-client`**: validar leitura em chunks sem estourar memória (protótipo).
- **Webapp no iPhone (Safari) para o MVP**: aceitável no lugar do app nativo até a fase 2? Evita os US$ 99/ano agora.
- **HTTPS na rede local**: o Safari/iOS e `getUserMedia` (câmera na web) exigem contexto seguro; o servidor local vai precisar de certificado ou túnel — conversa com o ticket de acesso remoto.
- **Formato dos vídeos do iPhone (HEVC/HDR)**: o servidor deve transcodificar para H.264 SDR para tocar igual no navegador e no Android?
