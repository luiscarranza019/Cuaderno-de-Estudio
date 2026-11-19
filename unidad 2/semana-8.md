<div align="center">

# 📘 Semana 8: Flip-Flops Disparados por Flanco

`Unidad 2` · `Flip-Flops D · JK · T` · `Entradas Asíncronas` · `Tablas Característica y de Excitación`

⬅ [Semana 7](semana-7.md) · 📚 [Índice Unidad 2](README.md) · 🏠 [Inicio](../README.md) · [Semana 9 ➡](semana-9.md)

</div>

---

## 🧭 Navegación Rápida

- [🎯 Objetivo de Aprendizaje](#-mi-objetivo-de-aprendizaje-en-esta-semana)
- [1. Sensibilidad por Nivel vs. Disparo por Flanco](#-1-sensibilidad-por-nivel-vs-disparo-por-flanco)
- [2. Flip-Flop D (Data / Delay)](#-2-flip-flop-d-data--delay)
- [3. Flip-Flop JK](#-3-flip-flop-jk)
- [4. Flip-Flop T (Toggle)](#-4-flip-flop-t-toggle)
- [5. Entradas Asíncronas: Preajuste (Preset) y Borrado (Clear)](#-5-entradas-asíncronas-preajuste-preset-y-borrado-clear)
- [6. Conversión entre Tipos de Flip-Flops](#-6-conversión-entre-tipos-de-flip-flops)
- [🧠 Síntesis de la Semana](#-síntesis-de-la-semana)

---

## 🎯 Mi Objetivo de Aprendizaje en esta Semana

La principal limitación del latch es que **responde durante todo el tiempo que su habilitación está activa**. Si la salida de un latch se realimenta a su propia entrada en un sistema complejo, el valor puede oscilar varias veces dentro de un mismo pulso. Para que un sistema digital sea **predecible**, la captura debe ocurrir en un instante puntual: el **flanco del reloj**.

Al cierre de esta semana domino:
1. Por qué la **sincronización por flanco** de subida ($\uparrow$) o bajada ($\downarrow$) habilita el diseño secuencial complejo.
2. El comportamiento, **tabla característica**, ecuación y **tabla de excitación** de los flip-flops **D**, **JK** y **T**, junto con el trazado de sus salidas en cronogramas.
3. La función y prioridad absoluta de las entradas asíncronas $\overline{PRE}$ (*Preset*) y $\overline{CLR}$ (*Clear*).
4. El método para **convertir cualquier flip-flop en otro** mediante lógica combinacional mínima.

---

## ⚡ 1. Sensibilidad por Nivel vs. Disparo por Flanco

Un **flip-flop** muestrea sus entradas síncronas únicamente en la **transición instantánea** del reloj:
- **Flanco de subida ($\uparrow$ / *Rising Edge*):** transición `0 → 1` (símbolo `>` en `CLK`).
- **Flanco de bajada ($\downarrow$ / *Falling Edge*):** transición `1 → 0` (símbolo `o>` en `CLK`).

```text
CLK    ____┌─────┐_____┌─────┐_____┌─────┐____
           ↑           ↑           ↑           (Instantes únicos de muestreo)
D      __┌───┐___┌─────────┐___┌─┐____________
           │           │           │
Latch  __┌───┐___┌───┐_____┌─┐_┌─┐____________ (Copia todo mientras CLK = 1)
FF-D ↑ ____┌───────────┐___________┌────────── (Solo captura en cada flanco ↑)
```

> [!IMPORTANT]
> **Clave de diseño:** Con flip-flops disparados por flanco, todos los bits de estado cambian **una sola vez por ciclo de reloj** y de forma simultánea, evitando carreras internas.

---

## 📦 2. Flip-Flop D (Data / Delay)

Copia directamente el valor de la entrada $D$ hacia la salida $Q$ en cada flanco activo del reloj (referencia TTL: **74LS74**). Actúa como una celda de memoria o retardo de exactamente un ciclo de reloj.

$$Q(t+1) = D$$

| Tabla Característica | | | Tabla de Excitación | | |
| :---: | :---: | :--- | :---: | :---: | :---: |
| $D$ | $Q(t+1)$ | Acción | $Q(t)$ | $Q(t+1)$ | $D$ necesario |
| 0 | 0 | Reset (guarda `0`) | 0 | 0 | **0** |
| 1 | 1 | Set (guarda `1`) | 0 | 1 | **1** |
| | | | 1 | 0 | **0** |
| | | | 1 | 1 | **1** |

---

## 🔄 3. Flip-Flop JK

Es el flip-flop más completo (referencia TTL: **74LS76**). Elimina el estado prohibido convirtiendo `J = 1, K = 1` en **conmutación (*toggle*)**, invirtiendo el estado actual.

$$Q(t+1) = J\,\overline{Q(t)} + \overline{K}\,Q(t)$$

### Tabla Característica y Tabla de Excitación (FF-JK)

| $J$ | $K$ | $Q(t+1)$ | Operación | | $Q(t)$ | $Q(t+1)$ | $J$ | $K$ |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | $Q(t)$ | **Retención** | | 0 | 0 | **0** | $\mathbf{X}$ |
| 0 | 1 | 0 | **Reset** | | 0 | 1 | **1** | $\mathbf{X}$ |
| 1 | 0 | 1 | **Set** | | 1 | 0 | $\mathbf{X}$ | **1** |
| 1 | 1 | $\overline{Q(t)}$ | **Toggle** (invierte) | | 1 | 1 | $\mathbf{X}$ | **0** |

> [!TIP]
> Los numerosos **`X` (condiciones indiferentes)** en la tabla de excitación del JK suelen producir circuitos combinacionales más pequeños al simplificar con mapas de Karnaugh.

---

## 🔁 4. Flip-Flop T (Toggle)

Tiene una sola entrada $T$: mantiene el estado si $T = 0$ y lo **invierte** en cada flanco activo si $T = 1$. Si se fija $T = 1$ permanentemente, divide la frecuencia del reloj exactamente entre 2 ($f_{\text{out}} = f_{\text{CLK}}/2$).

$$Q(t+1) = T \oplus Q(t) = T\,\overline{Q(t)} + \overline{T}\,Q(t)$$

| Tabla Característica | | | Tabla de Excitación | | |
| :---: | :---: | :--- | :---: | :---: | :---: |
| $T$ | $Q(t+1)$ | Acción | $Q(t)$ | $Q(t+1)$ | $T$ necesario |
| 0 | $Q(t)$ | Retención | 0 | 0 | **0** |
| 1 | $\overline{Q(t)}$ | Conmutación (*Toggle*) | 0 | 1 | **1** |
| | | | 1 | 0 | **1** |
| | | | 1 | 1 | **0** |

### Cronograma Ilustrativo (FF-JK y FF-T con Flanco de Subida $\uparrow$)

```text
CLK  ___┌──┐___┌──┐___┌──┐___┌──┐___┌──┐___
        ↑      ↑      ↑      ↑      ↑
J    ───┴──────┐      ┌──────┴──────┐      (1, 0, 1, 1, 0)
K    ──────────┴──────┐             └───   (0, 1, 1, 1, 0)
Q_JK ___┌──────┐______┌──────┐______┌───   (Set → Reset → Toggle → Toggle → Hold)

T    ──────────┌────────────────────┐───   (0, 1, 1, 1, 0)
Q_T  __________┌──────┐______┌──────────   (Hold → Toggle → Toggle → Toggle → Hold)
```

---

## 🚨 5. Entradas Asíncronas: Preajuste (Preset) y Borrado (Clear)

Para inicializar un circuito digital en un estado conocido al encenderlo sin esperar un pulso de reloj, los flip-flops incorporan **entradas asíncronas** (por lo general activas en nivel bajo: $\overline{PRE}$ y $\overline{CLR}$):

| $\overline{PRE}$ | $\overline{CLR}$ | `CLK` | Salida $Q$ | Comportamiento |
| :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | $\uparrow$ / $\downarrow$ | Según entradas síncronas | Operación normal sincronizada |
| 0 | 1 | $X$ | **1** | **Preajuste inmediato (*Preset*)** |
| 1 | 0 | $X$ | **0** | **Borrado inmediato (*Clear*)** |
| 0 | 0 | $X$ | ⚠️ Inválido | Combinación prohibida |

> [!WARNING]
> Las entradas asíncronas tienen **prioridad total** sobre el reloj y sobre $D, J, K, T$. Durante la operación síncrona normal, ambas deben mantenerse en estado inactivo (`1` si son activas en bajo).

---

## 🔧 6. Conversión entre Tipos de Flip-Flops

Cualquier flip-flop puede comportarse como otro añadiendo una red combinacional en sus entradas. El método consiste en cruzar la tabla característica del flip-flop **deseado** con la tabla de excitación del flip-flop **disponible** (o igualar sus ecuaciones características):

| Disponible | Deseado | Ecuación / Conexión | Hardware extra |
| :---: | :---: | :--- | :--- |
| **JK** | **D** | $J = D,\; K = \overline{D}$ | 1 inversor (`NOT`) |
| **JK** | **T** | $J = T,\; K = T$ | Ninguno (puente directo) |
| **D** | **T** | $D = T \oplus Q$ | 1 compuerta `XOR` |
| **D** | **JK** | $D = J\,\overline{Q} + \overline{K}\,Q$ | 2 `AND` + 1 `OR` + 1 `NOT` |
| **T** | **D** | $T = D \oplus Q$ | 1 compuerta `XOR` |
| **T** | **JK** | $T = J\,\overline{Q} + K\,Q$ | 2 `AND` + 1 `OR` |

```mermaid
flowchart LR
    subgraph A["JK → T"]
        T1["T"] --> J1["J"]
        T1 --> K1["K"]
    end
    subgraph B["JK → D"]
        D1["D"] --> J2["J"]
        D1 --> N1["NOT"] --> K2["K"]
    end
    subgraph C["D → T"]
        T2["T"] --> X1["XOR"] --> D2["D"]
        Q2["Q"] --> X1
    end
```

<details>
<summary><b>🔎 Ejemplo Paso a Paso: Cómo deducir la conversión de D a JK</b></summary>

Queremos que un **FF-D** se comporte como un **FF-JK**. Como en un FF-D se cumple $D = Q(t+1)$, basta escribir directamente la ecuación característica del FF-JK como entrada del FF-D:
$$D = Q(t+1) = J\,\overline{Q(t)} + \overline{K}\,Q(t)$$
Verificación rápida:
- Si $J=0, K=0 \Rightarrow D = Q(t)$ (Retención).
- Si $J=0, K=1 \Rightarrow D = 0$ (Reset).
- Si $J=1, K=0 \Rightarrow D = \overline{Q} + Q = 1$ (Set).
- Si $J=1, K=1 \Rightarrow D = \overline{Q(t)}$ (Toggle).

</details>

---

## 🧠 Síntesis de la Semana

| Flip-Flop | Ecuación Característica | Uso Principal |
| :---: | :---: | :--- |
| **D** | $Q^+ = D$ | Registros, memorias de estado y diseño directo |
| **JK** | $Q^+ = J\overline{Q} + \overline{K}Q$ | Máquinas de estados optimizadas (aprovecha `X` en K-maps) |
| **T** | $Q^+ = T \oplus Q$ | Contadores síncronos y divisores de frecuencia |

---

<div align="center">

| [⬅ Semana 7](semana-7.md) | [📚 Índice Unidad 2](README.md) | [🏠 Inicio](../README.md) | [Semana 9: Máquinas de Estados ➡](semana-9.md) |
| :---: | :---: | :---: | :---: |

</div>
