# Ergo-Friend – Monitor de Ergonomia e Postura

Projeto A3 – Estruturas Matemáticas e Computação Gráfica (UNIFACS, 2026.2)

**Equipe:** Bruno Melo · Fernando Mota · Lucas Lopes Albino
**Professores:** Alberlan Lopes, Inácio Borges, Norberto Maciel

## O que faz
Aplicação desktop que lê a webcam, estima a pose com **MediaPipe BlazePose**,
calcula a postura do pescoço e dos ombros com **álgebra linear** (produto escalar,
`atan2`, matrizes homogêneas), suaviza as medidas com uma **relação de recorrência
linear (EMA)** e avisa, visual e sonoramente, quando a má postura persiste por mais
de **10 s** (temporizador com histerese). Todo o processamento é local.

## Estrutura
```
ergo-friend/
├── main.py                      # ponto de entrada
├── core/math_model.py           # SE(2), Algoritmo 1 (ângulos), Algoritmo 2 (EMA)
├── vision/pose_detector.py      # MediaPipe PoseLandmarker (camada de visão)
├── analysis/posture_analyzer.py # Algoritmo 3 (calibração) e 4 (histerese)
├── gui/app.py                   # interface CustomTkinter e laço do pipeline
├── alerts/sound.py              # alerta sonoro em thread separada
├── tests/                       # testes unitários (pytest)
├── models/                      # modelo .task (baixado na 1ª execução)
└── requirements.txt
```

## Instalação
Requisitos: **Python 3.10 a 3.12** e uma webcam.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

## Execução
```bash
python main.py
```
- Na **primeira execução** o modelo `pose_landmarker_lite.task` é baixado para `models/`
  (precisa de internet). Se o download falhar, baixe-o manualmente pela documentação do
  MediaPipe Pose Landmarker e coloque o arquivo em `models/`.
- Sente-se **ereto**, olhando para a tela, e clique em **Calibrar postura** (ou tecle **C**).
  A calibração coleta 30 medições (cerca de 1 s) e define a postura neutra.
- Depois disso o painel mostra θ (pescoço), φ (ombros), d/d_ref (distância) e a barra de
  tempo em má postura. Ao chegar a 10 s o estado vira **BAD** e o alerta sonoro toca.
- O alerta sonoro usa `winsound` (Windows); em outros sistemas usa o sino do terminal.

## Testes
```bash
python -m pytest --cov=core --cov=analysis --cov-report=term-missing
```

## Modelo matemático (resumo)
Com `m_s = (p11 + p12)/2`, `v_n = p0 − m_s` (pescoço), `v_s = p12 − p11` (ombros):

- `θ = arccos( (v_n · u_v) / ‖v_n‖ )`, com `u_v = (0, −1)ᵀ` (vertical ascendente)
- `θ_ori = atan2(v_n,x , −v_n,y)` · `φ = atan2(v_s,y , v_s,x)` · `d_s = ‖v_s‖`
- Coordenadas normalizadas → pixels: `p̃' = S(w, h) · p̃`, com `S = diag(w, h, 1)` (matriz homogênea 3×3)
- **Recorrência:** `θ₀ = θ₀ᵐᵉᵈ`, `θₙ = α·θₙᵐᵉᵈ + (1−α)·θₙ₋₁`, com α = 0,2
- **Calibração:** médias de K = 30 amostras → `(θ_ref, φ_ref, d_ref)`
- **Violação:** `|θ−θ_ref| > 15°` ou `|φ−φ_ref| > 8°` ou `d/d_ref > 1,25`.
  Com violação, `T ← T + Δt`; sem violação, `T ← max(0, T − 1,5·Δt)`.
  Estados: GOOD (sem violação), WARNING (`T < 10 s`), BAD (`T ≥ 10 s`).

## Limitações
- Câmera frontal 2D: mede inclinação e aproximação, mas não a projeção da cabeça para frente em profundidade.
- Com mais de uma pessoa no quadro, o modelo acompanha uma pose (`num_poses = 1`).
- Os limiares (15°, 8°, 1,25 e 10 s) vêm do projeto e podem ser ajustados em `analysis/posture_analyzer.py`.

## Referências
GONZALEZ, R. C.; WOODS, R. E. *Processamento Digital de Imagens*. 3. ed. Pearson, 2010.
ANTON, H.; RORRES, C. *Álgebra Linear com Aplicações*. 10. ed. Bookman, 2012.
BAZAREVSKY, V. et al. *BlazePose: On-device Real-time Body Pose Tracking*. CVPR Workshops, 2020.
Google. *MediaPipe Pose Landmarker*: https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker
