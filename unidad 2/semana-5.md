<div align="center">

# 📓 Semana 5: Selección y Codificación de Datos

`Unidad 2` · `Bloques MSI: MUX · DEMUX · Codificador · Decodificador` · `Display BCD a 7 Segmentos`

🏠 [Inicio](../README.md) · 📚 [Índice Unidad 2](README.md) · [Semana 7 ➡](semana-7.md)

</div>

---

## 🧭 Navegación Rápida

- [🎯 Objetivo de Aprendizaje](#-mi-objetivo-de-aprendizaje-en-esta-semana)
- [1. Encaminamiento y Conversión de Representaciones](#-1-encaminamiento-y-conversión-de-representaciones)
- [2. Multiplexor (MUX) y Demultiplexor (DEMUX)](#-2-multiplexor-mux-y-demultiplexor-demux)
- [3. Codificadores y Decodificadores](#-3-codificadores-y-decodificadores)
- [4. Decodificador BCD a Display de Siete Segmentos](#-4-decodificador-bcd-a-display-de-siete-segmentos)
- [5. Expansión de Bloques Funcionales](#-5-expansión-de-bloques-funcionales)
- [6. Implementación de Funciones Lógicas con Multiplexor](#-6-implementación-de-funciones-lógicas-con-multiplexor)
- [🧠 Síntesis de la Semana](#-síntesis-de-la-semana)

---

## 🎯 Mi Objetivo de Aprendizaje en esta Semana

Hasta ahora diseñé circuitos a partir de compuertas individuales y bloques aritméticos. Sin embargo, en un sistema digital real la información debe **viajar por buses compartidos** y **cambiar de formato** constantemente. La pregunta guía es: **¿cómo encamino datos entre varias fuentes y destinos, y cómo traduzco códigos binarios sin cablear docenas de compuertas discretas?**

Al cierre de esta semana domino:
1. El funcionamiento dual del **multiplexor (MUX)** y el **demultiplexor (DEMUX)** para dirigir datos digitales.
2. El diseño y lectura de **codificadores** (simples y de prioridad) y **decodificadores** ($n \to 2^n$).
3. El gobierno de un **display de siete segmentos** a partir de entradas BCD (ánodo común vs. cátodo común).
4. La **expansión modular** de bloques funcionales y la **implementación universal de funciones lógicas con multiplexor** sin minimización previa.

---

## 🔀 1. Encaminamiento y Conversión de Representaciones

Los circuitos integrados de mediana escala (**MSI**) encapsulan patrones combinacionales que se repiten en casi toda arquitectura digital (como la selección de operandos en una CPU o la decodificación de direcciones de memoria):

| Operación | Qué resuelve en hardware | Bloques representativos |
| :--- | :--- | :--- |
| **Encaminamiento** | Compartir un único canal físico entre múltiples orígenes o destinos | Multiplexor (`MUX`), Demultiplexor (`DEMUX`) |
| **Conversión de código** | Cambiar la representación de un mismo dato sin perder información | Codificador, Decodificador, BCD a 7 segmentos |

> [!TIP]
> Aunque manejan múltiples líneas y buses, todos estos bloques son **100% combinacionales**: no tienen memoria ni reloj, y su salida cambia en cuanto cambian sus entradas (tras el retardo de propagación).

---

## 🎛️ 2. Multiplexor (MUX) y Demultiplexor (DEMUX)

El **MUX** y el **DEMUX** son **operaciones duales**: el MUX concentra $2^n$ entradas en $1$ salida y el DEMUX distribuye $1$ entrada hacia $2^n$ salidas mediante $n$ líneas de selección.

```mermaid
flowchart LR
    subgraph MUX["Multiplexor 4:1 (2^n → 1)"]
        direction TB
        I0["I0 (Fuente 0)"]
        I1["I1 (Fuente 1)"]
        I2["I2 (Fuente 2)"]
        I3["I3 (Fuente 3)"]
    end
    subgraph DEMUX["Demultiplexor 1:4 (1 → 2^n)"]
        direction TB
        Y0["Y0 (Destino 0)"]
        Y1["Y1 (Destino 1)"]
        Y2["Y2 (Destino 2)"]
        Y3["Y3 (Destino 3)"]
    end
    MUX -->|"Línea compartida (Y = D)"| DEMUX
```

### 2.1. Multiplexor (MUX $2^n : 1$)

Actúa como un **selector digital controlado por código binario**:
- $2^n$ **entradas de datos:** $I_0, I_1, \dots, I_{2^n-1}$.
- $n$ **líneas de selección:** $S_{n-1}, \dots, S_0$.
- **1 salida** ($Y$) y, opcionalmente, una entrada de habilitación (**`EN` / Strobe**) que permite encender o apagar el bloque (por ejemplo, en el integrado **74LS151**, MUX 8:1 con `EN` activo en bajo).

| $S_1$ | $S_0$ | Salida $Y$ (MUX 4:1) | Minitérmino selector |
| :---: | :---: | :---: | :---: |
| 0 | 0 | $I_0$ | $\overline{S_1}\,\overline{S_0}$ |
| 0 | 1 | $I_1$ | $\overline{S_1}\,S_0$ |
| 1 | 0 | $I_2$ | $S_1\,\overline{S_0}$ |
| 1 | 1 | $I_3$ | $S_1\,S_0$ |

**Ecuación booleana general del MUX 4:1:**
$$Y = \overline{S_1}\,\overline{S_0}\,I_0 + \overline{S_1}\,S_0\,I_1 + S_1\,\overline{S_0}\,I_2 + S_1\,S_0\,I_3$$

### 2.2. Demultiplexor (DEMUX $1 : 2^n$)

Toma una entrada única de datos $D$ y la enruta hacia **una sola** de las $2^n$ salidas según $S_{n-1}\dots S_0$:

| $S_1$ | $S_0$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | $\mathbf{D}$ | 0 | 0 | 0 |
| 0 | 1 | 0 | $\mathbf{D}$ | 0 | 0 |
| 1 | 0 | 0 | 0 | $\mathbf{D}$ | 0 |
| 1 | 1 | 0 | 0 | 0 | $\mathbf{D}$ |

**Ecuaciones de salida (DEMUX 1:4):**
$$Y_0 = \overline{S_1}\,\overline{S_0}\,D \qquad Y_1 = \overline{S_1}\,S_0\,D \qquad Y_2 = S_1\,\overline{S_0}\,D \qquad Y_3 = S_1\,S_0\,D$$

> [!NOTE]
> Un **decodificador con pin `Enable`** y un **demultiplexor** son el mismo hardware usado de dos maneras: si fijas `EN = 1` decodifica direcciones; si conectas el dato $D$ al pin `EN`, distribuye $D$ a la salida seleccionada.

---

## 🧩 3. Codificadores y Decodificadores

### 3.1. Decodificador ($n \to 2^n$)

Convierte un número binario de $n$ bits en la activación exclusiva de una de $2^n$ líneas de salida. Como cada salida corresponde exactamente a un **minitérmino** $m_k$, un decodificador (como el **74LS138** de 3:8) también puede implementar funciones lógicas conectando una compuerta `OR` a los minitérminos deseados.

| `EN` | $A_1$ | $A_0$ | $Y_0$ | $Y_1$ | $Y_2$ | $Y_3$ | Minitérmino activo |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | $X$ | $X$ | 0 | 0 | 0 | 0 | Ninguno (deshabilitado) |
| 1 | 0 | 0 | **1** | 0 | 0 | 0 | $m_0 = \overline{A_1}\,\overline{A_0}$ |
| 1 | 0 | 1 | 0 | **1** | 0 | 0 | $m_1 = \overline{A_1}\,A_0$ |
| 1 | 1 | 0 | 0 | 0 | **1** | 0 | $m_2 = A_1\,\overline{A_0}$ |
| 1 | 1 | 1 | 0 | 0 | 0 | **1** | $m_3 = A_1\,A_0$ |

### 3.2. Codificador Binario y Codificador de Prioridad ($2^n \to n$)

Un **codificador simple** asume que solo se activa una entrada a la vez. En hardware real esto rara vez está garantizado (por ejemplo, al presionar dos teclas simultáneamente), por lo que se usa un **codificador de prioridad**, donde la entrada de mayor índice tiene precedencia y una salida **`V` (*Valid*)** indica si al menos una entrada está activa:

| $D_3$ | $D_2$ | $D_1$ | $D_0$ | $A_1$ | $A_0$ | `V` | Entrada ganadora |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | 0 | 0 | $X$ | $X$ | **0** | Ninguna activa |
| 0 | 0 | 0 | 1 | 0 | 0 | **1** | $D_0$ |
| 0 | 0 | 1 | $X$ | 0 | 1 | **1** | $D_1$ |
| 0 | 1 | $X$ | $X$ | 1 | 0 | **1** | $D_2$ |
| 1 | $X$ | $X$ | $X$ | 1 | 1 | **1** | $D_3$ (máxima prioridad) |

**Ecuaciones mínimas del codificador de prioridad 4:2:**
$$A_1 = D_3 + D_2 \qquad\qquad A_0 = D_3 + \overline{D_2}\,D_1 \qquad\qquad V = D_3 + D_2 + D_1 + D_0$$

---

## 🔢 4. Decodificador BCD a Display de Siete Segmentos

Un **display de siete segmentos** agrupa siete diodos LED etiquetados de **`a`** a **`g`** para visualizar dígitos decimales (`0–9`):

```text
    ─── a ───
   │         │
   f         b
   │         │
    ─── g ───
   │         │
   e         c
   │         │
    ─── d ───
```

### Ánodo Común vs. Cátodo Común

| Configuración | Pin Común | Nivel que enciende el LED | CI típico (TTL) |
| :--- | :---: | :---: | :---: |
| **Cátodo común** | `GND` | **`1` lógico** (activo en alto) | **74LS48** |
| **Ánodo común** | `VCC` | **`0` lógico** (activo en bajo) | **74LS47** |

### Tabla de Verdad BCD ($D\,C\,B\,A$) a 7 Segmentos (Cátodo Común)

| Dígito | $D$ | $C$ | $B$ | $A$ | $a$ | $b$ | $c$ | $d$ | $e$ | $f$ | $g$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| **1** | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| **2** | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| **3** | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| **4** | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **5** | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| **6** | 0 | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| **7** | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| **8** | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| **9** | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

> [!NOTE]
> Las combinaciones `1010` (10) a `1111` (15) no son dígitos BCD válidos; al diseñar el circuito se aprovechan como **condiciones indiferentes ($X$)** para reducir compuertas. Además, los integrados comerciales incluyen pines útiles como `LT` (*Lamp Test*, enciende todos los segmentos) y `BI/RBO` (*Blanking*, apaga ceros innecesarios).

---

## 🧱 5. Expansión de Bloques Funcionales

Cuando un diseño exige más canales o salidas que un módulo individual, se conectan varios bloques en **cascada o en árbol**.

### 5.1. Árbol de Multiplexores (MUX 8:1 con dos MUX 4:1 + un MUX 2:1)

```mermaid
flowchart LR
    M1["MUX 4:1 (A)<br/>I0..I3 · Sel: S1, S0"] --> M3["MUX 2:1 Final<br/>Sel: S2"]
    M2["MUX 4:1 (B)<br/>I4..I7 · Sel: S1, S0"] --> M3
    M3 --> Y["Salida Y"]
```

- $S_1, S_0$ van en paralelo a ambos MUX 4:1.
- El bit más significativo $S_2$ gobierna el MUX 2:1 final: si $S_2 = 0$ pasa el bloque `A` ($I_0\text{–}I_3$); si $S_2 = 1$ pasa el bloque `B` ($I_4\text{–}I_7$).

### 5.2. Expansión de Decodificadores con `Enable` (Deco 3:8 con dos Deco 2:4)

- Las entradas $A_1, A_0$ se conectan en paralelo a ambos decodificadores 2:4.
- El bit más significativo $A_2$ habilita el decodificador inferior ($Y_0\text{–}Y_3$) cuando $A_2 = 0$ (pasando por un inversor hacia su `EN`) y el superior ($Y_4\text{–}Y_7$) cuando $A_2 = 1$.

---

## ⚡ 6. Implementación de Funciones Lógicas con Multiplexor

Un multiplexor funciona como una **tabla de verdad en hardware (*Look-Up Table*)**: permite implementar cualquier función booleana **sin simplificación algebraica ni mapas de Karnaugh**.

### 6.1. Método Directo: $n$ variables con MUX $2^n : 1$

**Ejemplo:** Implementar $F(A, B, C) = \sum m(1, 2, 5, 7)$ con un **MUX 8:1**:
1. Conectar $A, B, C$ a $S_2, S_1, S_0$.
2. Conectar cada entrada $I_k$ a `VCC` (`1`) si $k$ es minitérmino y a `GND` (`0`) si no lo es.

| Canal | $A$ ($S_2$) | $B$ ($S_1$) | $C$ ($S_0$) | $F(A,B,C)$ | Conexión en MUX 8:1 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $I_0$ | 0 | 0 | 0 | 0 | `GND` (`0`) |
| $I_1$ | 0 | 0 | 1 | **1** | `VCC` (`1`) |
| $I_2$ | 0 | 1 | 0 | **1** | `VCC` (`1`) |
| $I_3$ | 0 | 1 | 1 | 0 | `GND` (`0`) |
| $I_4$ | 1 | 0 | 0 | 0 | `GND` (`0`) |
| $I_5$ | 1 | 0 | 1 | **1** | `VCC` (`1`) |
| $I_6$ | 1 | 1 | 0 | 0 | `GND` (`0`) |
| $I_7$ | 1 | 1 | 1 | **1** | `VCC` (`1`) |

<details>
<summary><b>✨ Ver Método Reducido: la misma función con un MUX 4:1 (mitad de canales)</b></summary>

Conectando solo $A, B$ a las líneas de selección $S_1, S_0$, agrupamos las filas de la tabla de verdad de dos en dos (para $C=0$ y $C=1$) y expresamos cada canal $I_k$ en función de $C$:

| $A$ ($S_1$) | $B$ ($S_0$) | $F$ con $C=0$ | $F$ con $C=1$ | Relación con $C$ | Conexión en MUX 4:1 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 1 | $F = C$ | $I_0 = C$ |
| 0 | 1 | 1 | 0 | $F = \overline{C}$ | $I_1 = \overline{C}$ |
| 1 | 0 | 0 | 1 | $F = C$ | $I_2 = C$ |
| 1 | 1 | 0 | 1 | $F = C$ | $I_3 = C$ |

Con apenas **un MUX 4:1 y un inversor** logramos la misma función de 3 variables.

</details>

> [!IMPORTANT]
> **Compuertas discretas vs. Multiplexor:** Si una función tiene muchos minitérminos aislados (como funciones XOR o de paridad), el diseño con compuertas exige múltiples chips, mientras que un solo MUX la resuelve con cableado mínimo y permite cambiar la función simplemente cambiando las conexiones de $I_k$.

---

## 🧠 Síntesis de la Semana

| Bloque | Entradas → Salidas | Esencia Operativa |
| :--- | :---: | :--- |
| **Multiplexor (MUX)** | $2^n$ datos + $n$ sel → $1$ salida | Elige una fuente o materializa una tabla de verdad |
| **Demultiplexor (DEMUX)** | $1$ dato + $n$ sel → $2^n$ salidas | Enruta un dato único hacia un destino específico |
| **Codificador de prioridad** | $2^n$ líneas → $n$ bits + `V` | Traduce la entrada activa de mayor prioridad a binario |
| **Decodificador** | $n$ bits + `EN` → $2^n$ salidas | Activa el minitérmino correspondiente al código de entrada |
| **BCD a 7 segmentos** | $4$ bits BCD → $7$ segmentos | Convierte dígitos `0–9` a señales luminosas de display |

---

<div align="center">

| [🏠 Inicio](../README.md) | [📚 Índice Unidad 2](README.md) | [Semana 7: Lógica Secuencial ➡](semana-7.md) |
| :---: | :---: | :---: |

</div>
