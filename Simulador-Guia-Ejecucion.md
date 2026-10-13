# Guía Paso a Paso: Iniciar y Ejecutar el Simulador FlowTM

Esta guía proporciona las instrucciones detalladas para poner en marcha el Gemelo Digital **FlowTM** de TransMilenio, tanto a través de su **Centro de Control de Operaciones (OCC)** interactivo a 60 FPS en el navegador web, como mediante sus pipelines de simulación estocástica y optimización por Inteligencia Artificial en consola.

---

## ⚡ 1. Inicio Rápido: Levantar el Simulador Interactivo OCC (Menos de 1 minuto)

La telemetría precalculada de alta resolución y los datos geoespaciales ya vienen listos en el repositorio. Para abrir la interfaz gráfica interactiva:

```bash
# 1. Ubicarse en el directorio del frontend
cd frontend

# 2. Instalar dependencias (solo la primera vez)
bun install
# (o alternativamente si usas npm: npm install)

# 3. Iniciar el servidor local de desarrollo
bun run dev
# (o alternativamente con npm: npm run dev)
```

La terminal mostrará:
```text
  VITE v8.x.x  ready in 270 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Abra su navegador web en:
👉 **[http://localhost:5173/](http://localhost:5173/)**

---

## 🎮 2. ¿Cómo interactuar y operar el Simulador en la Web?

Una vez cargada la interfaz en `http://localhost:5173/`, dispones de las siguientes herramientas de control de tráfico:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   CENTRO DE CONTROL DE OPERACIONES (OCC)               │
├────────────────────────────────────────────────────────────────────────┤
│ [Header] Selector de Rutas (B13..B75) | Split-Screen | Modo Oscuro/Luz │
├────────────────────────────────────────────────────────────────────────┤
│ [Mapa WebGL 60 FPS]                                                   │
│   • 17 Estaciones Troncales con barras de cola de espera Q_s(t)       │
│   • Buses articulados con vectores de rumbo y aros de ocupación (LF)   │
│   • Clic en cualquier bus: Despliega Inspector de Telemetría en Vivo   │
├────────────────────────────────────────────────────────────────────────┤
│ [Barra Inferior]                                                       │
│   [▶ Play / ⏸ Pausa]   Velocidad: [1x] [2x] [5x] [10x] [30x]          │
│   Scrubber Temporal: [ ──────●──────────── ]  06:00:00 → 09:00:00 AM   │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Iniciar el Movimiento de la Flota:**
   * Haz clic en el botón verde **Play (▶)** en la barra inferior. Los buses comenzarán a desplazarse por la calzada exclusiva en sentido Sur $ightarrow$ Norte.
2. **Acelerar la Velocidad de Simulación:**
   * Haz clic en los botones de multiplicador temporal: `1x` (tiempo real), `2x`, `5x`, `10x` o `30x`.
   * *Recomendación:* Usa **`10x` o `30x`** para observar rápidamente cómo rota la flota a lo largo de las 3 horas de la franja pico (06:00 a 09:00 AM).
3. **Navegar en el Tiempo (Scrubber Temporal):**
   * Arrastra la barra deslizante hacia cualquier minuto de la mañana para auditar instantáneamente el estado del sistema en ese momento exacto.
4. **Activar la Comparativa en Pantalla Dividida (Split-Screen):**
   * En la barra superior, haz clic en el botón **Pantalla Dividida (Split)**.
   * El mapa se dividirá en dos visores con cámaras WebGL sincronizadas:
     * **Lado Izquierdo:** Escenario Base (GTFS Vigente con 106 buses físicos).
     * **Lado Derecho:** Escenario Optimizado FlowTM (Agente de IA activo con 96 buses físicos).
   * Al hacer zoom o paneo en un lado, el otro se moverá simultáneamente.
5. **Inspeccionar un Bus en Vivo:**
   * Haz clic sobre cualquier bus en movimiento en el mapa.
   * Se abrirá el **Inspector Vehicular flotante** mostrando en tiempo real:
     * Código de ruta y móvil (ej. `BUS-B13-04`).
     * Velocidad instantánea en km/h.
     * Pasajeros a bordo y porcentaje de ocupación nominal.
     * Retardo en andén (*dwell time* según la fórmula TCQSM).
     * Alerta preventiva de proximidad (*bus bunching*).
