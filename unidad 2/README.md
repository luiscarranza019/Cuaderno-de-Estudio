<div align="center">

# ⚡ Unidad 2: Análisis de la Lógica Secuencial con Diseño Clásico

### `Diseño de Circuitos` · `UNL — Carrera de Computación` · `Semanas 5 · 7 · 8 · 9`

**Resultado de Aprendizaje (R2):** *Diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.*

🏠 [Portada Principal](../README.md) · 📓 [Semana 5](semana-5.md) · 📒 [Semana 7](semana-7.md) · 📘 [Semana 8](semana-8.md) · 📗 [Semana 9](semana-9.md)

</div>

---

## 💡 Panorama de la Unidad

En esta unidad doy el salto más importante del diseño digital clásico: pasar de circuitos **sin memoria** (donde la salida solo reacciona a la entrada presente) a **sistemas digitales con estado**, capaces de recordar su historia y evolucionar al ritmo de una señal de reloj.

El recorrido parte de los bloques funcionales de selección y codificación de datos (**Semana 5**), introduce la realimentación, los latches y el reloj (**Semana 7**), consolida los flip-flops disparados por flanco (**Semana 8**) y culmina en el método formal para diseñar **Máquinas de Estados Finitos** de Moore y de Mealy (**Semana 9**).

```mermaid
flowchart LR
    S5["📓 Semana 5<br/>MUX, DEMUX,<br/>Codif. y BCD-7seg"] --> S7["📒 Semana 7<br/>Memoria, Latches,<br/>Reloj y NE555"]
    S7 --> S8["📘 Semana 8<br/>Flip-Flops D, JK, T<br/>y Excitación"]
    S8 --> S9["📗 Semana 9<br/>Máquinas de Estados<br/>Moore y Mealy"]
```

---

## 📚 Índice Navegable de la Unidad 2

| Semana | Eje Temático | Conceptos Clave | Acceso |
| :---: | :--- | :--- | :---: |
| **05** | **Selección y Codificación de Datos** | Multiplexor (MUX), demultiplexor (DEMUX), codificador binario y de prioridad, decodificador, display de 7 segmentos (BCD), expansión de bloques e implementación universal con MUX. | **[Abrir Semana 5 ➔](semana-5.md)** |
| **07** | **Análisis de la Lógica Secuencial** | Realimentación como memoria, latch SR (NOR y NAND), estado prohibido y condición de carrera, latch D, señal de reloj, ciclo de trabajo, tiempos $t_{su}$, $t_h$, $t_{pd}$ y temporizador NE555 astable. | **[Abrir Semana 7 ➔](semana-7.md)** |
| **08** | **Flip-Flops Disparados por Flanco** | Sensibilidad por nivel vs. disparo por flanco ($\uparrow$ / $\downarrow$), flip-flops D, JK y T, tablas característica y de excitación, entradas asíncronas ($\overline{PRE}$, $\overline{CLR}$) y conversión entre tipos. | **[Abrir Semana 8 ➔](semana-8.md)** |
| **09** | **Circuitos Secuenciales Sincrónicos y FSM** | Codificación de estados ($2^n$), modelos de Moore y Mealy, análisis y diseño secuencial en 6 pasos, mapas de Karnaugh sobre tablas de excitación y detector de secuencia `101`. | **[Abrir Semana 9 ➔](semana-9.md)** |

---

## 🧩 Mapa Rápido de Circuitos Integrados de Referencia

| Familia / CI | Tipo de Bloque | Semana | Rol en el Diseño Digital |
| :---: | :--- | :---: | :--- |
| **74LS151** | Multiplexor 8:1 | 05 | Selección de 8 canales e implementación directa de funciones de 3–4 variables |
| **74LS138** | Decodificador 3:8 | 05 | Decodificación de direcciones y expansión con pines `Enable` |
| **74LS47 / 74LS48** | Decodificador BCD a 7 seg | 05 | Gobierno de displays de ánodo común (`47`) y cátodo común (`48`) |
| **NE555** | Temporizador astable | 07 | Generación de señal de reloj periódica configurable con $R_1, R_2, C$ |
| **74LS74** | Doble Flip-Flop D | 08–09 | Almacenamiento síncrono por flanco con entradas asíncronas $\overline{PRE}$ y $\overline{CLR}$ |
| **74LS76** | Doble Flip-Flop JK | 08–09 | Biestable versátil (retención, reset, set y *toggle*) para FSM y contadores |

---

## 📌 Conclusiones de Aprendizaje

### 🔹 Conclusiones por Semana (Unidad 2)

* **Semana 5 (Selección y Codificación de Datos):**
  Comprendí cómo los bloques MSI (MUX, DEMUX, codificadores y decodificadores) evitan rediseñar circuitos complejos desde compuertas sueltas. En particular, ver al multiplexor como una tabla de verdad programable en hardware y dominar el decodificador BCD a siete segmentos amplió por completo la forma de estructurar redes combinacionales.

* **Semana 7 (Análisis de la Lógica Secuencial):**
  Entendí que la realimentación es el mecanismo físico que permite almacenar un bit de memoria. Analizar el estado prohibido del latch SR, la transparencia del latch D, los márgenes temporales ($t_{su}$, $t_h$, $t_{pd}$) y la generación de pulsos con el NE555 astable dejó claro por qué el tiempo y la sincronización son críticos en cualquier circuito real.

