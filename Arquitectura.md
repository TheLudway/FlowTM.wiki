# Arquitectura de Software y Patrones de Diseño de FlowTM

FlowTM implementa una combinación de **Clean Architecture (Arquitectura Hexagonal / Puertos y Adaptadores)** y un motor analítico in-memory de alto rendimiento basado en **Polars** y **SimPy** sobre Python 3.12+.

---

## 1. Estilo Arquitectónico Global

El sistema se estructura en capas desacopladas con dependencias unidireccionales:

```
┌─────────────────────────────────────────────────────────────┐
│           PRESENTATION (Streamlit / OCC Dashboard)          │
└──────────────────────────────┬──────────────────────────────┘
                               │ consume
┌──────────────────────────────▼──────────────────────────────┐
│           OPTIMIZATION (Simulated Annealing / Utility)      │
└──────────────────────────────┬──────────────────────────────┘
                               │ evalúa
┌──────────────────────────────▼──────────────────────────────┐
│           SIMULATION (CorridorSimulator / SimPy Engine)     │
└──────────────────────────────┬──────────────────────────────┘
                               │ opera sobre
┌──────────────────────────────▼──────────────────────────────┐
│           DOMAIN (Passenger, Station, Bus, ScheduleState)   │
└──────────────────────────────┬──────────────────────────────┘
                               │ alimentado por
┌──────────────────────────────▼──────────────────────────────┐
│           INFRASTRUCTURE (ParquetDataRepository / Polars)   │
└─────────────────────────────────────────────────────────────┘
```

### Regla de Oro del Dominio
El paquete `flowtm.domain` contiene modelos puros de negocio (dataclasses inmutables) con **cero dependencias externas de frameworks o librerías gráficas**. Si en el futuro se migra la interfaz gráfica a React o Mapbox (Issue #19), el dominio y el motor de simulación permanecen 100% inalterados.

---

## 2. Árbol de Módulos del Núcleo (`src/flowtm/`)

```text
src/flowtm/
├── domain/                          # Entidades de dominio puras
│   ├── models.py                    # Passenger, Station, Bus, SimulationResult
│   └── state.py                     # ScheduleState (Vector H de frecuencias)
├── simulation/                      # Motor estocástico por eventos discretos
│   ├── engine.py                    # CorridorSimulator (Orquestador SimPy)
│   ├── collector.py                 # SimulationCollector (Patrón Observer)
│   └── dwell_time.py                # Modelo dinámico de dwell time
├── optimization/                    # Inteligencia Artificial y Optimización
│   ├── simulated_annealing.py       # SimulatedAnnealingOptimizer (Metrópolis)
│   └── utility.py                   # UtilityCalculator (Función multicriterio)
├── infrastructure/                  # Persistencia y acceso a datos
│   └── repositories/
│       └── data_repository.py       # DataRepository / ParquetDataRepository
└── presentation/                    # Interfaces de usuario
    └── dashboard/
        └── app.py                   # OCC Dashboard en tiempo de simulación
```

---

## 3. Patrones de Diseño Implementados

### A. Repository Pattern (Patrón Repositorio)
* **Ubicación:** `src/flowtm/infrastructure/repositories/data_repository.py`.
* **Propósito:** Abstrae la lectura física de archivos Parquet comprimidos con Zstandard (ZSTD).
* **Beneficio:** Ni el simulador ni la interfaz interactúan con rutas de archivos directas; consumen la interfaz abstracta `DataRepository`.

### B. Observer Pattern (Patrón Observador)
* **Ubicación:** `src/flowtm/simulation/collector.py` (`SimulationCollector`).
* **Propósito:** Registrar telemetría paso a paso (posiciones geodésicas de buses, ocupación porcentual y colas de andenes).
* **Beneficio:** Desacopla la recolección de métricas de la física de simulación, permitiendo exportar telemetría a disco sin degradar el rendimiento computacional.

### C. State Pattern & Inmutabilidad
* **Ubicación:** `src/flowtm/domain/state.py` (`ScheduleState`).
* **Propósito:** Representar el vector de frecuencias de despacho de las 6 rutas:
  $$H = \{h_{B13}, h_{B18}, h_{B23}, h_{B27}, h_{B74}, h_{B75}\}$$
* **Beneficio:** Las transiciones de estado en el optimizador operan sobre estados clonados e inmutables, garantizando la idempotencia del proceso estocástico.

### D. Resource Pooling (Gestión Concurrente de Bahías)
* **Ubicación:** Bahías físicas de parada modeladas con `simpy.Resource(env, capacity=2)` en cada estación.
* **Propósito:** Reproducir fielmente la capacidad física de las estaciones de TransMilenio (máximo 2 buses articulados en plataforma simultáneamente).
* **Beneficio:** Modela fenómenos reales de congestión y colas de buses en fila india (*Bus Bunching*).
