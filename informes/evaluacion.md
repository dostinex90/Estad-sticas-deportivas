# Precisión de los modelos

_Actualizado automáticamente: 2026-12-12 02:36 UTC_

## LaLiga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    152    54.6%   0.570    0.965   0.197
  Referencia (frecuencias)          152    41.4%   0.662    1.090   0.238
  Modelo (partidos c/cuotas)        152    54.6%   0.570    0.965   0.197
  Mercado de apuestas               152    55.3%   0.549    0.933   0.189

  Acierto en más/menos de 2.5 goles: 61.8% (152 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.8%  →  real   9.1%  (11)
  Predicho 10-20 %  media  16.1%  →  real   4.3%  (47)
  Predicho 20-30 %  media  26.0%  →  real  26.6%  (214)
  Predicho 30-40 %  media  35.0%  →  real  37.0%  (54)
  Predicho 40-50 %  media  45.4%  →  real  41.3%  (63)
  Predicho 50-60 %  media  54.1%  →  real  61.5%  (39)
  Predicho 60-70 %  media  63.6%  →  real  64.3%  (14)
  Predicho 70-80 %  media  73.6%  →  real  91.7%  (12)
  Predicho 80-90 %  media  83.7%  →  real 100.0%  (2)
```

## Premier League (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    140    44.3%   0.631    1.049   0.211
  Referencia (frecuencias)          140    42.1%   0.657    1.086   0.223
  Modelo (partidos c/cuotas)        140    44.3%   0.631    1.049   0.211
  Mercado de apuestas               140    46.4%   0.627    1.042   0.209

  Acierto en más/menos de 2.5 goles: 51.4% (140 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.7%  →  real   0.0%  (4)
  Predicho 10-20 %  media  16.3%  →  real  17.2%  (29)
  Predicho 20-30 %  media  25.9%  →  real  29.0%  (200)
  Predicho 30-40 %  media  35.1%  →  real  32.5%  (77)
  Predicho 40-50 %  media  45.1%  →  real  39.7%  (63)
  Predicho 50-60 %  media  54.4%  →  real  50.0%  (30)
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
  Modelo Poisson                    140    58.6%   0.553    0.941   0.198
  Referencia (frecuencias)          140    48.6%   0.634    1.049   0.239
  Modelo (partidos c/cuotas)        140    58.6%   0.553    0.941   0.198
  Mercado de apuestas               140    62.1%   0.523    0.901   0.187

  Acierto en más/menos de 2.5 goles: 45.7% (140 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   8.4%  →  real   0.0%  (5)
  Predicho 10-20 %  media  16.3%  →  real  16.0%  (50)
  Predicho 20-30 %  media  26.4%  →  real  17.5%  (171)
  Predicho 30-40 %  media  33.8%  →  real  36.5%  (85)
  Predicho 40-50 %  media  45.0%  →  real  53.1%  (49)
  Predicho 50-60 %  media  55.4%  →  real  70.7%  (41)
  Predicho 60-70 %  media  64.2%  →  real  85.7%  (14)
  Predicho 70-80 %  media  73.9%  →  real  80.0%  (5)
```

## Bundesliga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    108    53.7%   0.582    0.975   0.203
  Referencia (frecuencias)          108    49.1%   0.632    1.048   0.229
  Modelo (partidos c/cuotas)        108    53.7%   0.582    0.975   0.203
  Mercado de apuestas               108    55.6%   0.586    0.982   0.205

  Acierto en más/menos de 2.5 goles: 68.5% (108 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.5%  →  real  10.0%  (10)
  Predicho 10-20 %  media  15.8%  →  real  16.7%  (48)
  Predicho 20-30 %  media  24.0%  →  real  24.2%  (132)
  Predicho 30-40 %  media  35.1%  →  real  32.4%  (37)
  Predicho 40-50 %  media  45.4%  →  real  50.0%  (32)
  Predicho 50-60 %  media  55.0%  →  real  47.1%  (34)
  Predicho 60-70 %  media  64.9%  →  real  76.5%  (17)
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
  Modelo Poisson                    117    53.0%   0.592    0.994   0.212
  Referencia (frecuencias)          117    44.4%   0.645    1.066   0.238
  Modelo (partidos c/cuotas)        117    53.0%   0.592    0.994   0.212
  Mercado de apuestas               117    54.7%   0.578    0.972   0.205

  Acierto en más/menos de 2.5 goles: 54.7% (117 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.1%  →  real   0.0%  (2)
  Predicho 10-20 %  media  16.9%  →  real  18.2%  (33)
  Predicho 20-30 %  media  25.5%  →  real  22.6%  (159)
  Predicho 30-40 %  media  34.8%  →  real  29.5%  (61)
  Predicho 40-50 %  media  44.2%  →  real  56.5%  (46)
  Predicho 50-60 %  media  55.3%  →  real  57.9%  (38)
  Predicho 60-70 %  media  64.9%  →  real  70.0%  (10)
  Predicho 70-80 %  media  79.9%  →  real 100.0%  (1)
  Predicho 80-90 %  media  81.1%  →  real 100.0%  (1)
```

## NFL (temporada en curso)

```
Validación del modelo en 2026 (semana a semana, sin datos futuros)
══════════════════════════════════════════════════════════════════
  Partidos evaluados: 193
  Acierto ganador (combinado)        █████████████░░░░░░░  67.4%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  62.7%
  Acierto ganador (solo ratings)     ████████████░░░░░░░░  60.1%
  Acierto del favorito del mercado   ██████████████░░░░░░  67.9%
  Brier score: 0.211 (0.25 = lanzar una moneda; menor es mejor) · log-loss 0.609
  Error medio del margen: 9.45 pts · del total: 11.42 pts

── Frente a las casas de apuestas ──────────────────────────────
  Error medio del margen: modelo 9.45 pts vs mercado 9.32 pts
  Acierto contra el spread           ██████████░░░░░░░░░░  52.2%  (186)
  ATS con diferencia ≥3 pts          ██████████░░░░░░░░░░  52.5%  (40)
  Error medio del total: modelo 11.42 vs mercado 10.56
  Acierto over/under                 █████████░░░░░░░░░░░  43.5%  (193)
  Para ganar apostando a -110 hace falta acertar más del 52.4% contra el spread.
```

## NBA (temporada en curso o, si no ha empezado, la anterior)

```
Validación del modelo en 2026-27 (día a día, sin datos futuros)
═══════════════════════════════════════════════════════════════
  Partidos evaluados: 355
  Acierto ganador (combinado)        █████████████░░░░░░░  65.6%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  62.8%
  Acierto ganador (solo ratings)     █████████████░░░░░░░  64.5%
  Gana siempre el local              ██████████░░░░░░░░░░  51.0%
  Brier score: 0.215 (0.25 = lanzar una moneda; menor es mejor) · solo Elo 0.230 · log-loss 0.621
  Error medio del margen: 11.17 pts · del total: 14.95 pts
  La base no tiene líneas de apuestas de la NBA, así que no hay comparación con el mercado.
```
