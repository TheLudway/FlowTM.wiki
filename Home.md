# FlowTM Wiki Oficial: Gemelo Digital y Centro de Control (OCC)

Bienvenido a la **Wiki Oficial de FlowTM** (*Flow TransMilenio*), un Gemelo Digital físico-estocástico por eventos discretos (DES) con inteligencia artificial y optimización heurística para el sistema de transporte masivo BRT de Bogotá D.C.

---

## 🧭 Mapa de Navegación de la Wiki

### Proyecto
* [**Información General y Modelado Físico**](Info-General): Los 8 modelos analíticos acoplados en SimPy (Poisson NHPP, colas $Q(t)$, TCQSM dwell time, cinemática Haversine, bunching y ley de flota).
* [**Arquitectura de Software y Patrones de Diseño**](Arquitectura): Clean Architecture Hexagonal, patrones GoF (Observer, Strategy, State), in-memory con Polars/Arrow y desacoplamiento frontend.
* [**Estructura del Repositorio**](Estructura-Repo): Árbol de directorios y organización del código fuente.

### Inteligencia Artificial & Simulación
* [**Agente Racional y Optimización Heurística**](Agente-IA-Optimizacion): Formulación PEAS, utilidad esperada $U(S)$, cota de flota por sentido, recocido simulado calibrado, comparación de algoritmos y validación fuera de muestra.
* [**Centro de Control de Operaciones (OCC)**](Centro-de-Control-OCC): Arquitectura React 19 + MapLibre GL a 60 FPS, tokens de diseño, modo Split-Screen sincronizado, inspector vehicular y analítica pedagógica en 4 fases.
* [**Paso a Paso: Iniciar y Ejecutar el Simulador**](Simulador-Guia-Ejecucion): Guía rápida para levantar el Centro de Control OCC web en 30 segundos, controles de reproducción e instrucciones para correr la simulación en consola con `uv`.

### Desarrollo
* [**Empezar a Desarrollar**](Desarrollo-Empezando): Configuración del entorno de desarrollo local con `uv` y WSL.
* [**Flujo de Trabajo**](Desarrollo-Flujo-De-Trabajo): Guía de convenciones, ramas y buenas prácticas.
* [**Flujo de Trabajo Git**](Desarrollo-Git): Protocolo de ramas y commits.
* [**Pull Requests**](Desarrollo-Pull-Requests): Lineamientos de integración y revisión de código.

### Datos (Data Engineering)
* [**Resumen Data**](Data-Resumen): Ingesta, tipado y estandarización de 44.9M de validaciones *tullave* y datos GTFS.
* [**Data Pipeline**](Data-Pipeline): Pipeline ETL con Polars y Apache Arrow hacia Parquets ZSTD.
* [**Validación de Datos**](Data-Validacion): Auditoría de calidad de datos, nulos e inconsistencias temporales.

### DevOps & Despliegue
* [**Configuración**](DevOps-Configuracion): Parámetros y variables de entorno del sistema.
* [**Secrets**](DevOps-Secrets): Gestión de secretos y claves seguras.
* [**Despliegue**](DevOps-Despliegue): Estrategias de compilación y despliegue del simulador y frontend.

---

## 📌 Ficha Técnica del Gemelo Digital

```mermaid
graph LR
    A["GTFS oficial 27/07/2026 + recaudo limpio (*_clean.parquet)"] --> B["scripts/01: escenario derivado de datos"]
    B --> C["Simulador SimPy: 19 estaciones, 18 servicios, flota física"]
    C --> D["Agente: recocido simulado calibrado, utilidad esperada"]
    D --> E["Validación fuera de muestra (30 semillas)"]
    D --> F["frequencies.txt (GTFS)"]
    D --> G["OCC React + Laboratorio IA (API en vivo)"]
```

* **Corredor:** Portal Norte → Marly, **sentido sur**, pico AM 06:00–09:00 (la dirección dominante según las entradas y salidas observadas).
* **Topología:** 19 estaciones troncales operativas según el GTFS; Calle 72, 63 y 45 sin servicio troncal en 2026; estaciones temporales de la Caracas cruzadas con el recaudo.
* **Oferta:** 18 servicios troncales del GTFS. El agente optimiza **H13, H75, H27, J74, K23 y L18** (contrapartes hacia el sur de B13…B75); los otros 12 corren con su frecuencia GTFS.
* **Demanda:** validaciones de días hábiles por franja de 15 min; destinos con modelo gravitacional sobre las salidas AM.
* **Cota sin CAPEX:** $B_{\max} = 244$ buses (flota que hoy exige el GTFS para esas rutas, ida y regreso). Validado: 243 buses en viaje en el instante pico.

---

## 🏆 Resultados del Agente Racional

Validación con **30 semillas que el agente nunca vio** (diferencia pareada frente a la operación actual, IC 95%):

| Indicador | Operación actual | Agente FlowTM | Diferencia |
| :--- | :---: | :---: | :---: |
| **Utilidad $U(S)$** | −2.0243 | **−2.0063** | **+0.0180** [+0.0036, +0.0324] ✅ |
| **Buses con sobrecupo ≥ 95%** | 8.10% | **7.52%** | **−7.1%** ✅ |
| Espera media | 3.506 min | 3.517 min | +0.31% (empeora levemente) |
| Pasajeros transportados | 54,122 | 54,112 | sin diferencia significativa |
| Flota física | 244 | **243** | −1 bus |

| Algoritmo (mismo presupuesto, 3 corridas) | ΔU en validación | Mejoras significativas |
| :--- | :---: | :---: |
| Búsqueda aleatoria | +0.0000 | 0/3 |
| Hill climbing | +0.0001 | 0/3 |
| **Recocido simulado** | **+0.0179** | **3/3** |

> [!NOTE]
> El agente encuentra un compromiso: menos hacinamiento y un bus menos a cambio de ~0.7 s más de espera media. La meta del Avance II de reducir la espera ≥ 15% no es alcanzable redistribuyendo la flota actual de estas 6 rutas. Detalle en [Agente Racional](Agente-IA-Optimizacion).

---

## 👥 Equipo de Investigación y Créditos

Proyecto desarrollado en el marco del programa de **Ingeniería de Sistemas y Computación (2026)**:

* **Ludwig Alvarado** — *Arquitectura de Software y Modelado Estocástico* ([@TheLudway](https://github.com/TheLudway))
* **Kevin Adrian Pinilla Naranjo** — *Ingeniería de Simulación, IA Heurística y Frontend OCC* ([@KevinAPN](https://github.com/KevinAPN))
* **Albert Geovanny Mahecha Reyes** — *Pipelines de Big Data y Calibración Empírica* ([@mahecha08](https://github.com/mahecha08))
* **Maria Fernanda Ospina Rocha** — *Formulación de Modelos y Análisis Operativo* ([@mf-ospina](https://github.com/mf-ospina))

### Licenciamiento
* **Código Fuente:** [GNU General Public License v3.0 or later (GPL-3.0-or-later)](https://www.gnu.org/licenses/gpl-3.0.html).
* **Documentación, Modelos, Datos y Diseños:** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/).
