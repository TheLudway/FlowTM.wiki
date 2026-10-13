# Información General y Modelamiento Matemático de FlowTM

**FlowTM** es un simulador físico-estocástico por eventos discretos (DES) impulsado por Inteligencia Artificial y agentes racionales, diseñado para el modelamiento matemático riguroso de sistemas BRT (*Bus Rapid Transit*).

A diferencia de modelos basados en mallas celulares agregadas o macrosimulaciones estáticas, **FlowTM** garantiza la fidelidad operacional a través de un ecosistema de siete modelos matemáticos y físicos acoplados dentro de su motor de eventos discretos en **SimPy**.

---

## 1. Generación de Pasajeros: Proceso de Poisson No Homogéneo (NHPP)

### La Ecuación (Transformada Inversa de la Exponencial)

$$\Delta t = - \frac{\ln(U)}{\lambda(s, t)}$$

* **Donde:**
  * $\Delta t$ es el intervalo de tiempo entre llegadas consecutivas de usuarios a la estación (segundos).
  * $U \sim \text{Uniforme}(0, 1)$ es una variable aleatoria continua generada estocásticamente.
  * $\lambda(s, t)$ es la tasa de intensidad de llegadas en la estación $s$ durante el intervalo de tiempo $t$ (pasajeros/segundo).

### Justificación Física y Operacional
Los usuarios del sistema de transporte masivo no ingresan a una estación en intervalos equidistantes ni en bloques rígidos. Llegan en ráfagas aleatorias e independientes. Al emplear un proceso no homogéneo, la tasa de intensidad $\lambda(s, t)$ varía dinámicamente según la franja horaria (con picos marcados entre las 06:30 y las 08:30 AM calibrados desde los datos de validaciones del sistema *tullave*).

---

## 2. Dinámica de Colas en Andén: Balance de Masa ($Q(t)$)

### La Ecuación (Conservación de Flujo / Vickrey-Newell)

$$\frac{dQ_s(t)}{dt} = \lambda_s(t) - \mu_s(t)$$

En el espacio discreto de simulación, la ecuación en diferencias finitas se formula como:

$$Q_s(k + 1) = \max\Big(0, \; Q_s(k) + \text{Llegadas}_s(k) - \text{Abordajes}_s(k)\Big)$$

* **Donde:**
  * $Q_s(t)$ es la longitud instantánea de la fila de espera en la plataforma de la estación $s$.
  * $\lambda_s(t)$ es la tasa instantánea de ingreso de usuarios por torniquetes.
  * $\mu_s(t)$ es la tasa de evacuación efectiva por abordaje a vehículos.
  * La función $\max(0, \dots)$ garantiza la no negatividad física del andén.

### Métrica de Espera Acumulada
El tiempo medio de espera de los usuarios en el corredor se computa mediante la integral discreta de la cola:

$$\bar{W} = \frac{\sum_{k} Q_s(k) \cdot \Delta t_k}{N_{\text{pax}}}$$

Donde $N_{\text{pax}}$ es el volumen total de pasajeros arribados durante la ventana operacional.

---

## 3. Matriz Origen-Destino: Inferencia Empírica de Atracción

### La Ecuación

$$P(\text{descenso en estación } j \mid \text{ascenso en } i) = \frac{\text{Salidas}_j}{\sum_{k > i} \text{Salidas}_k}$$

* **Donde:**
  * $P(j \mid i)$ es la probabilidad condicional de que un usuario que abordó en la estación $i$ elija descender en la estación $j$ ubicada aguas abajo ($j > i$).
  * $\text{Salidas}_j$ es el volumen histórico de descensos registrado en los torniquetes externos de la estación $j$ (*tap-out*).

### Justificación Física
Los buses troncales de TransMilenio no disponen de torniquetes de desabordaje a bordo del vehículo. Por tanto, se asume que una estación atrae descensos de forma directamente proporcional a su volumen empírico de salidas netas observadas en infraestructura.

---

## 4. Elección de Servicio y Capacidad Residual

### Formulación

$$C_{\text{disp}} = \max(0, \; C_{\text{max}} - P_{\text{bordo}})$$

$$\text{Abordajes} = \min(Q_{\text{aptos}}, \; C_{\text{disp}})$$

