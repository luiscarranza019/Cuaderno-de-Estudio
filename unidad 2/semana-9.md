<div align="center">

# 📗 Semana 9: Circuitos Secuenciales Sincrónicos y Máquinas de Estados Finitos

`Unidad 2` · `Modelos de Moore y Mealy` · `Diseño Secuencial en 6 Pasos` · `Detector 101`

⬅ [Semana 8](semana-8.md) · 📚 [Índice Unidad 2](README.md) · 🏠 [Inicio](../README.md)

</div>

---

## 🧭 Navegación Rápida

- [🎯 Objetivo de Aprendizaje](#-mi-objetivo-de-aprendizaje-en-esta-semana)
- [1. Estados y Codificación con Flip-Flops](#-1-estados-y-codificación-con-flip-flops)
- [2. Máquinas de Estados Finitos: Moore vs. Mealy](#-2-máquinas-de-estados-finitos-moore-vs-mealy)
- [3. Análisis vs. Diseño Secuencial Sincrónico](#-3-análisis-vs-diseño-secuencial-sincrónico)
- [4. Ejemplo Completo: Detector de Secuencia de 3 Bits (101)](#-4-ejemplo-completo-detector-de-secuencia-de-3-bits-101)
- [🧠 Síntesis de la Semana](#-síntesis-de-la-semana)

---

## 🎯 Mi Objetivo de Aprendizaje en esta Semana

Un flip-flop almacena 1 bit, pero cuando conecto varios flip-flops a un mismo reloj puedo representar el **estado completo** de un sistema que toma decisiones según su historia: una **Máquina de Estados Finitos (FSM)**.

Al cierre de esta semana domino:
1. Cómo un conjunto de $n$ flip-flops codifica hasta $2^n$ estados y cómo gestionar los estados no utilizados.
2. Las diferencias arquitectónicas y prácticas entre las máquinas de **Moore** y de **Mealy**.
3. El **procedimiento sistemático de 6 pasos** para diseñar cualquier circuito secuencial sincrónico desde un enunciado hasta el esquema final.
4. Su aplicación íntegra en el diseño de un **detector de secuencia de 3 bits (`101`)**, contrastando Mealy y Moore.

---

## 🗂️ 1. Estados y Codificación con Flip-Flops

En un **circuito secuencial sincrónico**, todos los flip-flops reciben la misma señal `CLK`. El vector binario formado por sus salidas ($Q_{n-1}\dots Q_1 Q_0$) define el **estado actual** del sistema.

- Con $n$ **flip-flops** se pueden representar hasta $2^n$ **estados**.
- Para un sistema con $M$ **estados**, la cantidad mínima de flip-flops es:
  $$n = \lceil \log_2(M) \rceil$$

| Estados necesarios ($M$) | Flip-Flops ($n$) | Códigos totales ($2^n$) | Estados no utilizados ($2^n - M$) |
| :---: | :---: | :---: | :---: |
| 2 | 1 | 2 | 0 |
| 3 – 4 | 2 | 4 | 1 – 0 |
| 5 – 8 | 3 | 8 | 3 – 0 |
| 9 – 16 | 4 | 16 | 7 – 0 |

> [!TIP]
> Los códigos que no se asignan a ningún estado suelen tratarse como **condiciones indiferentes (`X`)** en los mapas de Karnaugh para simplificar el hardware, aunque en sistemas críticos conviene verificar que el circuito pueda regresar a un estado válido si por ruido cae en un código no usado (*diseño autocorregible*).

---

## 🏛️ 2. Máquinas de Estados Finitos: Moore vs. Mealy

Una FSM consta de tres bloques: **lógica combinacional de estado siguiente**, **registro de estado (flip-flops)** y **lógica combinacional de salida**. La diferencia entre ambos modelos está en qué alimenta a la lógica de salida:

### 2.1. Modelo de Moore — $Z = f(\text{Estado Actual})$

```mermaid
flowchart LR
    X["Entradas (X)"] --> LNS["Lógica de Estado Siguiente"]
    LNS --> REG["Registro de Estado<br/>(Flip-Flops + CLK)"]
    REG -->|"Estado Actual"| LNS
    REG -->|"Estado Actual"| LS["Lógica de Salida"]
    LS --> Z["Salida (Z)"]
```

### 2.2. Modelo de Mealy — $Z = f(\text{Estado Actual}, \text{Entradas})$

```mermaid
flowchart LR
    X["Entradas (X)"] --> LNS["Lógica de Estado Siguiente"]
    X --> LS["Lógica de Salida"]
    LNS --> REG["Registro de Estado<br/>(Flip-Flops + CLK)"]
    REG -->|"Estado Actual"| LNS
    REG -->|"Estado Actual"| LS
    LS --> Z["Salida (Z)"]
```

### 2.3. Tabla Comparativa Directa

| Característica | Modelo de Moore | Modelo de Mealy |
| :--- | :--- | :--- |
| **Dependencia de salida** | Exclusivamente del estado actual | Estado actual **y** entrada presente |
| **Notación en diagrama** | `Estado / Salida` dentro del círculo | `Entrada / Salida` sobre la flecha |
| **Número de estados** | Generalmente **más estados** | Generalmente **menos estados** |
| **Tiempo de respuesta** | Sincronizado con el reloj (1 ciclo después) | Inmediato al cambiar la entrada |
| **Inmunidad al ruido** | Alta (sin pulsos espurios asíncronos) | Más sensible a rebotes o *glitches* en la entrada |

---

## 🛠️ 3. Análisis vs. Diseño Secuencial Sincrónico

El análisis y el diseño recorren el mismo camino en direcciones opuestas:
- **Análisis (del circuito al comportamiento):** Esquema $\to$ Ecuaciones de entrada y salida $\to$ Tabla de transiciones $\to$ Diagrama de estados.
- **Diseño (del requerimiento al circuito):** Procedimiento sistemático en **6 pasos**:

```mermaid
flowchart TD
    P1["1. Diagrama de Estados<br/>(Elegir Moore o Mealy)"] --> P2["2. Tabla de Estados<br/>(Presente, Entrada, Siguiente, Salida)"]
    P2 --> P3["3. Asignación de Estados<br/>(Codificación binaria con n FF)"]
    P3 --> P4["4. Tabla de Excitación<br/>(Aplicar excitación de FF D, JK o T)"]
    P4 --> P5["5. Mapas de Karnaugh<br/>(Ecuaciones mínimas de entradas y salidas)"]
    P5 --> P6["6. Esquema del Circuito<br/>(Interconectar FF + compuertas + CLK)"]
```

---

## 🔍 4. Ejemplo Completo: Detector de Secuencia de 3 Bits (`101`)

**Requerimiento:** Diseñar un circuito secuencial sincrónico (modelo de **Mealy**, con solapamiento) que reciba bits en serie por $X$ y active $Z = 1$ en el instante en que se complete la secuencia **`101`**.

### Paso 1: Diagrama de Estados (Mealy)

- **`S0`:** estado inicial (sin prefijo válido).
- **`S1`:** se ha recibido `1`.
- **`S2`:** se ha recibido `10`.

```mermaid
stateDiagram-v2
    [*] --> S0
    S0 --> S0 : X=0 / Z=0
    S0 --> S1 : X=1 / Z=0
    S1 --> S1 : X=1 / Z=0
    S1 --> S2 : X=0 / Z=0
    S2 --> S0 : X=0 / Z=0
    S2 --> S1 : X=1 / Z=1
```

> [!NOTE]
> En `S2` (`10`), cuando llega `X = 1`, la salida se activa (`Z = 1`) y el sistema pasa a **`S1`** porque ese último `1` ya sirve como primer bit de una nueva secuencia `101` (solapamiento).

### Pasos 2, 3 y 4: Asignación Binaria y Tabla de Excitación (con Flip-Flops D)

Con $M = 3$ estados necesitamos $n = \lceil \log_2(3) \rceil = 2$ flip-flops ($Q_1, Q_0$). Asignamos: `S0 = 00`, `S1 = 01`, `S2 = 10` (`11` no usado $\Rightarrow X$). En un flip-flop D se cumple directamente $D_i = Q_i^+$:

| Estado Actual ($Q_1 Q_0$) | $X$ | Estado Siguiente ($Q_1^+ Q_0^+$) | $D_1$ | $D_0$ | Salida $Z$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `00` (`S0`) | 0 | `00` (`S0`) | 0 | 0 | 0 |
| `00` (`S0`) | 1 | `01` (`S1`) | 0 | 1 | 0 |
| `01` (`S1`) | 0 | `10` (`S2`) | **1** | 0 | 0 |
| `01` (`S1`) | 1 | `01` (`S1`) | 0 | 1 | 0 |
| `10` (`S2`) | 0 | `00` (`S0`) | 0 | 0 | 0 |
| `10` (`S2`) | 1 | `01` (`S1`) | 0 | 1 | **1** |
| `11` *(no usado)* | 0 | `XX` | $X$ | $X$ | $X$ |
| `11` *(no usado)* | 1 | `XX` | $X$ | $X$ | $X$ |

### Paso 5: Minimización mediante Mapas de Karnaugh

| K-Map para $D_1$ | $X=0$ | $X=1$ | | K-Map para $Z$ | $X=0$ | $X=1$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $Q_1 Q_0 = 00$ | 0 | 0 | | $Q_1 Q_0 = 00$ | 0 | 0 |
| $Q_1 Q_0 = 01$ | **1** | 0 | | $Q_1 Q_0 = 01$ | 0 | 0 |
| $Q_1 Q_0 = 11$ | $\mathbf{X}$ | $X$ | | $Q_1 Q_0 = 11$ | $X$ | $\mathbf{X}$ |
| $Q_1 Q_0 = 10$ | 0 | 0 | | $Q_1 Q_0 = 10$ | 0 | **1** |

Ecuaciones mínimas resultantes:
$$D_1 = Q_0 \cdot \overline{X} \qquad\qquad D_0 = X \qquad\qquad Z = Q_1 \cdot X$$

### Paso 6: Esquema del Circuito Resultante

Solo se requieren **2 flip-flops D**, **1 inversor** y **2 compuertas AND**:

```text
          ┌─────┐
 X ───────┤  D0 │───► Q0 ───┐
 │        │ FF0 │           ├──► [ AND ] ──► D1 ──► ┌─────┐
 ├──►[NOT]└──▲──┘           │                       │  D1 │───► Q1 ───┐
 │     │     │    ┌─────────┘                       │ FF1 │           ├──► [ AND ] ──► Z
 │     └─────┼────┘                                 └──▲──┘           │
 │           │                                         │              │
 └───────────┼─────────────────────────────────────────┼──────────────┘
             │                                         │
 CLK ────────┴─────────────────────────────────────────┘
```

<details>
<summary><b>🔁 Contraste: ¿Cómo cambia el mismo detector 101 en el Modelo de Moore?</b></summary>

En **Moore**, la salida solo puede depender del estado, por lo que necesitamos un **4.º estado (`S3`)** donde $Z = 1$ permanece activa durante un ciclo completo tras recibir `101`:

```mermaid
stateDiagram-v2
    [*] --> S0
    S0: S0 / Z=0
    S1: S1 / Z=0
    S2: S2 / Z=0
    S3: S3 / Z=1
    S0 --> S0 : X=0
    S0 --> S1 : X=1
    S1 --> S1 : X=1
    S1 --> S2 : X=0
    S2 --> S0 : X=0
    S2 --> S3 : X=1
    S3 --> S2 : X=0
    S3 --> S1 : X=1
```

Aunque sigue usando 2 flip-flops ($2^2 = 4$), requiere un estado adicional y la salida $Z$ aparece sincronizada con el siguiente flanco del reloj.

</details>

---

## 🧠 Síntesis de la Semana

- $n$ flip-flops comparten un reloj común y representan hasta $2^n$ estados.
- **Moore** ofrece salidas más limpias y sincronizadas; **Mealy** responde al instante y suele requerir menos estados.
- Dominar la cadena **Diagrama $\to$ Tabla $\to$ Asignación $\to$ Excitación $\to$ K-Maps $\to$ Circuito** permite diseñar cualquier controlador secuencial clásico.

---

<div align="center">

| [⬅ Semana 8](semana-8.md) | [📚 Índice Unidad 2](README.md) | [🏠 Inicio](../README.md) |
| :---: | :---: | :---: |

</div>
