# Precisión de los modelos

_Actualizado automáticamente: 2026-12-16 04:25 UTC_

## LaLiga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    162    53.7%   0.573    0.968   0.192
  Referencia (frecuencias)          162    40.7%   0.666    1.096   0.235
  Modelo (partidos c/cuotas)        162    53.7%   0.573    0.968   0.192
  Mercado de apuestas               162    54.3%   0.552    0.936   0.185

  Acierto en más/menos de 2.5 goles: 62.3% (162 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.9%  →  real   8.3%  (12)
  Predicho 10-20 %  media  16.1%  →  real   3.8%  (53)
  Predicho 20-30 %  media  26.0%  →  real  28.3%  (223)
  Predicho 30-40 %  media  34.8%  →  real  33.9%  (59)
  Predicho 40-50 %  media  45.3%  →  real  40.3%  (67)
  Predicho 50-60 %  media  54.1%  →  real  62.5%  (40)
  Predicho 60-70 %  media  63.6%  →  real  56.2%  (16)
  Predicho 70-80 %  media  73.4%  →  real  92.9%  (14)
  Predicho 80-90 %  media  83.7%  →  real 100.0%  (2)
```

## Premier League (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    150    44.0%   0.631    1.048   0.211
  Referencia (frecuencias)          150    42.0%   0.658    1.086   0.223
  Modelo (partidos c/cuotas)        150    44.0%   0.631    1.048   0.211
  Mercado de apuestas               150    46.7%   0.627    1.042   0.209

  Acierto en más/menos de 2.5 goles: 53.3% (150 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.7%  →  real   0.0%  (4)
  Predicho 10-20 %  media  16.5%  →  real  16.1%  (31)
  Predicho 20-30 %  media  25.9%  →  real  28.8%  (215)
  Predicho 30-40 %  media  35.1%  →  real  33.3%  (81)
  Predicho 40-50 %  media  45.0%  →  real  40.6%  (69)
  Predicho 50-60 %  media  54.6%  →  real  48.5%  (33)
  Predicho 60-70 %  media  63.6%  →  real  61.5%  (13)
  Predicho 70-80 %  media  75.1%  →  real 100.0%  (3)
  Predicho 80-90 %  media  80.0%  →  real 100.0%  (1)
```

## Serie A (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    150    56.0%   0.567    0.961   0.203
  Referencia (frecuencias)          150    48.0%   0.636    1.052   0.238
  Modelo (partidos c/cuotas)        150    56.0%   0.567    0.961   0.203
  Mercado de apuestas               150    60.0%   0.540    0.925   0.193

  Acierto en más/menos de 2.5 goles: 47.3% (150 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   8.5%  →  real   0.0%  (6)
  Predicho 10-20 %  media  16.3%  →  real  18.9%  (53)
  Predicho 20-30 %  media  26.6%  →  real  18.8%  (186)
  Predicho 30-40 %  media  33.8%  →  real  36.8%  (87)
  Predicho 40-50 %  media  44.8%  →  real  49.1%  (55)
  Predicho 50-60 %  media  55.4%  →  real  71.4%  (42)
  Predicho 60-70 %  media  64.4%  →  real  80.0%  (15)
  Predicho 70-80 %  media  73.6%  →  real  66.7%  (6)
```

## Bundesliga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    117    52.1%   0.589    0.985   0.209
  Referencia (frecuencias)          117    48.7%   0.631    1.047   0.231
  Modelo (partidos c/cuotas)        117    52.1%   0.589    0.985   0.209
  Mercado de apuestas               117    53.8%   0.587    0.984   0.208

  Acierto en más/menos de 2.5 goles: 70.9% (117 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.5%  →  real  10.0%  (10)
  Predicho 10-20 %  media  15.9%  →  real  17.0%  (53)
  Predicho 20-30 %  media  24.0%  →  real  24.6%  (142)
  Predicho 30-40 %  media  35.0%  →  real  34.1%  (41)
  Predicho 40-50 %  media  45.4%  →  real  48.6%  (35)
  Predicho 50-60 %  media  54.9%  →  real  44.4%  (36)
  Predicho 60-70 %  media  64.8%  →  real  75.0%  (20)
  Predicho 70-80 %  media  74.0%  →  real  80.0%  (10)
  Predicho 80-90 %  media  85.2%  →  real  33.3%  (3)
  Predicho 90-100%  media  90.0%  →  real 100.0%  (1)
```

## Ligue 1 (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    126    52.4%   0.594    0.996   0.215
  Referencia (frecuencias)          126    45.2%   0.642    1.060   0.238
  Modelo (partidos c/cuotas)        126    52.4%   0.594    0.996   0.215
  Mercado de apuestas               126    52.4%   0.586    0.983   0.211

  Acierto en más/menos de 2.5 goles: 54.0% (126 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.1%  →  real   0.0%  (2)
  Predicho 10-20 %  media  16.8%  →  real  17.6%  (34)
  Predicho 20-30 %  media  25.6%  →  real  23.1%  (173)
  Predicho 30-40 %  media  34.7%  →  real  29.2%  (65)
  Predicho 40-50 %  media  44.3%  →  real  55.8%  (52)
  Predicho 50-60 %  media  55.2%  →  real  56.4%  (39)
  Predicho 60-70 %  media  65.1%  →  real  72.7%  (11)
  Predicho 70-80 %  media  79.9%  →  real 100.0%  (1)
  Predicho 80-90 %  media  81.1%  →  real 100.0%  (1)
```

## NFL (temporada en curso)

```
Validación del modelo en 2026 (semana a semana, sin datos futuros)
══════════════════════════════════════════════════════════════════
  Partidos evaluados: 207
  Acierto ganador (combinado)        ██████████████░░░░░░  67.6%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  63.3%
  Acierto ganador (solo ratings)     ████████████░░░░░░░░  60.9%
  Acierto del favorito del mercado   ██████████████░░░░░░  67.6%
  Brier score: 0.207 (0.25 = lanzar una moneda; menor es mejor) · log-loss 0.601
  Error medio del margen: 9.55 pts · del total: 11.42 pts

── Frente a las casas de apuestas ──────────────────────────────
  Error medio del margen: modelo 9.55 pts vs mercado 9.44 pts
  Acierto contra el spread           ███████████░░░░░░░░░  53.5%  (200)
  ATS con diferencia ≥3 pts          ███████████░░░░░░░░░  53.3%  (45)
  Error medio del total: modelo 11.42 vs mercado 10.61
  Acierto over/under                 █████████░░░░░░░░░░░  44.4%  (207)
  Para ganar apostando a -110 hace falta acertar más del 52.4% contra el spread.
```

## NBA (temporada en curso o, si no ha empezado, la anterior)

```
Validación del modelo en 2026-27 (día a día, sin datos futuros)
═══════════════════════════════════════════════════════════════
  Partidos evaluados: 381
  Acierto ganador (combinado)        █████████████░░░░░░░  65.9%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  62.7%
  Acierto ganador (solo ratings)     █████████████░░░░░░░  64.3%
  Gana siempre el local              ██████████░░░░░░░░░░  51.2%
  Brier score: 0.216 (0.25 = lanzar una moneda; menor es mejor) · solo Elo 0.229 · log-loss 0.621
  Error medio del margen: 11.14 pts · del total: 14.87 pts
  La base no tiene líneas de apuestas de la NBA, así que no hay comparación con el mercado.
```