* **Donde:**
  * $C_{\text{disp}}$ es la capacidad residual disponible en el vehículo al detenerse en la bahía.
  * $C_{\text{max}} = 160$ es la capacidad nominal máxima para buses articulados de 18 metros.
  * $P_{\text{bordo}}$ es la cantidad de pasajeros a bordo antes de abrir puertas.
  * $Q_{\text{aptos}}$ son los pasajeros en andén cuyo destino coincide con el itinerario de paradas de la ruta en cuestión.

---

## 5. Tiempo de Permanencia en Plataforma (*Dwell Time*)

### La Ecuación (Modelo Estándar TCQSM)

$$T_{\text{dwell}} = t_{\text{puertas}} + \max(\beta_{\text{sub}} \cdot P_{\text{suben}}, \; \beta_{\text{baj}} \cdot P_{\text{bajan}})$$

* **Parámetros Calibrados:**
  * $t_{\text{puertas}} = 10.0\text{ s}$ (tiempo mecánico de apertura, advertencia acústica y cierre neumático).
  * $\beta_{\text{sub}} = 1.2\text{ s/pax}$ (tasa marginal de ascenso por puertas dobles).
  * $\beta_{\text{baj}} = 1.0\text{ s/pax}$ (tasa marginal de descenso).
  * Límite inferior operacional: $12.0\text{ s}$.
  * Límite superior operacional: $75.0\text{ s}$.

### Justificación Física
La detención de un bus no es constante. Modela la ocupación de las bahías físicas de parada (`simpy.Resource(capacity=2)`). Si un abordaje masivo satura la plataforma, el vehículo retiene la bahía, forzando al bus que viene detrás a esperar en fila sobre el carril exclusivo (*Bus Bunching*).

---

## 6. Cinemática Geodésica Inter-Estación (Haversine)

### La Ecuación

$$a = \sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta \lambda}{2}\right)$$

$$d(i, i+1) = 2 R \cdot \operatorname{atan2}(\sqrt{a}, \; \sqrt{1 - a})$$

$$\Delta t_{\text{viaje}} = \frac{d(i, i+1)}{v_{\text{comercial}}} + t_{\text{demora}}$$

* **Donde:**
  * $R = 6.371.000\text{ m}$ es el radio medio de la Tierra.
  * $\phi_1, \phi_2$ y $\lambda_1, \lambda_2$ son las latitudes y longitudes geodésicas oficiales de las estaciones.
  * $v_{\text{comercial}} = 6.11\text{ m/s}$ ($22\text{ km/h}$) es la velocidad de crucero en carril exclusivo.
  * $t_{\text{demora}} = 15.0\text{ s}$ es la penalización por aceleración, desaceleración e intersecciones semafóricas.

---

## 7. Agente Racional: Optimización por Enfriamiento Simulado

### Función de Utilidad Multicriterio

$$U(S) = - \left[ w_1 \bar{W} + w_2 \left(\frac{Q_{\text{remanente}}}{1000}\right)^{1.2} + w_3 \text{Sobrecupo}_{95\%} \right]$$

### Criterio de Aceptación de Metrópolis

$$P(\text{aceptación}) = \begin{cases} 1 & \text{si } \Delta U \ge 0 \\ \exp\left(\dfrac{\Delta U}{T_k}\right) & \text{si } \Delta U < 0 \end{cases}$$

Esquema de enfriamiento geométrico:

$$T_{k+1} = \alpha \cdot T_k, \quad \text{con } \alpha = 0.90, \quad T_0 = 80.0$$

* **Donde:**
  * $S$ es el estado operacional definido por el vector de intervalos de despacho $H = \{h_{B13}, h_{B18}, h_{B23}, h_{B27}, h_{B74}, h_{B75}\} \in [2.0, 15.0]^6$.
  * $w_1 = 0.45$, $w_2 = 0.35$, $w_3 = 0.20$ son los pesos multicriterio.
  * $\text{Sobrecupo}_{95\%}$ es el porcentaje de buses operando con ocupación $\ge 95\%$.
  * El exponente no lineal $1.2$ penaliza con severidad el colapso masivo de andenes.
