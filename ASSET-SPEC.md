# Especificação das poses — personagem de suspense do Nel

## Formato
- PNG com transparência real (RGBA), fundo vazio.
- sRGB. DPI pode ficar em 72 ou 96; para vídeo importam os pixels.
- Não achatar, esticar ou redesenhar o personagem para forçar proporção.
- Preservar preenchimento preto interno, contorno branco de giz, olhos, três fios de cabelo, mãos grandes e sapatos ovais.
- Borda alfa limpa, sem halo branco ou preto; suavização máxima de 1–2 px.
- Sem sombra projetada grudada no personagem. Se houver sombra/porta/cenário importante, exportar separado quando possível.

## Tela padrão para poses de corpo inteiro
- Tela: **1080 × 1920 px** (9:16).
- Origem das coordenadas: canto superior esquerdo; X cresce para a direita, Y para baixo.
- Centro horizontal: **X = 540**.
- Área segura: **X 90–990**, **Y 90–1830**.
- Altura-alvo do personagem em pé/caminhando: aproximadamente **1400 px**.
- Topo do cabelo/cabeça: por volta de **Y = 280**.
- Linha do chão / sola dos sapatos: **Y = 1680**.
- Ponto de ancoragem no chão: **(540, 1680)**.
- Centro aproximado da cabeça em pose frontal: **(540, 610)**.
- Largura máxima comum, incluindo braços: até **760 px** (**X 160–920**), sem cortar mãos.

Essas coordenadas são referência de escala e ancoragem, não uma camisa de força. Em poses correndo, pulando, espiando ou inclinadas, manter a mesma escala do personagem e deixar a pose respirar; não redimensionar cada pose para preencher a tela.

## Poses largas ou de ação
- Se a pose não couber confortavelmente em 1080 × 1920, usar tela transparente **1600 × 1600 px**.
- Centro horizontal: **X = 800**.
- Linha do chão: **Y = 1380**.
- Ancoragem: **(800, 1380)**.
- Manter a altura/escala compatível com a pose frontal.

## Pose da porta / espiando
- Pode enviar a composição completa em 1080 × 1920 para referência.
- Se conseguir separar, o ideal são dois PNGs na mesma tela e coordenadas:
  1. personagem sozinho;
  2. porta/moldura sozinha.
- Assim conseguimos animar o personagem entrando, espiando e recuando sem arrastar a porta junto.

## Expressões / cabeça
- Tela opcional: **1000 × 1000 px**.
- Centro da cabeça: **(500, 500)**.
- Diâmetro aproximado da cabeça: **760 px**.
- Manter olhos e cabelo sem corte.

## Nomes sugeridos
- `suspense_01_frente.png`
- `suspense_02_caminhando.png`
- `suspense_03_correndo.png`
- `suspense_04_pulando.png`
- `suspense_05_porta_personagem.png`
- `suspense_05_porta_moldura.png`
- `suspense_06_espiando.png`
- `suspense_07_medo.png`
- `suspense_08_surpresa.png`

## Vetor
Se em algum momento você vetorizar no CorelDRAW, pode mandar também **SVG** além do PNG. Camadas separadas para cabeça, olhos, braços, pernas, mãos e sapatos ajudariam a criar um rig articulado, mas não é obrigatório para começar.
