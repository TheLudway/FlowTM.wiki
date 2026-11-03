# Información General y Modelamiento Físico-Matemático de FlowTM

**FlowTM** es un simulador físico-estocástico por eventos discretos (DES) impulsado por Inteligencia Artificial y agentes racionales, diseñado para el modelamiento matemático riguroso de sistemas BRT (*Bus Rapid Transit*).

A diferencia de modelos basados en mallas celulares agregadas o macrosimulaciones estáticas, **FlowTM** garantiza la fidelidad operacional a través de un ecosistema de **ocho modelos matemáticos y físicos acoplados** dentro de su motor de eventos discretos en **SimPy**.

---

## 1. Generación de Pasajeros: Proceso de Poisson No Homogéneo (NHPP)

### La Ecuación (Transformada Inversa de la Exponencial)

$$\Delta t = - \frac{\ln(U)}{\lambda(s, t)}$$

* **Donde:**
  * $\Delta t$: Intervalo de tiempo entre llegadas consecutivas de usuarios a la estación (segundos).
  * $U \sim \text{Uniforme}(0, 1)$: Variable aleatoria continua generada estocásticamente con Mersenne Twister.
  * $\lambda(s, t)$: Tasa empírica de intensidad de llegadas en la estación $s$ durante la ventana de 15 minutos en la que se encuentra el reloj $t$ (pasajeros/segundo).

### Demostración Matemática de la Transformada Inversa
La probabilidad acumulada de que el tiempo entre arribos sea menor o igual a $\Delta t$ bajo una tasa Poisson $\lambda$ sigue una distribución exponencial:
$$F(\Delta t) = 1 - e^{-\lambda \Delta t} = U$$
Despejando $\Delta t$:
$$e^{-\lambda \Delta t} = 1 - U \implies -\lambda \Delta t = \ln(1 - U)$$
Dado que si $U \sim \text{Uniforme}(0, 1)$, entonces $(1 - U) \sim \text{Uniforme}(0, 1)$, se obtiene:
$$\Delta t = - \frac{\ln(U)}{\lambda}$$

### Justificación Física y Operacional
Los usuarios del sistema de transporte masivo no ingresan en intervalos equidistantes ni en bloques rígidos. Llegan en ráfagas aleatorias e independientes. La tasa $\lambda(s, t)$ se calibra empíricamente en ventanas de 15 minutos a partir de 44.93 millones de registros de validaciones en torniquetes (*tullave*).

---

## 2. Dinámica de Colas en Andén: Balance de Masa ($Q(t)$)

### La Ecuación (Conservación de Flujo / Vickrey-Newell)

$$\frac{dQ_s(t)}{dt} = \lambda_s(t) - \mu_s(t)$$

En el espacio discreto de eventos de FlowTM, la actualización en cada instante de evento $k$ se formula como:

$$Q_s(k + 1) = \max\Big(0, \; Q_s(k) + \text{Llegadas}_s(k) - \text{Abordajes}_s(k)\Big)$$

* **Donde:**
  * $Q_s(t)$: Longitud instantánea de la fila de espera en la plataforma de la estación $s$.
  * $\lambda_s(t)$: Tasa instantánea de ingreso de usuarios por torniquetes.
  * $\mu_s(t)$: Tasa de evacuación efectiva por abordaje vehicular.
  * La función $\max(0, \dots)$ garantiza la no negatividad física del andén.

### Métrica de Espera Acumulada
El tiempo medio de espera de los usuarios en el corredor se computa mediante la integral de Riemann discreta de la cola:

$$\bar{W} = \frac{\sum_{k} Q_s(k) \cdot \Delta t_k}{N_{\text{pax}}}$$

Donde $N_{\text{pax}}$ es el volumen total de pasajeros arribados durante la ventana operacional de 3 horas.

---

## 3. Demanda por Sentido y Destino: Modelo Gravitacional

El recaudo troncal registra la **entrada** de cada viaje (validaciones) pero no su salida individual; las **salidas** solo se conocen como conteos por estación. Por eso el destino se infiere con un modelo gravitacional sobre las salidas observadas en el pico AM ($S_j$, promedio de días hábiles).

**Reparto por sentido.** De las validaciones en la estación $i$, la fracción que viaja hacia el sur es

$$c_i^{\text{sur}} = \frac{\sum_{j > i} S_j + S_{\text{SUR}}}{\sum_{j > i} S_j + S_{\text{SUR}} + \sum_{j < i} S_j + S_{\text{NORTE}}}$$

donde $S_{\text{SUR}}$ ($S_{\text{NORTE}}$) son las salidas AM en las estaciones que los servicios del corredor visitan después de salir de él hacia el sur (norte), tomadas del GTFS. La tasa de llegadas simulada es $\lambda_i^{\text{sur}}(t) = c_i^{\text{sur}} \cdot \lambda_i(t)$.

**Destino.** Un pasajero que entra en $i$ elige su destino entre las estaciones aguas abajo y el sumidero **SUR** (viajes que continúan más allá de Marly):

$$P(j \mid i) = \frac{S_j}{\sum_{k > i} S_k + S_{\text{SUR}}}$$

Solo puede abordar un bus cuyo patrón de paradas (GTFS) sirve su destino, de modo que los expresos no recogen pasajeros hacia estaciones intermedias.

