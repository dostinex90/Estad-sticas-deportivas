# Precisión de los modelos

_Actualizado automáticamente: 2026-12-31 17:19 UTC_

## LaLiga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    172    55.8%   0.564    0.955   0.192
  Referencia (frecuencias)          172    41.9%   0.660    1.088   0.236
  Modelo (partidos c/cuotas)        172    55.8%   0.564    0.955   0.192
  Mercado de apuestas               172    56.4%   0.541    0.920   0.183

  Acierto en más/menos de 2.5 goles: 64.0% (172 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.8%  →  real   7.7%  (13)
  Predicho 10-20 %  media  16.0%  →  real   3.6%  (56)
  Predicho 20-30 %  media  25.9%  →  real  27.1%  (236)
  Predicho 30-40 %  media  34.8%  →  real  34.4%  (64)
  Predicho 40-50 %  media  45.2%  →  real  41.4%  (70)
  Predicho 50-60 %  media  54.1%  →  real  64.3%  (42)
  Predicho 60-70 %  media  63.5%  →  real  61.1%  (18)
  Predicho 70-80 %  media  73.8%  →  real  93.3%  (15)
  Predicho 80-90 %  media  83.7%  →  real 100.0%  (2)
```

## Premier League (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    180    45.6%   0.621    1.034   0.207
  Referencia (frecuencias)          180    40.6%   0.661    1.091   0.226
  Modelo (partidos c/cuotas)        180    45.6%   0.621    1.034   0.207
  Mercado de apuestas               180    49.4%   0.614    1.022   0.203

  Acierto en más/menos de 2.5 goles: 52.8% (180 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.6%  →  real   0.0%  (5)
  Predicho 10-20 %  media  16.6%  →  real  13.2%  (38)
  Predicho 20-30 %  media  26.0%  →  real  27.7%  (260)
  Predicho 30-40 %  media  35.0%  →  real  34.8%  (92)
  Predicho 40-50 %  media  45.0%  →  real  42.9%  (84)
  Predicho 50-60 %  media  54.5%  →  real  51.2%  (41)
  Predicho 60-70 %  media  63.8%  →  real  60.0%  (15)
  Predicho 70-80 %  media  75.8%  →  real 100.0%  (4)
  Predicho 80-90 %  media  80.0%  →  real 100.0%  (1)
```

## Serie A (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    160    55.6%   0.568    0.962   0.204
  Referencia (frecuencias)          160    46.2%   0.639    1.055   0.240
  Modelo (partidos c/cuotas)        160    55.6%   0.568    0.962   0.204
  Mercado de apuestas               160    58.8%   0.544    0.932   0.195

  Acierto en más/menos de 2.5 goles: 47.5% (160 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   8.5%  →  real   0.0%  (6)
  Predicho 10-20 %  media  16.2%  →  real  18.5%  (54)
  Predicho 20-30 %  media  26.6%  →  real  18.7%  (193)
  Predicho 30-40 %  media  33.9%  →  real  36.4%  (107)
  Predicho 40-50 %  media  44.9%  →  real  50.0%  (56)
  Predicho 50-60 %  media  55.4%  →  real  71.4%  (42)
  Predicho 60-70 %  media  64.8%  →  real  81.2%  (16)
  Predicho 70-80 %  media  73.6%  →  real  66.7%  (6)
```

## Bundesliga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    126    53.2%   0.583    0.977   0.206
  Referencia (frecuencias)          126    50.0%   0.628    1.042   0.229
  Modelo (partidos c/cuotas)        126    53.2%   0.583    0.977   0.206
  Mercado de apuestas               126    55.6%   0.577    0.970   0.203

  Acierto en más/menos de 2.5 goles: 70.6% (126 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.4%  →  real   9.1%  (11)
  Predicho 10-20 %  media  15.9%  →  real  16.1%  (56)
  Predicho 20-30 %  media  24.0%  →  real  24.5%  (151)
  Predicho 30-40 %  media  35.2%  →  real  34.7%  (49)
  Predicho 40-50 %  media  45.2%  →  real  48.6%  (37)
  Predicho 50-60 %  media  54.9%  →  real  43.2%  (37)
  Predicho 60-70 %  media  64.4%  →  real  77.3%  (22)
  Predicho 70-80 %  media  74.0%  →  real  80.0%  (10)
  Predicho 80-90 %  media  85.1%  →  real  50.0%  (4)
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
  Partidos evaluados: 238
  Acierto ganador (combinado)        ██████████████░░░░░░  68.1%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  62.6%
  Acierto ganador (solo ratings)     ████████████░░░░░░░░  61.8%
  Acierto del favorito del mercado   ██████████████░░░░░░  68.5%
  Brier score: 0.207 (0.25 = lanzar una moneda; menor es mejor) · log-loss 0.601
  Error medio del margen: 9.43 pts · del total: 11.12 pts

── Frente a las casas de apuestas ──────────────────────────────
  Error medio del margen: modelo 9.43 pts vs mercado 9.28 pts
  Acierto contra el spread           ███████████░░░░░░░░░  54.6%  (229)
  ATS con diferencia ≥3 pts          ██████████░░░░░░░░░░  50.0%  (54)
  Error medio del total: modelo 11.12 vs mercado 10.39
  Acierto over/under                 █████████░░░░░░░░░░░  43.7%  (238)
  Para ganar apostando a -110 hace falta acertar más del 52.4% contra el spread.
```

## NBA (temporada en curso o, si no ha empezado, la anterior)

```
Validación del modelo en 2026-27 (día a día, sin datos futuros)
═══════════════════════════════════════════════════════════════
  Partidos evaluados: 497
  Acierto ganador (combinado)        █████████████░░░░░░░  66.2%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  64.0%
  Acierto ganador (solo ratings)     █████████████░░░░░░░  64.4%
  Gana siempre el local              ██████████░░░░░░░░░░  51.3%
  Brier score: 0.215 (0.25 = lanzar una moneda; menor es mejor) · solo Elo 0.225 · log-loss 0.619
  Error medio del margen: 11.11 pts · del total: 14.65 pts
  La base no tiene líneas de apuestas de la NBA, así que no hay comparación con el mercado.
```
