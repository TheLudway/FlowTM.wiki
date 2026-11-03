# 03. Agente Racional IA y Optimización Heurística

El componente de decisión de **FlowTM** es un **agente racional basado en utilidad** (Russell & Norvig) que busca los intervalos de despacho de 6 servicios troncales durante el pico de la mañana, sin usar más buses de los que la operación actual asigna a esas rutas.

Todo lo que el agente percibe y controla sale de datos abiertos: el escenario se construye con el GTFS oficial (27/07/2026) y el recaudo limpio (ver [Información General](Info-General)).

---

## 1. Formulación PEAS

```
┌────────────────────────────────────────────────────────────────────────┐
│                        AGENTE RACIONAL FLOWTM                          │
│                                                                        │
│   SENSORES                         ACTUADORES                          │
│   ┌──────────────────────────┐     ┌──────────────────────────────┐    │
│   │ • Espera por pasajero    │     │ • Vector h ∈ [2, 15]⁶ (min)  │    │
│   │ • Colas Q_s(t)           │     │ • frequencies.txt (GTFS)     │    │
│   │ • Ocupación por parada   │     └──────────────────────────────┘    │
│   │ • Retrasos de despacho   │                     ▲                   │
│   │ • Flota física usada     │                     │                   │
│   └────────────┬─────────────┘                     │                   │
│                ▼                                   │                   │
│   ┌────────────────────────────────────────────────┴───────────────┐   │
│   │ Máx E[U(S)] sobre 5 semillas (recocido simulado calibrado)     │   │
│   │ U(S) = -[0.40·W + 0.30·(10·f95)^1.5 + 0.15·Q/1000 + 0.15·B/Bmax]│   │
│   │ Sujeto a: B_total(h) ≤ B_max = 244 buses                       │   │
│   └────────────────────────────────────────────────────────────────┘   │
│                                                                        │
│   ENTORNO: Portal Norte → Marly, sentido sur, 19 estaciones, 18 rutas  │
└────────────────────────────────────────────────────────────────────────┘
```

| Dimensión | Especificación |
| :--- | :--- |
| **P - Rendimiento** | Utilidad multicriterio $U(S) \le 0$ (costo negativo), evaluada como **valor esperado** sobre varias semillas de simulación. |
| **E - Entorno** | Corredor Portal Norte → Marly (sentido sur, 06:00–09:00): 19 estaciones operativas, 18 servicios troncales del GTFS (6 optimizables + 12 de fondo con frecuencia GTFS), demanda Poisson no homogénea calibrada con validaciones. **Estocástico, parcialmente observable, dinámico y continuo.** |
| **A - Actuadores** | Intervalos $\mathbf{h} = (h_{H13}, h_{H75}, h_{K23}, h_{J74}, h_{H27}, h_{L18}) \in [2, 15]^6$ minutos, exportados a `frequencies.txt` (GTFS). Las 6 rutas son las contrapartes hacia el sur de B13…B75. |
| **S - Sensores** | `SimulationCollector`: espera de cada pasajero (abordaje − llegada), colas por estación, ocupación por parada, retrasos de despacho por falta de bus en cabecera y flota física usada. |

---

## 2. Función de Utilidad $U(S)$

Implementada en `src/flowtm/optimization/utility.py`:

$$U(S) = -\Big[\, w_1 \cdot \bar{W} \;+\; w_2 \cdot \big(10 \cdot f_{95}\big)^{1.5} \;+\; w_3 \cdot \frac{Q_{\text{rem}}}{1000} \;+\; w_4 \cdot \frac{B_{\text{total}}}{B_{\max}} \;+\; \Phi(B_{\text{total}}) \,\Big]$$

| Peso | Término | Significado |
| :---: | :--- | :--- |
| $w_1 = 0.40$ | $\bar{W}$ | Espera media en andén (min), medida pasajero por pasajero. |
| $w_2 = 0.30$ | $(10 \cdot f_{95})^{1.5}$ | $f_{95}$: fracción de llegadas de bus con ocupación ≥ 95%. |
| $w_3 = 0.15$ | $Q_{\text{rem}} / 1000$ | Pasajeros en andén al corte de las 09:00. |
| $w_4 = 0.15$ | $B_{\text{total}} / B_{\max}$ | Flota física consumida. |