---

## 4. Elección de Servicio y Capacidad Residual

### Formulación

$$C_{\text{disp}} = \max(0, \; C_{\text{max}} - P_{\text{bordo}})$$

$$\text{Abordajes} = \min(Q_{\text{aptos}}, \; C_{\text{disp}})$$

* **Donde:**
  * $C_{\text{disp}}$: Capacidad residual disponible en el vehículo al detenerse en la bahía.
  * $C_{\text{max}} = 160$: Capacidad nominal máxima para buses articulados de 18 metros (o 250 para biarticulados).
  * $P_{\text{bordo}}$: Cantidad de pasajeros a bordo antes de habilitar puertas.
  * $Q_{\text{aptos}}$: Pasajeros en andén cuyo destino coincide con el itinerario de paradas de la ruta en cuestión.

---

## 5. Tiempo de Permanencia en Plataforma (*Dwell Time*)

### La Ecuación (Modelo Estándar TCQSM)

$$T_{\text{dwell}} = t_{\text{puertas}} + \max(\beta_{\text{sub}} \cdot P_{\text{suben}}, \; \beta_{\text{baj}} \cdot P_{\text{bajan}}) + \epsilon$$

* **Parámetros Calibrados:**
  * $t_{\text{puertas}} = 10.0\text{ s}$ (tiempo mecánico de apertura, advertencia acústica y cierre neumático).
  * $\beta_{\text{sub}} = 1.2\text{ s/pax}$ (tasa marginal de ascenso por puertas dobles).
  * $\beta_{\text{baj}} = 1.0\text{ s/pax}$ (tasa marginal de descenso).
  * Límite inferior operacional: $12.0\text{ s}$.
  * Límite superior operacional: $75.0\text{ s}$.
  * $\epsilon \sim \mathcal{N}(0, \sigma^2)$: Ruido estocástico por fricción de pasajeros.

### Justificación Física
La detención de un bus no es constante. Cada estación tiene tantas bahías (`simpy.Resource`) como vagones registra la infraestructura troncal oficial (o plataformas GTFS en los portales). Si un abordaje masivo satura la plataforma, el vehículo retiene la bahía, forzando al bus que viene detrás a esperar en fila sobre el carril exclusivo (*Bus Bunching*).

---

## 6. Tiempos de Recorrido entre Estaciones (GTFS)

El tiempo de recorrido de cada tramo $i \to i+1$ es la **mediana de los tiempos programados en el GTFS** (`stop_times`) de los viajes que paran en ambas estaciones, menos el tiempo mínimo de parada que el simulador ya modela explícitamente (12 s):

$$\Delta t_{\text{viaje}}(i, i+1) = \max\Big(\frac{d(i, i+1)}{v_{\text{libre}}},\; \operatorname{mediana}_{\text{GTFS}}(t_{i+1}^{\text{llegada}} - t_i^{\text{salida}}) - 12\text{ s}\Big)$$

* $d(i, i+1)$: distancia Haversine entre estaciones ($R = 6.371.000$ m).
* $v_{\text{libre}} = 6.11$ m/s (22 km/h): cota inferior y respaldo cuando un tramo no tiene muestras en el GTFS.
* El corredor completo toma ~40 min; el tramo de la Caracas es más lento que el de la Autopista Norte.

---

## 7. Dinámica Ondulatoria de *Bus Bunching*

### Mecanismo de Propagación de Retardo
Sea $h_0$ el intervalo programado entre dos buses consecutivos $B_1$ y $B_2$. Si $B_1$ experimenta una perturbación aleatoria $\delta t$ en una estación:
1. El intervalo entre buses aumenta: $h(B_1, B_2) = h_0 + \delta t$.
2. Durante el lapso adicional $\delta t$, arriban más pasajeros al andén: $\Delta Q = \lambda \cdot \delta t$.
3. El bus retrasado $B_1$ debe atender más pasajeros, aumentando su dwell time: $\Delta T_d = \beta \cdot \Delta Q = \beta \lambda \delta t$.
4. El siguiente bus $B_2$ encuentra menos pasajeros, atiende más rápido y alcanza a $B_1$, formando un convoy ineficiente.

FlowTM captura esta no linealidad permitiendo evaluar estrategias de mitigación en tiempo continuo.

---

## 8. Flota Física y Ley de Little

Cada ruta optimizable necesita, por sentido, los vehículos en servicio más los que esperan en regulación:

$$B_r(h_r) = \left\lceil \frac{T_r^{\text{ida}} + L}{h_r} \right\rceil + \left\lceil \frac{T_r^{\text{regreso}} + L}{h_r^{\text{regreso}}} \right\rceil$$

con duraciones y frecuencias del pico AM tomadas del GTFS y $L = 5$ min por cabecera. Con las frecuencias actuales, $B_{\max} = \sum_r B_r = 244$ buses; el conteo directo en el GTFS da 243 buses en viaje en el instante pico (+ ~13 en regulación).

En el simulador, cada ruta opera con esos buses físicos en circuito cerrado (ida + regreso + regulación). Si un bus no ha vuelto a cabecera a la hora programada, la salida se retrasa (`avg_dispatch_delay_min`), de modo que la escasez de flota aparece en los indicadores en lugar de quedar oculta en una fórmula.