* **Semana 8 (Flip-Flops Disparados por Flanco):**
  Verifiqué por qué el disparo por flanco de subida o bajada supera la limitación del latch al garantizar transiciones controladas una sola vez por ciclo de reloj. Dominar las tablas característica y de excitación de los flip-flops D, JK y T, junto con sus entradas asíncronas y conversiones, me dio las piezas exactas para diseñar sistemas con memoria.

* **Semana 9 (Circuitos Secuenciales Sincrónicos y FSM):**
  Integré todos los conceptos previos en el diseño formal de máquinas de estados finitos. Contrastar los modelos de Moore y de Mealy y recorrer la cadena completa (diagrama de estados, tabla, asignación, tabla de excitación, mapas de Karnaugh y circuito) en el detector de secuencia `101` demostró cómo traducir cualquier comportamiento secuencial a hardware verificable.

### 🎓 Conclusión General de la Unidad 2

> El paso de la lógica combinacional a la lógica secuencial marca la transición hacia sistemas digitales con verdadera memoria y comportamiento temporal. Desde el encaminamiento modular con bloques MSI y el almacenamiento elemental en latches, hasta la precisión del disparo por flanco en flip-flops y la formalización mediante máquinas de estados finitos de Moore y de Mealy, esta unidad consolidó el método sistemático que permite convertir especificaciones dependientes del tiempo en circuitos sincrónicos confiables y optimizados.

### 🤖 Declaración de IA — Unidad 2

> **Declaración de uso de Inteligencia Artificial Generativa:**  
> Para la elaboración de la **Unidad 2** de este cuaderno digital, las herramientas de inteligencia artificial generativa se utilizaron **únicamente** como apoyo técnico para mejorar la estética y estructura visual en Markdown, diseñar gráficas y diagramas (bloques, cronogramas y máquinas de estados) y orientar las instrucciones de organización de carpetas y navegación en el repositorio. Todo el contenido académico de las semanas 5, 7, 8 y 9 fue **investigado, redactado y verificado por el estudiante (Luis Anderson Carranza Quispe)**, contrastando cada tabla de verdad, ecuación y procedimiento con el sílabo de la asignatura y las fuentes bibliográficas consultadas.

### 📖 Bibliografía — Unidad 2

* **Pollán, T.** — *Bloques combinacionales: Decodificadores, multiplexores, demultiplexores y codificadores* (Universidad de Zaragoza): [Acceder al recurso en PDF](https://diec.unizar.es/~tpollan/libro/Apuntes/dig04.pdf)
* **DigiSim.io** — *Tutorial de demultiplexores (1 a 4 y 1 a 8) y su relación con decodificadores*: [Acceder al recurso en español](https://digisim.io/es/blog/demultiplexer-tutorial-1-to-4-and-1-to-8)
* **Instituto Nacional de Educación Tecnológica (INET)** — *Fundamentos de los Circuitos Secuenciales: Latches SR, D y Flip-Flops*: [Acceder al recurso en PDF](https://www.inet.edu.ar/wp-content/uploads/2023/02/INET-CircuitosSecuenciales.pdf)
* **Tecnología y Pedagogía** — *Circuito Integrado 555: operación astable, pines, frecuencia y ciclo de trabajo*: [Acceder al recurso en español](https://www.tecnologiaypedagogia.net/2020/07/circuito-integrado-555.html)
* **Departamento de Tecnología Electrónica (Universidad de Sevilla)** — *Tema 7: Circuitos Secuenciales (Latches, Flip-Flops disparados por flanco y metaestabilidad)*: [Acceder a los apuntes en español](https://www.dte.us.es/docencia/etsii/gii-ti/cedti/grupoDavidGuerrero/secuenciales)
* **OpenCourseWare — Universidad Carlos III de Madrid (UC3M)** — *Circuitos Secuenciales Síncronos y Máquinas de Estados Finitos (Modelos de Moore y Mealy)*: [Acceder al recurso en PDF](https://ocw.uc3m.es/pluginfile.php/2308/mod_page/content/22/Tema6_circuitos_secuenciales.pdf)
* **Dialnet — Universidad de La Rioja** — *Metodología para el diseño de autómatas finitos (Modelos de Moore y Mealy)*: [Acceder al artículo en PDF](https://dialnet.unirioja.es/descarga/articulo/4322379.pdf)
---

## 📂 Estructura de la Carpeta `unidad 2`

```text
📁 unidad 2
 ┣ 📜 README.md      # Portada, mapa conceptual, índice y conclusiones de la Unidad 2
 ┣ 📓 semana-5.md    # Selección y codificación de datos (MUX, DEMUX, BCD-7seg)
 ┣ 📒 semana-7.md    # Lógica secuencial, latches, tiempos de reloj y NE555 astable
 ┣ 📘 semana-8.md    # Flip-flops D, JK y T, entradas asíncronas y conversión
 ┗ 📗 semana-9.md    # Máquinas de estados finitos (Moore y Mealy) y diseño sincrónico
```

---

<div align="center">

| [🏠 Portada Principal](../README.md) | [Comenzar: Semana 5 ➡](semana-5.md) |
| :--- | ---: |

</div>