6. **Consultar la Pestaña de Analítica y KPIs:**
   * En la esquina superior derecha del menú, haz clic en **Analítica y KPIs**.
   * Podrás recorrer la explicación pedagógica en 4 fases, ver las tablas comparativas de ahorro de flota y **descargar directamente el archivo oficial `frequencies.txt`** generado por el optimizador.

---

## ⚙️ 3. Ejecutar la Simulación Físico-Estocástica por Consola (Backend con `uv`)

Si deseas regenerar los datos, ejecutar nuevas simulaciones estocásticas con SimPy o recalibrar la IA desde la terminal:

### Paso 1: Simulación del Escenario Base (GTFS Vigente)
Ejecuta la simulación física de 3 horas continuas bajo las frecuencias actuales (consumo de 106 buses físicos):

```bash
uv run python scripts/02_correr_simulador_base.py
```
* **Qué hace:** Simula el proceso de llegadas de Poisson NHPP en las 17 estaciones, la acumulación de colas y el abordaje de pasajeros en las 6 rutas.
* **Salida:** Imprime en consola las métricas de espera y ocupación base, y genera el archivo de telemetría continua en `data/scenarios/piloto/telemetria_base/`.

### Paso 2: Optimización Heurística con el Agente de IA
Ejecuta el algoritmo de Recocido Simulado para buscar la mejor asignación de frecuencias respetando la cota máxima de 106 buses:

```bash
uv run python scripts/03_optimizar_frecuencias.py
```
* **Qué hace:** Evalúa iterativamente el espacio de frecuencias $\mathbb{R}^6$ mediante la función de utilidad multi-criterio $U(S)$, reduciendo la flota requerida a 96 buses físicos (-10 buses liberados).
* **Salida:** Genera el log de optimización, el archivo `frequencies.txt` y la telemetría optimizada en `data/scenarios/piloto/telemetria_opt/`.

### Paso 3: Empaquetar y Exportar la Telemetría al Frontend
Transfiere y normaliza los resultados para que el visor web cargue las nuevas trayectorias:

```bash
uv run python scripts/export_frontend_data.py
```
* **Salida:** Actualiza los archivos JSON en `frontend/public/data/` (`bus_trajectories.json`, `station_queues.json`, `summary.json`, etc.).

---

## 🧪 4. Ejecución de la Suite de Pruebas Automatizadas

Para validar que todos los modelos físicos, ecuaciones matemáticas y restricciones de flota funcionen correctamente:

```bash
uv run pytest tests -v
```

Resultado esperado (10/10 pruebas pasando):
```text
tests/test_corridor_simulation.py::test_dwell_time_bounds PASSED         [ 10%]
tests/test_corridor_simulation.py::test_station_queue_and_boarding PASSED [ 20%]
tests/test_corridor_simulation.py::test_schedule_state_neighbor_generation PASSED [ 30%]
tests/test_corridor_simulation.py::test_corridor_simulation_6_routes PASSED [ 40%]
tests/test_occ_dashboard.py::test_aggregate_station_incidents PASSED     [ 50%]
tests/test_occ_dashboard.py::test_aggregate_bus_incidents PASSED         [ 60%]
tests/test_optimization_agent.py::test_schedule_state_fleet_constraint PASSED [ 70%]
tests/test_optimization_agent.py::test_neighbor_preserves_fleet_feasibility PASSED [ 80%]
tests/test_optimization_agent.py::test_multicriteria_utility_function PASSED [ 90%]
tests/test_optimization_agent.py::test_gtfs_exporter PASSED              [100%]

============================== 10 passed in 0.47s ==============================
```

---

## 📋 5. Requisitos del Sistema

* **Python:** 3.12+ gestionado con [`uv`](https://docs.astral.sh/uv/).
* **JavaScript / Node:** [`Bun`](https://bun.sh/) 1.1+ (o Node.js 20+ con `npm`).
* **Sistema Operativo:** Linux (Ubuntu / Debian) o Windows 10/11 con WSL2.
* **Memoria RAM:** 4 GB mínimo (8 GB recomendado).
