# Arquitectura de Software y Patrones de Diseño de FlowTM

FlowTM implementa una combinación de **Clean Architecture (Arquitectura Hexagonal / Puertos y Adaptadores)** y un motor analítico in-memory de alto rendimiento basado en **Polars** y **SimPy** sobre Python 3.12+, acoplado a un Centro de Control de Operaciones en **React 19** y **MapLibre GL**.

---

## 1. Estilo Arquitectónico Global

El sistema se estructura en capas desacopladas con dependencias unidireccionales:

```
┌─────────────────────────────────────────────────────────────┐
│           PRESENTATION (Frontend React 19 / MapLibre GL)    │
└──────────────────────────────┬──────────────────────────────┘
                               │ consume contratos JSON / GTFS
┌──────────────────────────────▼──────────────────────────────┐
│           OPTIMIZATION (Simulated Annealing / Utility U(S)) │
└──────────────────────────────┬──────────────────────────────┘
                               │ orquesta y evalúa
┌──────────────────────────────▼──────────────────────────────┐
│           SIMULATION (CorridorSimulator / SimPy Engine)     │
└──────────────────────────────┬──────────────────────────────┘
                               │ opera sobre
┌──────────────────────────────▼──────────────────────────────┐
│           DOMAIN (Passenger, Station, Bus, ScheduleState)   │
└──────────────────────────────┬──────────────────────────────┘
                               │ alimentado por
┌──────────────────────────────▼──────────────────────────────┐
│           INFRASTRUCTURE (GTFS Exporter / Parquet / Polars)  │
└─────────────────────────────────────────────────────────────┘
```

### Regla de Oro del Dominio
El paquete `flowtm.domain` contiene modelos puros de negocio (dataclasses inmutables) con **cero dependencias externas de frameworks web o librerías gráficas**. Esta regla de oro de Clean Architecture garantizó que la migración del frontend hacia React 19 y MapLibre GL no requiriera modificar una sola línea del núcleo computacional de simulación ni del optimizador.

---

## 2. Árbol de Módulos del Núcleo (`src/flowtm/`)

```text
src/flowtm/
├── domain/
│   ├── models.py                    # Passenger, Station, Bus, SimulationResult
│   └── state.py                     # ScheduleState: flota por sentido, vecindario
├── simulation/
│   ├── scenario.py                  # CorridorScenario (servicios, cota, demanda)
│   ├── engine.py                    # CorridorSimulator (SimPy, flota física)
│   ├── collector.py                 # SimulationCollector (Patrón Observer)
│   └── dwell_time.py                # Tiempo de parada TCQSM
├── optimization/
│   ├── utility.py                   # UtilityCalculator U(S)
│   ├── evaluator.py                 # Utilidad esperada multi-semilla, validación
│   ├── search.py                    # Aleatoria, hill climbing, recocido simulado
│   └── simulated_annealing.py       # SimulatedAnnealingOptimizer (wrapper)
├── infrastructure/
│   ├── gtfs_corridor.py             # Oferta del corredor desde el GTFS
│   ├── gtfs_exporter.py             # frequencies.txt
│   └── frontend_payload.py          # Contratos JSON del OCC
└── api/
    └── app.py                       # FastAPI + SSE (Laboratorio IA)
```

---

## 3. Patrones de Diseño Implementados

### B. Observer Pattern (Patrón Observador)
* **Ubicación:** `src/flowtm/simulation/collector.py` (`SimulationCollector`).
* **Propósito:** Registrar telemetría paso a paso (posiciones geodésicas de buses, ocupación porcentual y colas de andenes).
* **Beneficio:** Desacopla la recolección de métricas de la física de simulación, permitiendo exportar telemetría a disco sin degradar el rendimiento computacional.

### C. State Pattern & Inmutabilidad
* **Ubicación:** `src/flowtm/domain/state.py` (`ScheduleState`).
* **Propósito:** Representar el vector de frecuencias de despacho de las 6 rutas:
  $$H = \{h_{B13}, h_{B18}, h_{B23}, h_{B27}, h_{B74}, h_{B75}\}$$
* **Beneficio:** Las transiciones de estado en el optimizador operan sobre estados clonados e inmutables, garantizando la idempotencia del proceso estocástico.

### D. Strategy Pattern (Patrón Estrategia)
* **Ubicación:** `src/flowtm/optimization/` y `src/flowtm/simulation/engine.py`.
* **Propósito:** Intercambiar de forma transparente la política de despacho evaluada: despacho estático (GTFS vigente) o despacho adaptativo guiado por el vector óptimo $\mathbf{h}^*$ del agente.

### E. Resource Pooling (Gestión Concurrente de Bahías)
* **Ubicación:** Bahías físicas por estación (`simpy.Resource`) con la capacidad de vagones de la infraestructura troncal oficial; la flota física de cada ruta es un `simpy.Store` de vehículos en circuito cerrado.
* **Propósito:** Reproducir fielmente la capacidad física de las estaciones de TransMilenio (máximo 2 buses articulados en plataforma simultáneamente).
* **Beneficio:** Modela fenómenos reales de congestión y colas de buses en fila india (*Bus Bunching*).

---

## 4. Evolución del Frontend: Migración a React 19 y MapLibre GL (Resolución Issue #19)

Siguiendo la hoja de ruta del proyecto (Issue #19: *"Migración de interfaz gráfica hacia stack web moderno React/Mapbox"*), la capa de presentación evolucionó de una app en Streamlit hacia un **Centro de Control de Operaciones (OCC)** completo en React 19 + MapLibre GL:

* **Rendimiento Gráfico:** 60 FPS sostenidos renderizando shaders WebGL vectoriales frente a los re-renders pesados de Streamlit.
* **Telemetría Bidireccional:** Visualización en pantalla dividida (*Split-Screen*) sincronizada espacial y temporalmente.
* **Desacoplamiento:** El mapa y la analítica consumen JSON estáticos en `frontend/public/data/` (generados por `scripts/export_frontend_data.py`); el Laboratorio IA usa la API (`/api/*`, proxy de Vite) para ejecutar el agente en vivo. Ambos usan los mismos contratos (`frontend_payload.py`).
* **Retiro del prototipo Streamlit:** El dashboard legacy (`presentation/dashboard/app.py`) y su repositorio pandas (`ParquetDataRepository`) se eliminaron; el OCC React es la única capa de presentación.
