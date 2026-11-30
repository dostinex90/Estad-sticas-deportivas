# Precisión de los modelos

_Actualizado automáticamente: 2026-11-30 22:43 UTC_

## LaLiga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    138    55.1%   0.572    0.968   0.197
  Referencia (frecuencias)          138    41.3%   0.663    1.091   0.238
  Modelo (partidos c/cuotas)        138    55.1%   0.572    0.968   0.197
  Mercado de apuestas               138    55.1%   0.552    0.938   0.190

  Acierto en más/menos de 2.5 goles: 60.9% (138 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.7%  →  real  10.0%  (10)
  Predicho 10-20 %  media  16.1%  →  real   4.7%  (43)
  Predicho 20-30 %  media  26.1%  →  real  26.6%  (192)
  Predicho 30-40 %  media  35.0%  →  real  35.8%  (53)
  Predicho 40-50 %  media  45.3%  →  real  43.9%  (57)
  Predicho 50-60 %  media  54.0%  →  real  60.6%  (33)
  Predicho 60-70 %  media  63.2%  →  real  58.3%  (12)
  Predicho 70-80 %  media  73.2%  →  real  91.7%  (12)
  Predicho 80-90 %  media  83.7%  →  real 100.0%  (2)
```

## Premier League (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    120    44.2%   0.629    1.044   0.216
  Referencia (frecuencias)          120    41.7%   0.658    1.085   0.229
  Modelo (partidos c/cuotas)        120    44.2%   0.629    1.044   0.216
  Mercado de apuestas               120    47.5%   0.622    1.034   0.212

  Acierto en más/menos de 2.5 goles: 49.2% (120 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.7%  →  real   0.0%  (4)
  Predicho 10-20 %  media  16.5%  →  real  17.4%  (23)
  Predicho 20-30 %  media  25.9%  →  real  28.1%  (171)
  Predicho 30-40 %  media  35.2%  →  real  33.3%  (69)
  Predicho 40-50 %  media  45.2%  →  real  41.8%  (55)
  Predicho 50-60 %  media  54.4%  →  real  50.0%  (24)
  Predicho 60-70 %  media  63.2%  →  real  60.0%  (10)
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
  Modelo Poisson                    128    60.2%   0.540    0.922   0.194
  Referencia (frecuencias)          128    48.4%   0.634    1.047   0.240
  Modelo (partidos c/cuotas)        128    60.2%   0.540    0.922   0.194
  Mercado de apuestas               128    63.3%   0.510    0.881   0.182

  Acierto en más/menos de 2.5 goles: 45.3% (128 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   8.0%  →  real   0.0%  (4)
  Predicho 10-20 %  media  16.3%  →  real  11.1%  (45)
  Predicho 20-30 %  media  26.5%  →  real  17.8%  (157)
  Predicho 30-40 %  media  33.8%  →  real  37.2%  (78)
  Predicho 40-50 %  media  44.9%  →  real  52.2%  (46)
  Predicho 50-60 %  media  55.3%  →  real  70.3%  (37)
  Predicho 60-70 %  media  64.1%  →  real  92.3%  (13)
  Predicho 70-80 %  media  74.3%  →  real 100.0%  (4)
```

## Bundesliga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                     99    53.5%   0.589    0.985   0.203
  Referencia (frecuencias)           99    48.5%   0.635    1.053   0.228
  Modelo (partidos c/cuotas)         99    53.5%   0.589    0.985   0.203
  Mercado de apuestas                99    55.6%   0.590    0.989   0.204

  Acierto en más/menos de 2.5 goles: 69.7% (99 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.9%  →  real  12.5%  (8)
  Predicho 10-20 %  media  15.7%  →  real  15.9%  (44)
  Predicho 20-30 %  media  24.0%  →  real  24.2%  (120)
  Predicho 30-40 %  media  35.1%  →  real  32.4%  (37)
  Predicho 40-50 %  media  45.3%  →  real  53.3%  (30)
  Predicho 50-60 %  media  54.9%  →  real  46.7%  (30)
  Predicho 60-70 %  media  64.7%  →  real  73.3%  (15)
  Predicho 70-80 %  media  74.0%  →  real  80.0%  (10)
  Predicho 80-90 %  media  85.2%  →  real  33.3%  (3)
```

## Ligue 1 (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    108    52.8%   0.591    0.991   0.211
  Referencia (frecuencias)          108    45.4%   0.642    1.062   0.237
  Modelo (partidos c/cuotas)        108    52.8%   0.591    0.991   0.211
  Mercado de apuestas               108    54.6%   0.573    0.965   0.203

  Acierto en más/menos de 2.5 goles: 56.5% (108 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   6.1%  →  real   0.0%  (2)
  Predicho 10-20 %  media  17.0%  →  real  17.2%  (29)
  Predicho 20-30 %  media  25.7%  →  real  22.8%  (145)
  Predicho 30-40 %  media  34.8%  →  real  29.5%  (61)
  Predicho 40-50 %  media  44.0%  →  real  56.8%  (44)
  Predicho 50-60 %  media  55.2%  →  real  57.6%  (33)
  Predicho 60-70 %  media  65.3%  →  real  75.0%  (8)
  Predicho 70-80 %  media  79.9%  →  real 100.0%  (1)
  Predicho 80-90 %  media  81.1%  →  real 100.0%  (1)
```

## NFL (temporada en curso)

```
Validación del modelo en 2026 (semana a semana, sin datos futuros)
══════════════════════════════════════════════════════════════════
  Partidos evaluados: 177
  Acierto ganador (combinado)        ██████████████░░░░░░  68.4%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  63.3%
  Acierto ganador (solo ratings)     ████████████░░░░░░░░  61.0%
  Acierto del favorito del mercado   ██████████████░░░░░░  68.9%
  Brier score: 0.207 (0.25 = lanzar una moneda; menor es mejor) · log-loss 0.601
  Error medio del margen: 9.37 pts · del total: 11.38 pts

── Frente a las casas de apuestas ──────────────────────────────
  Error medio del margen: modelo 9.37 pts vs mercado 9.27 pts
  Acierto contra el spread           ███████████░░░░░░░░░  53.5%  (170)
  ATS con diferencia ≥3 pts          ██████████░░░░░░░░░░  52.5%  (40)
  Error medio del total: modelo 11.38 vs mercado 10.42
  Acierto over/under                 ████████░░░░░░░░░░░░  42.4%  (177)
  Para ganar apostando a -110 hace falta acertar más del 52.4% contra el spread.
```

## NBA (temporada en curso o, si no ha empezado, la anterior)

```
Validación del modelo en 2026-27 (día a día, sin datos futuros)
═══════════════════════════════════════════════════════════════
  Partidos evaluados: 296
  Acierto ganador (combinado)        █████████████░░░░░░░  66.6%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  63.9%
  Acierto ganador (solo ratings)     █████████████░░░░░░░  65.5%
  Gana siempre el local              ██████████░░░░░░░░░░  51.4%
  Brier score: 0.206 (0.25 = lanzar una moneda; menor es mejor) · solo Elo 0.221 · log-loss 0.598
  Error medio del margen: 11.11 pts · del total: 15.07 pts
  La base no tiene líneas de apuestas de la NBA, así que no hay comparación con el mercado.
```