$\Phi(B) = 50 \cdot \max(0, B - B_{\max})^2$ se conserva como salvaguarda, pero la cota se cumple **por construcción** (sección 4). Los pesos se pueden modificar en el **Laboratorio IA** del OCC.

**Utilidad esperada.** El simulador es estocástico: evaluar cada horario con una sola corrida premia horarios "con suerte" en esa semilla. El agente maximiza $\mathbb{E}[U(S)]$ estimada con 5 semillas de entrenamiento (1001–1005), usando las **mismas semillas para todos los candidatos** (números aleatorios comunes), lo que reduce la varianza de la comparación entre dos horarios. Las semillas se simulan en paralelo (`ScheduleEvaluator`).

---

## 3. Cota de Flota Física (sin CAPEX)

Para cada ruta, la flota necesaria por sentido sigue la ley de Little (vehículos en servicio + en regulación):

$$B_r(h_r) = \left\lceil \frac{T_r^{\text{ida}} + L}{h_r} \right\rceil + \left\lceil \frac{T_r^{\text{regreso}} + L}{h_r^{\text{regreso}}} \right\rceil$$

* $T_r^{\text{ida}}$, $T_r^{\text{regreso}}$: duración mediana de los viajes del pico AM en el GTFS (ruta completa, no solo el corredor).
* $h_r^{\text{regreso}}$: frecuencia GTFS del servicio de regreso (B13 para H13, etc.), que el agente no modifica.
* $L = 5$ min de regulación por cabecera.

$$B_{\max} = \sum_r B_r(h_r^{\text{GTFS}}) = 244 \text{ buses}$$

**Validación independiente en el GTFS:** contando minuto a minuto los viajes de las 6 rutas y sus regresos, hay **243 buses en viaje en el instante pico** (+ ~13 en regulación) y 216 en promedio entre 06:00 y 09:00. El simulador usa la misma regla para su flota física: cada ruta opera con esos buses en circuito cerrado, y si un bus no ha regresado a cabecera, la salida se retrasa.

---

## 4. Algoritmos de Búsqueda (`src/flowtm/optimization/search.py`)

Los tres comparten interfaz, presupuesto (número de horarios **distintos** evaluados) y formato de historial.

### 4.1. Vecindario (factible por construcción)
* **Intercambio:** una ruta gana frecuencia (−0.5 min) y otra la pierde (+0.5 min).
* **Ruta única:** una ruta cambia ±0.5 min, lo que permite liberar o usar flota.
* Se prueban hasta 10 perturbaciones y solo se devuelve una que cumpla $B_{\text{total}} \le B_{\max}$; si no hay ninguna, el estado no cambia.

### 4.2. Recocido simulado calibrado
* **Temperatura inicial (regla de Kirkpatrick):** se evalúan 6 vecinos del horario inicial y $T_0 = -\overline{|\Delta U_{\text{empeora}}|} / \ln(0.8)$, de modo que un empeoramiento típico se acepta con probabilidad 0.8. En el escenario real, $T_0 \approx 0.13$.
* **Enfriamiento geométrico** hasta $T = 0.01\,T_0$ al agotar el presupuesto.
* **Metropolis:** se acepta si $\Delta U > 0$, o con probabilidad $e^{\Delta U / T}$.

> [!IMPORTANT]
> Versiones anteriores usaban $T_0 = 75$ fijo. Como las diferencias de utilidad entre vecinos son del orden de 0.05, eso aceptaba el **99.9%** de los empeoramientos: el "recocido" era una caminata aleatoria. La calibración corrige ese error de escala.

### 4.3. Referencias de comparación
* **Búsqueda aleatoria:** horarios uniformes en $[2, 15]^6$ (rejilla de 0.5 min) que cumplen la cota.
* **Hill climbing:** solo acepta mejoras (primera mejora estocástica).

---

## 5. Resultados (`scripts/03_optimizar_frecuencias.py`)

