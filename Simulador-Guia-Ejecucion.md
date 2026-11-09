# Guía Paso a Paso: Iniciar y Ejecutar el Simulador FlowTM

Esta guía proporciona las instrucciones detalladas para poner en marcha el Gemelo Digital **FlowTM** de TransMilenio, tanto a través de su **Centro de Control de Operaciones (OCC)** interactivo a 60 FPS en el navegador web, como mediante sus pipelines de simulación estocástica y optimización por Inteligencia Artificial en consola.

---

## ⚡ 1. Inicio Rápido: Levantar el Simulador Interactivo OCC (Menos de 1 minuto)

La telemetría precalculada de alta resolución y los datos geoespaciales ya vienen listos en el repositorio. Para abrir la interfaz gráfica interactiva:

```bash
# Desde la raíz del repositorio, ubicarse en el directorio del frontend
cd frontend

# Instalar dependencias (solo la primera vez)
bun install
# (o alternativamente si usas npm: npm install)

# Iniciar el servidor local de desarrollo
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

### Alternativa: ejecutar todo con Docker Compose

Docker Compose ejecuta primero el pipeline reproducible de datos y simulación,
después levanta el backend FastAPI y el frontend React servido por Nginx. No es
necesario instalar Python, `uv` ni Bun en el equipo; solo Docker Engine con
Docker Compose v2. Los archivos fuente deben existir en `data/raw/`; los
directorios `data/raw/` y `data/processed/` se montan desde el host porque
ocupan varios GB y no se incluyen en la imagen. Si los insumos están comprimidos
como `.7z`, Compose los extrae automáticamente en `data/raw/` antes de iniciar
la conversión. Los archivos grandes están excluidos por `.gitignore`, por lo que
deben copiarse al servidor o equipo antes de iniciar:

```bash
# Ejecutar desde la raíz del repositorio FlowTM
docker compose up --build -d

# Confirmar el resultado del pipeline y el estado de los servicios
docker compose ps
docker compose logs -f pipeline
```

El feed GTFS debe quedar en
`data/raw/gtfs/gtfs_20260727/` y contener al menos `agency.txt`,
`calendar.txt`, `routes.txt`, `shapes.txt`, `stop_times.txt`, `stops.txt` y
`trips.txt`. Puede estar inicialmente dentro de un `.7z`; Compose lo extrae
junto al archivo. Compruebe la entrada antes de arrancar:

```bash
find data/raw -maxdepth 5 -type f \( -name 'agency.txt' -o -name 'routes.txt' \) -print
```

El servicio `pipeline` ejecuta, en este orden:

1. Los notebooks Marimo de conversión de datos, limpieza GTFS, limpieza de
   salidas troncales y limpieza de validación troncal.
2. `scripts/01_preparar_escenario.py`.
3. `scripts/02_correr_simulador_base.py`.
4. `scripts/03_optimizar_frecuencias.py`.
5. `scripts/export_frontend_data.py`.

Así se regeneran `data/scenarios/piloto/telemetria_*` y los recursos
`frontend/public/data/bus_trajectories*.json` que utiliza el mapa. Abra
**[http://localhost:8080/](http://localhost:8080/)** cuando `pipeline` haya
terminado correctamente y `backend` esté saludable. La API del agente
queda disponible bajo el mismo origen, por ejemplo:
`http://localhost:8080/api/escenario`. El frontend espera automáticamente a que
el backend pase su comprobación de salud antes de iniciar.

El resultado esperado en `docker compose ps -a` es `pipeline Exited (0)`,
`backend Up (healthy)` y `frontend Up`. Para validar el despliegue:

```bash
curl --fail http://localhost:8080/healthz
curl --fail http://localhost:8080/api/escenario
```

Para revisar el arranque y las solicitudes:

```bash
docker compose logs -f
```

El puerto público predeterminado es `8080`; para cambiarlo:

```bash
FLOWTM_PORT=9000 docker compose up --build -d
```

Para detener y eliminar los contenedores y la red:

```bash
docker compose down
```

Para repetir el proceso después de actualizar el código o cambiar los
archivos `.7z`:

```bash
docker compose down
docker compose up --build --force-recreate -d
docker compose logs -f pipeline
```

