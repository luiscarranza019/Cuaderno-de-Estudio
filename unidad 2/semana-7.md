<div align="center">

# 📒 Semana 7: Análisis de la Lógica Secuencial

`Unidad 2` · `Realimentación y Memoria` · `Latches SR y D` · `Señal de Reloj y Temporizador NE555`

⬅ [Semana 5](semana-5.md) · 📚 [Índice Unidad 2](README.md) · 🏠 [Inicio](../README.md) · [Semana 8 ➡](semana-8.md)

</div>

---

## 🧭 Navegación Rápida

- [🎯 Objetivo de Aprendizaje](#-mi-objetivo-de-aprendizaje-en-esta-semana)
- [1. De Combinacional a Secuencial: Realimentación y Memoria](#-1-de-combinacional-a-secuencial-realimentación-y-memoria)
- [2. Latch SR (NOR y NAND) y Estado Prohibido](#-2-latch-sr-nor-y-nand-y-estado-prohibido)
- [3. Latch D (Transparente con Habilitación)](#-3-latch-d-transparente-con-habilitación)
- [4. Señal de Reloj y Diagramas de Tiempos](#-4-señal-de-reloj-y-diagramas-de-tiempos)
- [5. Tiempos de Establecimiento, Mantenimiento y Propagación](#-5-tiempos-de-establecimiento-mantenimiento-y-propagación)
- [6. Generación de Reloj con el Temporizador NE555 (Modo Astable)](#-6-generación-de-reloj-con-el-temporizador-ne555-modo-astable)
- [🧠 Síntesis de la Semana](#-síntesis-de-la-semana)

---

## 🎯 Mi Objetivo de Aprendizaje en esta Semana

En un circuito combinacional, cuando suelto un interruptor la salida desaparece al instante. Pero si quiero un **pulsador que encienda una luz al presionarlo una vez y la apague al presionarlo otra vez**, el circuito necesita **recordar su estado anterior**.

Al cierre de esta semana domino:
1. Cómo la **realimentación (*feedback*)** transforma compuertas simples en un **biestable capaz de almacenar 1 bit**.
2. El análisis completo del **Latch SR** (con NOR y NAND), el **estado prohibido**, la condición de carrera y cómo el **Latch D** corrige esa vulnerabilidad.
3. La lectura de **diagramas de tiempos** y los parámetros de una **señal de reloj** ($T$, $f$, ciclo de trabajo).
4. Los tiempos críticos de sincronización ($t_{su}$, $t_h$, $t_{pd}$) y el diseño de una señal de reloj con el **temporizador NE555 en modo astable**.

---

## 🧠 1. De Combinacional a Secuencial: Realimentación y Memoria

Un circuito secuencial agrega un **lazo de realimentación** que guarda el estado actual $Q(t)$ y lo devuelve como entrada para decidir el estado siguiente $Q(t+1)$:

```mermaid
flowchart LR
    X["Entradas (X)"] --> CL["Lógica Combinacional"]
    CL --> Z["Salidas (Z)"]
    CL -->|"Estado siguiente Q(t+1)"| MEM["Elemento de Memoria<br/>(Latches / Flip-Flops)"]
    MEM -->|"Estado actual Q(t)"| CL
```

| Criterio | Lógica Combinacional | Lógica Secuencial |
| :--- | :--- | :--- |
| **¿De qué depende la salida?** | Solo de la entrada presente | Entrada presente **+ historia (estado almacenado)** |
| **¿Tiene realimentación?** | No (flujo acíclico) | Sí (salidas realimentadas a las entradas) |
| **Unidad básica** | Compuertas lógicas | Biestables (Latches y Flip-Flops = 1 bit) |

---

## 🔒 2. Latch SR (NOR y NAND) y Estado Prohibido

Un **Latch SR** (*Set–Reset*) se forma acoplando en cruz dos compuertas **NOR** o dos **NAND**: la salida $Q$ entra a la compuerta inferior y $\overline{Q}$ entra a la superior.

```text
   R ──►┌─────┐
        │ NOR ├───┬──► Q
   ┌───►└─────┘   │
   │              │
   │    ┌─────────┘
   │    │
   │    ▼
   │   ┌─────┐
   │   │ NOR ├───┬──► Q'
   │ S►└─────┘   │
   └─────────────┘
```

### 2.1. Latch SR con Compuertas NOR (Entradas Activas en Alto)

| $S$ | $R$ | $Q(t+1)$ | $\overline{Q}(t+1)$ | Estado / Operación |
| :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | $Q(t)$ | $\overline{Q}(t)$ | **Retención (Memoria):** mantiene el bit guardado |
| 0 | 1 | 0 | 1 | **Reset (Borrado):** fuerza $Q = 0$ |
| 1 | 0 | 1 | 0 | **Set (Puesta a 1):** fuerza $Q = 1$ |
| 1 | 1 | 0* | 0* | ⚠️ **Estado prohibido / inválido** |

### 2.2. Latch $\overline{S}\overline{R}$ con Compuertas NAND (Entradas Activas en Bajo)

Con compuertas NAND las entradas son activas en `0` (`1` = reposo):

| $\overline{S}$ | $\overline{R}$ | $Q(t+1)$ | $\overline{Q}(t+1)$ | Estado / Operación |
| :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | $Q(t)$ | $\overline{Q}(t)$ | **Retención (Memoria)** |
| 1 | 0 | 0 | 1 | **Reset (Borrado)** |
| 0 | 1 | 1 | 0 | **Set (Puesta a 1)** |
| 0 | 0 | 1* | 1* | ⚠️ **Estado prohibido / inválido** |

> [!WARNING]
> **¿Por qué es peligroso el estado prohibido?**  
> Porque rompe la regla $Q \neq \overline{Q}$ (ambas salidas quedan iguales). Si luego $S$ y $R$ regresan simultáneamente al estado de retención, las dos compuertas compiten entre sí (**condición de carrera / *race condition***) y el bit final queda indeterminado dependiendo de variaciones mínimas de retardo físico.

---

## 🚪 3. Latch D (Transparente con Habilitación)

El **Latch D** (*Data*) elimina estructuralmente el estado prohibido conectando $D$ a la rama `Set` y $\overline{D}$ a la rama `Reset` (nunca pueden activarse a la vez) e incorpora una entrada de habilitación **`EN`**:

- **`EN = 1` (Transparente):** $Q$ sigue instantáneamente cualquier cambio en $D$ ($Q = D$).
- **`EN = 0` (Retención):** $Q$ queda congelada en el último valor capturado, ignorando cambios en $D$.

| `EN` | $D$ | $Q(t+1)$ | Modo |
| :---: | :---: | :---: | :--- |
| 0 | $X$ | $Q(t)$ | **Bloqueado / Retención** |
| 1 | 0 | 0 | **Transparente (Reset)** |
| 1 | 1 | 1 | **Transparente (Set)** |

```text
EN  ____┌─────────┐_____┌─────────┐____
D   __┌───┐___┌───┐___┌─────┐__________
Q   ____┌─┐___┌───┐_____┌───┐__________
        └── sigue a D ──┘   └── mientras EN=1, es transparente
```

---

## ⏱️ 4. Señal de Reloj y Diagramas de Tiempos

La **señal de reloj (`CLK`)** marca el compás de un sistema digital mediante una onda cuadrada periódica:

```text
Nivel Alto (1)   ┌───────┐       ┌───────┐       ┌───────
                 │  t_H  │  t_L  │       │       │
Nivel Bajo (0) ──┘       └───────┘       └───────┘
                 ◄────── T ──────►
                 ↑       ↓
            Flanco de   Flanco de
             subida      bajada
```

| Parámetro | Símbolo | Fórmula | Significado |
| :--- | :---: | :---: | :--- |
| **Periodo** | $T$ | $T = t_H + t_L$ | Duración de un ciclo completo (segundos) |
| **Frecuencia** | $f$ | $f = \dfrac{1}{T}$ | Ciclos por segundo ($\text{Hz}$) |
| **Ciclo de trabajo** | $D$ | $D = \dfrac{t_H}{T}\times 100\%$ | Fracción del periodo en nivel alto (`1`) |

El **diagrama de tiempos** muestra en paralelo cómo evolucionan `CLK`, entradas y salidas a lo largo del tiempo, permitiendo verificar transiciones, retardos y posibles estados inválidos.

---

## 📏 5. Tiempos de Establecimiento, Mantenimiento y Propagación

En silicio real las señales no cambian en cero nanosegundos. Todo biestable impone tres restricciones temporales fundamentales:

1. **Tiempo de establecimiento (*Setup Time*, $t_{su}$):** tiempo mínimo que el dato debe estar estable **antes** del instante de captura.
2. **Tiempo de mantenimiento (*Hold Time*, $t_h$):** tiempo mínimo que el dato debe permanecer estable **después** del instante de captura.
3. **Tiempo de propagación (*Propagation Delay*, $t_{pd}$):** tiempo que tarda la salida $Q$ en reflejar el nuevo valor tras el evento de control.

```text
Datos (D)  ──────XXXXXXXXX═══════════════XXXXXXXXX──────
                         ◄── t_su ─►◄─ t_h ─►
Reloj / EN ─────────────────────────┐
                                    │ (Instante de captura)
Salida (Q) ──────────────────────────────► Nuevo valor estable
                                    ◄─t_pd─►
```

> [!IMPORTANT]
> Si la entrada cambia dentro de la ventana $t_{su} + t_h$, el biestable puede quedar atrapado en un voltaje intermedio indefinido llamado **metaestabilidad**. Además, el periodo mínimo de reloj del sistema queda limitado por los retardos: $T_{\min} \ge t_{pd} + t_{\text{comb}} + t_{su}$.

---

## ⏲️ 6. Generación de Reloj con el Temporizador NE555 (Modo Astable)

El circuito integrado **NE555** en **configuración astable** oscila de forma continua sin requerir disparo externo, generando una señal de reloj estable a partir de dos resistencias ($R_1, R_2$) y un capacitor ($C$).

El capacitor se carga a través de $R_1 + R_2$ hasta $\frac{2}{3}V_{CC}$ (salida `OUT = 1`) y luego se descarga a través de $R_2$ (por el pin `DISCH`) hasta $\frac{1}{3}V_{CC}$ (salida `OUT = 0`):

$$t_H = \ln(2)\cdot(R_1 + R_2)\,C \approx 0.693\,(R_1 + R_2)\,C$$
$$t_L = \ln(2)\cdot R_2\,C \approx 0.693\,R_2\,C$$
$$T = t_H + t_L \approx 0.693\,(R_1 + 2R_2)\,C \qquad\Longrightarrow\qquad f = \frac{1.44}{(R_1 + 2R_2)\,C}$$
$$D = \frac{R_1 + R_2}{R_1 + 2R_2} \times 100\%$$

<details>
<summary><b>🧮 Ejemplo Numérico Resuelto: Reloj cercano a 1 Hz con NE555</b></summary>

Supongamos $R_1 = 10\,\text{k}\Omega$, $R_2 = 68\,\text{k}\Omega$ y $C = 10\,\mu\text{F}$:
- $t_H = 0.693 \cdot (10 + 68)\times 10^3 \cdot 10\times 10^{-6} \approx \mathbf{0.541\,\text{s}}$
- $t_L = 0.693 \cdot (68)\times 10^3 \cdot 10\times 10^{-6} \approx \mathbf{0.471\,\text{s}}$
- $T = 0.541 + 0.471 = \mathbf{1.012\,\text{s}} \;\Longrightarrow\; f \approx \mathbf{0.99\,\text{Hz}}$
- $D = \dfrac{78}{146} \times 100\% \approx \mathbf{53.4\%}$ (onda casi simétrica porque $R_2 \gg R_1$).

</details>

---

## 🧠 Síntesis de la Semana

- La **realimentación** crea memoria de 1 bit; el **Latch SR** es su forma elemental, pero sufre el **estado prohibido**.
- El **Latch D** elimina el estado prohibido, aunque sigue siendo **sensible por nivel** (transparente mientras `EN = 1`).
- La **señal de reloj** (por ejemplo con un **NE555 astable**) coordina el sistema y exige respetar siempre $t_{su}$, $t_h$ y $t_{pd}$.

---

<div align="center">

| [⬅ Semana 5](semana-5.md) | [📚 Índice Unidad 2](README.md) | [🏠 Inicio](../README.md) | [Semana 8: Flip-Flops ➡](semana-8.md) |
| :---: | :---: | :---: | :---: |

</div>
