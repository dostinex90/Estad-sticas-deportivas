# Precisión de los modelos

_Actualizado automáticamente: 2026-12-02 07:02 UTC_

## LaLiga (temporada en curso)

```
Validación histórica del modelo (sin mirar el futuro)
═════════════════════════════════════════════════════
  Para cada jornada se ajusta el modelo solo con los partidos anteriores y se predice esa jornada.
  Brier, log-loss y RPS: menor es mejor. RPS es la métrica estándar para 1X2.

                               Partidos  Acierto   Brier  LogLoss     RPS
  Modelo Poisson                    139    54.7%   0.574    0.970   0.196
  Referencia (frecuencias)          139    41.0%   0.664    1.093   0.238
  Modelo (partidos c/cuotas)        139    54.7%   0.574    0.970   0.196
  Mercado de apuestas               139    54.7%   0.553    0.940   0.190

  Acierto en más/menos de 2.5 goles: 61.2% (139 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   7.7%  →  real  10.0%  (10)
  Predicho 10-20 %  media  16.1%  →  real   4.7%  (43)
  Predicho 20-30 %  media  26.1%  →  real  26.8%  (194)
  Predicho 30-40 %  media  35.0%  →  real  35.8%  (53)
  Predicho 40-50 %  media  45.3%  →  real  43.1%  (58)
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
  Modelo Poisson                    130    60.8%   0.537    0.918   0.193
  Referencia (frecuencias)          130    47.7%   0.634    1.047   0.241
  Modelo (partidos c/cuotas)        130    60.8%   0.537    0.918   0.193
  Mercado de apuestas               130    63.8%   0.507    0.877   0.181

  Acierto en más/menos de 2.5 goles: 45.4% (130 partidos)

── Calibración (¿lo que el modelo dice 60% ocurre ~60%?) ───────
  Predicho  0-10 %  media   8.0%  →  real   0.0%  (4)
  Predicho 10-20 %  media  16.3%  →  real  11.1%  (45)
  Predicho 20-30 %  media  26.4%  →  real  17.4%  (161)
  Predicho 30-40 %  media  33.8%  →  real  37.2%  (78)
  Predicho 40-50 %  media  45.0%  →  real  53.2%  (47)
  Predicho 50-60 %  media  55.2%  →  real  71.1%  (38)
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
  Partidos evaluados: 178
  Acierto ganador (combinado)        ██████████████░░░░░░  68.0%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  62.9%
  Acierto ganador (solo ratings)     ████████████░░░░░░░░  60.7%
  Acierto del favorito del mercado   ██████████████░░░░░░  68.5%
  Brier score: 0.208 (0.25 = lanzar una moneda; menor es mejor) · log-loss 0.604
  Error medio del margen: 9.45 pts · del total: 11.38 pts

── Frente a las casas de apuestas ──────────────────────────────
  Error medio del margen: modelo 9.45 pts vs mercado 9.34 pts
  Acierto contra el spread           ███████████░░░░░░░░░  53.2%  (171)
  ATS con diferencia ≥3 pts          ██████████░░░░░░░░░░  52.5%  (40)
  Error medio del total: modelo 11.38 vs mercado 10.44
  Acierto over/under                 █████████░░░░░░░░░░░  42.7%  (178)
  Para ganar apostando a -110 hace falta acertar más del 52.4% contra el spread.
```

## NBA (temporada en curso o, si no ha empezado, la anterior)

```
Validación del modelo en 2026-27 (día a día, sin datos futuros)
═══════════════════════════════════════════════════════════════
  Partidos evaluados: 303
  Acierto ganador (combinado)        █████████████░░░░░░░  66.7%
  Acierto ganador (solo Elo)         █████████████░░░░░░░  64.0%
  Acierto ganador (solo ratings)     █████████████░░░░░░░  66.0%
  Gana siempre el local              ██████████░░░░░░░░░░  51.5%
  Brier score: 0.207 (0.25 = lanzar una moneda; menor es mejor) · solo Elo 0.221 · log-loss 0.602
  Error medio del margen: 11.10 pts · del total: 15.06 pts
  La base no tiene líneas de apuestas de la NBA, así que no hay comparación con el mercado.
```