No use `docker compose down -v` salvo que también quiera borrar los volúmenes
nombrados de Compose. Si el pipeline falla con
`FileNotFoundError: .../data/processed/gtfs/gtfs_20260727/agency.parquet`,
revise que la extracción haya creado
`data/raw/gtfs/gtfs_20260727/agency.txt` y vuelva a ejecutar con `--build`.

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
│   • Estaciones Troncales con barras de cola de espera Q_s(t)            │
│   • Buses articulados con vectores de rumbo y aros de ocupación (LF)   │
│   • Clic en cualquier bus: Despliega Inspector de Telemetría en Vivo   │
├────────────────────────────────────────────────────────────────────────┤
│ [Barra Inferior]                                                       │
│   [▶ Play / ⏸ Pausa]   Velocidad: [1x] [2x] [5x] [10x] [30x]          │
│   Scrubber Temporal: [ ──────●──────────── ]  06:00:00 → 09:00:00 AM   │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Iniciar el Movimiento de la Flota:**
   * Haz clic en el botón verde **Play (▶)** en la barra inferior. Los buses comenzarán a desplazarse por la calzada exclusiva en sentido Sur $\rightarrow$ Norte.
2. **Acelerar la Velocidad de Simulación:**
   * Haz clic en los botones de multiplicador temporal: `1x` (tiempo real), `2x`, `5x`, `10x` o `30x`.
   * *Recomendación:* Usa **`10x` o `30x`** para observar rápidamente cómo rota la flota a lo largo de las 3 horas de la franja pico (06:00 a 09:00 AM).
3. **Navegar en el Tiempo (Scrubber Temporal):**
   * Arrastra la barra deslizante hacia cualquier minuto de la mañana para auditar instantáneamente el estado del sistema en ese momento exacto.
4. **Activar la Comparativa en Pantalla Dividida (Split-Screen):**
   * En la barra superior, haz clic en el botón **Pantalla Dividida (Split)**.
   * El mapa se dividirá en dos visores con cámaras WebGL sincronizadas:
     * **Lado Izquierdo:** Operación actual (frecuencias GTFS, 244 buses en las rutas optimizables).
     * **Lado Derecho:** Horario del agente FlowTM (o el último resultado cargado desde el Laboratorio IA).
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

## 🧠 3. Laboratorio IA (agente en vivo)

El laboratorio necesita la API del agente en otra terminal:

```bash
uv run uvicorn flowtm.api.app:app --port 8000
```

En la pestaña **Laboratorio IA** del OCC:
1. Elija el algoritmo (recocido simulado, hill climbing o búsqueda aleatoria), el presupuesto de horarios, las semillas por evaluación, el paso y la cota de flota $B_{\max}$.
2. Ajuste los pesos de $U(S)$ (espera, sobrecupo, varados, flota).
3. Pulse **Ejecutar agente**: la convergencia y los intervalos por ruta se actualizan con cada iteración.
4. Revise la validación con 10 semillas nuevas (verde/rojo = diferencia significativa) y pulse **Ver en el mapa comparativo** para reproducir el horario encontrado frente a la operación actual.

---

## ⚙️ 4. Pipeline por Consola (`uv`)

```bash
# 1. Escenario desde el GTFS y el recaudo limpio (topología, servicios, demanda, cota de flota)
uv run python scripts/01_preparar_escenario.py

# 2. Operación actual (frecuencias GTFS)
uv run python scripts/02_correr_simulador_base.py

# 3. Agente: recocido simulado (150 horarios x 5 semillas) + validación con 30 semillas nuevas (~80 s)
uv run python scripts/03_optimizar_frecuencias.py

# 4. Exportar telemetría y resultados a frontend/public/data
uv run python scripts/export_frontend_data.py

# Opcional: Monte Carlo del horario y experimento de algoritmos (~10 min)
uv run python scripts/04_validar_robustez.py
uv run python scripts/05_comparar_algoritmos.py
```

* **01** escribe en `data/scenarios/piloto/` las estaciones, la demanda, los pesos de destino, los 18 servicios del corredor y `escenario.json` (metadatos, supuestos y validación de la flota).
* **03** escribe `telemetria_opt/ai_optimization_log.json` (configuración, historial, validación fuera de muestra) y `frequencies.txt`.
* **05** escribe `comparacion_algoritmos.json`, que la vista de Analítica muestra.

---

## 🧪 5. Pruebas Automatizadas

```bash
uv run pytest tests -q
```

La suite (42 pruebas) cubre la extracción del GTFS con un feed sintético, el motor (flota física, expresos, reproducibilidad), el evaluador multi-semilla, los tres algoritmos, la validación fuera de muestra y la API con eventos en vivo. Usa un escenario sintético, así que no depende de los datos locales.

---

## 📋 6. Requisitos del Sistema

* **Python:** 3.12+ gestionado con [`uv`](https://docs.astral.sh/uv/).
* **JavaScript / Node:** [`Bun`](https://bun.sh/) 1.1+ (o Node.js 20+ con `npm`).
* **Sistema Operativo:** Linux (Ubuntu / Debian) o Windows 10/11 con WSL2.
* **Memoria RAM:** 4 GB mínimo (8 GB recomendado).
* **Docker (alternativo):** Docker Engine y Docker Compose v2 para ejecutar el
  stack completo sin instalar las dependencias de desarrollo.
