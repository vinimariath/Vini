# REVIEW — Como é dentro do nosso corpo?

## Decisões criativas
- Roteiro A ("A viagem de um gole d'água"), plano contínuo: cada cena termina num objeto que abre a próxima
  (boca → esôfago, paredes se abrem → estômago, zoom pelo piloro → intestino, ladrilho vira vaso → sangue,
  chicote → coração, aorta desce → rim, ureter → recuo até o corpo inteiro).
- Não construídos: B "Zoom sem fim" e C "Um dia, por dentro" (ver STORYLINES.md).
- Sem vídeo de referência: visual original, ilustração plana em tons de carne, ciano reservado à água.
- Voz: Kokoro local, voz pf_dora (pt-BR), 1.05x. Legendas a partir da transcrição whisper (small, pt) de cada fala.
- Sem música: o catálogo exige login HeyGen. Cama sonora = ambiente submerso (Freesound) + efeitos.
- Legenda da fala 1 e 8 omitidas de propósito: o título grande do gancho e o título final carregam essas falas.

## Fatos usados (conferir se quiser)
pH do estômago ≈ 2 · esôfago ≈ 25 cm · área do intestino ≈ 30 m² · plasma ≈ 90% água ·
≈ 100 mil batimentos/dia · rins filtram ≈ 180 L/dia e reabsorvem ≈ 99%.

## Medido vs. só olhado
- `check` passa (ok: true). Quadros revisados em todas as cenas, em todos os cortes e na largura de celular.
- O som foi posicionado pelos picos medidos (`hyperframes audio`), não ouvido. O batimento usa playback-rate 1.25
  sincronizado com o pulso do coração; confirmar no arquivo final.

## Mais fraco / com mais tempo
- S6: o coração ainda lembra um pouco um "coração de cartão"; refinaria as câmaras.
- S1→S2: no último quadro do mergulho ainda aparece um pedaço do fundo coral.
- A pronúncia de "vilosidades" pelo Kokoro soa pouco natural.

## Avisos mantidos de propósito
- contrast_aa_failure nas legendas "30" e "100 mil": o texto tem contorno escuro de 12 px que o check não considera.
