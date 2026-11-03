# Empezar a desarrollar en FlowTM

Esta guía resume los pasos necesarios para configurar el entorno de trabajo, sincronizar dependencias y ejecutar tanto el simulador como el Centro de Control de Operaciones.

---

## 1. Configuración del Proyecto y Prerrequisitos

Tener instalado en el sistema:
- [uv](https://docs.astral.sh/uv/): Gestor ultrarrápido de paquetes y entornos de Python 3.12.
- [WSL](https://github.com/microsoft/WSL): Entorno Linux en Windows (Ubuntu 22.04 / 24.04 recomendado).
- [Git](https://git-scm.com/): Control de versiones.
- [Bun](https://bun.sh/) o [Node.js](https://nodejs.org/): Entorno de ejecución para la interfaz web.
- [7-Zip](https://7-zip.org/): Para descomprimir datos brutos si es necesario.

### Sincronizar paquetes de Python con `uv`
Desde la raíz del repositorio:
```bash
uv sync
```
Esto creará el entorno virtual `.venv` e instalará todas las librerías requeridas (SimPy, Polars, etc.).

---

## 🚀 2. Iniciar el Simulador y Centro de Control (OCC)

Para arrancar el Centro de Control de Operaciones interactivo a 60 FPS:

```bash
# Entrar a la carpeta frontend
cd frontend

# Instalar dependencias (solo primera vez)
bun install
# (o con npm: npm install)

# Iniciar servidor local
bun run dev
# (o con npm: npm run dev)
```

Abre tu navegador en:
👉 **[http://localhost:5173/](http://localhost:5173/)**

* **Controles:** Dale clic a **Play (▶)** para iniciar el avance de buses, ajusta la velocidad entre `1x` y `30x`, activa el modo **Pantalla Dividida (Split)** para comparar el escenario base vs optimizado, o haz clic en cualquier bus para abrir el inspector de telemetría en vivo.

Para ver la guía completa de interacción con el visor web, consulta:
👉 [**Guía Paso a Paso para Iniciar el Simulador**](Simulador-Guia-Ejecucion)

---

## ⚙️ 3. Ejecutar Simulaciones y Agente de IA por Consola

Si deseas correr el motor físico estocástico o el optimizador de frecuencias desde la terminal:

```bash
# 1. Simulación de la operación actual (frecuencias GTFS, 3 horas)
uv run python scripts/02_correr_simulador_base.py

# 2. Agente racional (recocido simulado) + validación fuera de muestra
uv run python scripts/03_optimizar_frecuencias.py

# 3. Exportar resultados al visor web
uv run python scripts/export_frontend_data.py

# 4. Correr la batería de pruebas unitarias
uv run pytest tests -v
```

---

## 📦 4. Descomprimir datos históricos (Opcional)

Si necesitas reprocesar los archivos brutos de validaciones en `data/raw/`:
```bash
for f in **/*.7z; do
  7z x $f
done
```

---

## 🔒 5. Conexión VPN al Servidor de Datos

Descargar el cliente de OpenVPN ([link aquí](https://openvpn.net/connect-docs/connect-for-windows.html#alternative-installation-methods-56623)).

1. Al iniciar la app, seleccionar "Upload File".
2. Importar el archivo `.ovpn` suministrado por Ludwig.
3. Presionar "Connect" e ingresar las credenciales suministradas por el equipo.