Recocido simulado con 150 horarios × 5 semillas (~80 s). El mejor horario se valida con **30 semillas nuevas** (42–71) que la búsqueda nunca vio: diferencia pareada frente a la operación actual con IC 95%.

| Ruta | Intervalo GTFS | Intervalo del agente |
| :---: | :---: | :---: |
| H13 | 3.27 min | 3.27 min |
| H75 | 3.75 min | **4.25 min** |
| K23 | 4.50 min | **7.50 min** |
| J74 | 5.00 min | **3.50 min** |
| H27 | 5.45 min | **3.95 min** |
| L18 | 6.00 min | **7.00 min** |

| Indicador (30 semillas nuevas) | Operación actual | Agente | Diferencia (IC 95%) | Veredicto |
| :--- | :---: | :---: | :---: | :---: |
| Utilidad $U(S)$ | −2.0243 | −2.0063 | +0.0180 [+0.0036, +0.0324] | ✅ mejora |
| Buses con sobrecupo ≥ 95% | 8.10% | 7.52% | −7.1% | ✅ mejora |
| Espera media | 3.506 min | 3.517 min | +0.31% [+0.004, +0.018 min] | ⚠️ empeora levemente |
| Pasajeros varados (09:00) | 1,685 | 1,694 | +0.6% | no significativo |
| Transportados | 54,122 | 54,112 | −0.02% | no significativo |
| Flota | 244 | 243 | −1 bus | ✅ |

**Interpretación.** El agente reasigna frecuencia de K23 y L18 (rutas poco cargadas) hacia J74 y H27, reduce el hacinamiento un 7% y libera un bus, a cambio de ~0.7 s más de espera media. Con los pesos del Avance II el compromiso mejora $U(S)$ de forma significativa. La meta de reducir la espera ≥ 15% **no es alcanzable** redistribuyendo la flota actual de estas 6 rutas: la espera está dominada por las estaciones que solo atienden servicios corrientes.

---

## 6. Experimento: ¿el recocido simulado supera a agentes más simples? (`scripts/05_comparar_algoritmos.py`)

Mismo presupuesto (100 horarios × 5 semillas), 3 corridas por algoritmo (semillas de búsqueda 1–3), validación con 30 semillas nuevas.

| Algoritmo | ΔU validación: media [mín, máx] | Mejoras significativas | Espera | Sobrecupo |
| :--- | :---: | :---: | :---: | :---: |
| Búsqueda aleatoria | +0.0000 [+0.0000, +0.0000] | 0/3 | 0% | 0% |
| Hill climbing | +0.0001 [−0.0051, +0.0106] | 0/3 | +0.24% | −1.1% |
| **Recocido simulado** | **+0.0179 [+0.0133, +0.0214]** | **3/3** | −0.14% | **−5.3%** |

* **Búsqueda aleatoria:** ningún horario aleatorio supera al diseñado por TransMilenio; el espacio es grande y las buenas soluciones están cerca de la operación actual.
* **Hill climbing:** se estanca en óptimos locales; dos de sus corridas convergieron al mismo horario, peor fuera de muestra.
* **Recocido simulado:** al aceptar empeoramientos controlados por la temperatura escapa de esos óptimos y mejora en las 3 corridas.

---

## 7. Robustez (`scripts/04_validar_robustez.py`)

Monte Carlo con 30 semillas (42–71) del horario guardado en `ai_optimization_log.json` frente a la operación actual: diferencia pareada de la espera media, IC 95% y número de semillas en que mejora. Es la misma validación que el script 03 reporta para la utilidad y cada término.

---

## 8. Interacción: Laboratorio IA

La API (`uv run uvicorn flowtm.api.app:app --port 8000`) expone el agente al OCC. En la pestaña **Laboratorio IA** el usuario elige el algoritmo, el presupuesto, las semillas, el paso, la cota de flota y los pesos de $U(S)$. La convergencia se transmite en vivo (eventos SSE por iteración), el resultado se valida con 10 semillas nuevas y el horario encontrado se puede cargar en el mapa comparativo.
