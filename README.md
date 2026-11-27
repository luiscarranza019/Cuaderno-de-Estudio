<div align="center">

# UNIVERSIDAD NACIONAL DE LOJA

### Facultad de la Energía, las Industrias y los Recursos Naturales No Renovables

</div>

## ⚡ Cuaderno Digital: Diseño de Circuitos

> **Unidad 1:** Análisis de lógica combinacional con diseño clásico · **Unidad 2:** Análisis de la lógica secuencial con diseño clásico

## 🏛 Ficha Técnica Institucional

| Parámetro | Detalle Académico |
| :--- | :--- |
| **Estudiante** | **Luis Anderson Carranza Quispe** |
| **Docente** | Ing. Luis Darío Sinche Cueva, Mg. |
| **Carrera** | Carrera de Computación |
| **Ciclo** | Segundo Ciclo «A» |
| **Asignatura** | Diseño de Circuitos |
| **Resultado de Aprendizaje (U1)** | Diseña e implementa circuitos combinacionales básicos utilizando técnicas de diseño clásico. |
| **Resultado de Aprendizaje (U2)** | Diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico. |

## 🎯 Enfoque Metodológico

* **Rigor y claridad:** Conceptos formales explicados de forma intuitiva, estructurada y aplicada.
* **Estructura navegable:** Organización modular por unidades y semanas, con índices rápidos, tablas de verdad/excitación y diagramas.
* **Proyección a hardware:** Conexión constante con simulación en **Logisim-evolution**, circuitos integrados **TTL 74LS** y la tarjeta FPGA **Digilent Basys 3**.

---

## 📘 Unidad 1: Análisis de Lógica Combinacional con Diseño Clásico

| Semana | Eje Temático | Contenidos Principales | Acceso |
| :---: | :--- | :--- | :---: |
| **01** | **Sistemas Numéricos, Códigos y Compuertas** | Niveles de voltaje en 74LS, margen de ruido, conversiones (Bin/Oct/Hex), complemento a dos, desbordamiento, códigos BCD, Gray, ASCII, las 7 compuertas lógicas y chip 74LS08. | **[Semana 1 ➔](unidad%201/semana-1.md)** |
| **02** | **Álgebra de Boole y Formas Canónicas** | Equivalencia circuito-expresión, postulados de Huntington, principio de dualidad, teoremas booleanos, leyes de De Morgan, minitérminos ($m_i$), maxitérminos ($M_i$), SOP, POS y costo en CI. | **[Semana 2 ➔](unidad%201/semana-2.md)** |
| **03** | **Mapas de Karnaugh, Indiferentes y NAND/NOR** | Adyacencia y orden Gray, mapas de 3 y 4 variables, implicantes primos esenciales, condiciones indiferentes (*don't care* `X`), redes universales NAND/NOR y proyecto Basys 3. | **[Semana 3 ➔](unidad%201/semana-3.md)** |
| **04** | **Circuitos Aritméticos y Arquitectura ALU** | Suma por columnas, diseño de semisumador y sumador completo, sumador en cascada de 4 bits (*ripple carry*), retardo de propagación, resta con XOR, detección de *overflow* y comparador. | **[Semana 4 ➔](unidad%201/semana-4.md)** |

### 🔹 Conclusiones por Semana (Unidad 1)

* **Semana 1 (Sistemas Numéricos y Compuertas):**
  Comprendí que las señales digitales no son valores matemáticos exactos sino rangos de voltaje protegidos por márgenes de ruido en la familia 74LS. Asimismo, asimilé el valor del complemento a dos, el cual permite ejecutar sustracciones reutilizando la arquitectura de un sumador.
* **Semana 2 (Álgebra de Boole y Formas Canónicas):**
  Verifiqué que la tabla de verdad constituye la especificación inequívoca de un diseño. El dominio de los teoremas de Boole, las leyes de De Morgan y las formas canónicas (SOP y POS) demostró que la simplificación analítica reduce de forma directa la cantidad de circuitos integrados físicos en el montaje.
* **Semana 3 (Mapas de Karnaugh, Indiferentes y NAND/NOR):**
  El método visual de Karnaugh, fundamentado en la adyacencia del código Gray, garantiza la obtención de expresiones mínimas evitando términos redundantes. Además, la incorporación de condiciones indiferentes (*Don't Care*) y la universalidad de las compuertas NAND/NOR optimizan costos al permitir implementar cualquier lógica con una única familia de componentes.
* **Semana 4 (Circuitos Aritméticos y ALU):**
  Integré los bloques combinacionales para dar respuesta al procesamiento aritmético binario. Mediante el semisumador, el sumador completo en cascada (*Ripple Carry*), la detección de desbordamiento ($V = C_3 \oplus C_4$) y la conmutación suma/resta con inversores XOR, establecí las bases estructurales que conforman la Unidad Aritmético-Lógica (ALU) de un procesador.

### 🎓 Conclusión General de la Unidad 1

> El recorrido por esta primera unidad me permitió consolidar una visión integral del diseño digital clásico: todo sistema computacional complejo se fundamenta en decisiones lógicas elementales gobernadas por leyes algebraicas rigurosas. La transición metodológica desde el enunciado verbal hacia la tabla de verdad, su reducción óptima mediante mapas de Karnaugh y su posterior implementación en compuertas universales o bloques modulares aritméticos evidencia que el diseño digital busca permanentemente el equilibrio entre simplicidad matemática, costo de hardware, velocidad de propagación y confiabilidad operativa.

---

## 🔁 Unidad 2: Análisis de la Lógica Secuencial con Diseño Clásico

> 📂 **[Abrir Portada Completa de la Unidad 2 ➔](unidad%202/README.md)**

| Semana | Eje Temático | Contenidos Principales | Acceso |
| :---: | :--- | :--- | :---: |
| **05** | **Selección y Codificación de Datos** | Multiplexor (MUX), demultiplexor (DEMUX), codificador binario y de prioridad, decodificador, display de siete segmentos (BCD), expansión de bloques e implementación universal con multiplexor. | **[Semana 5 ➔](unidad%202/semana-5.md)** |
| **07** | **Análisis de la Lógica Secuencial** | Realimentación y memoria, latch SR (NOR y NAND), estado prohibido y condición de carrera, latch D, señal de reloj, ciclo de trabajo, diagramas de tiempos, $t_{su}$, $t_h$, $t_{pd}$ y NE555 en modo astable. | **[Semana 7 ➔](unidad%202/semana-7.md)** |
| **08** | **Flip-Flops Disparados por Flanco** | Disparo por flanco de subida y bajada, flip-flops D, JK y T, entradas asíncronas (*Preset* y *Clear*), tablas característica y de excitación, cronogramas y conversión entre tipos. | **[Semana 8 ➔](unidad%202/semana-8.md)** |
| **09** | **Circuitos Secuenciales Sincrónicos y FSM** | Estados y flip-flops ($2^n$), máquinas de estados finitos (modelos de Moore y de Mealy), procedimiento sistemático de diseño secuencial en 6 pasos, mapas de Karnaugh y detector de secuencia `101`. | **[Semana 9 ➔](unidad%202/semana-9.md)** |

### 🔹 Conclusiones por Semana (Unidad 2)

* **Semana 5 (Selección y Codificación de Datos):**
  Comprendí cómo los bloques MSI (MUX, DEMUX, codificadores y decodificadores) permiten encaminar buses y convertir códigos sin cablear compuertas sueltas, destacando la capacidad del multiplexor para materializar cualquier función lógica directamente desde su tabla de verdad y el gobierno de displays de siete segmentos en código BCD.
* **Semana 7 (Análisis de la Lógica Secuencial):**
  Asimilé cómo la realimentación otorga memoria de un bit a un circuito digital. El análisis del estado prohibido en el latch SR, la transparencia controlada del latch D, las restricciones temporales ($t_{su}$, $t_h$, $t_{pd}$) y la generación de pulsos con el temporizador NE555 astable evidenciaron la importancia crítica de la sincronización.
* **Semana 8 (Flip-Flops Disparados por Flanco):**
  Verifiqué por qué el disparo por flanco de subida o bajada elimina los cambios indeseados de los latches y hace predecible a un sistema digital complejo. El dominio de las tablas característica y de excitación de los flip-flops D, JK y T, sus entradas asíncronas y las conversiones entre tipos me proporcionó la base exacta del diseño secuencial.
* **Semana 9 (Circuitos Secuenciales Sincrónicos y FSM):**
  Integré la lógica combinacional y los flip-flops en el diseño formal de máquinas de estados finitos. Comparar los modelos de Moore y de Mealy y recorrer paso a paso el diseño del detector de secuencia `101` demostró cómo transformar un requerimiento dependiente de la historia en un circuito sincrónico mínimo y verificable.

### 🎓 Conclusión General de la Unidad 2

> El recorrido por la segunda unidad consolidó la transición desde redes combinacionales puras hacia circuitos digitales con memoria y estado. Al dominar los bloques funcionales MSI, la sincronización mediante señal de reloj, los flip-flops disparados por flanco y el diseño estructurado de máquinas de estados finitos de Moore y de Mealy, comprobé que el comportamiento temporal de cualquier controlador digital puede modelarse, minimizarse e implementarse de forma rigurosa y predecible.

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

## 🛠 Herramientas de Trabajo

```text
[ Logisim-evolution ] ──► Simulación lógica esquemática (Norma ANSI/IEEE)
          │
          ▼
[ Familia TTL 74LS  ] ──► Validación física en protoboard (7400, 7404, 7408, 7432, 7447/48, 7474, 7476, 7483, 7485, 74138, 74151, NE555)
          │
          ▼
[ FPGA Basys 3      ] ──► Implementación del Proyecto Integrador (16 SW, 5 BTN, 16 LED, 4 Display)
```

## 📂 Estructura de Archivos

```text
📦 Cuaderno-de-Estudio
 ┣ 📜 README.md          # Portada institucional, índice general y conclusiones
 ┣ 📁 unidad 1/          # Unidad 1: Análisis de lógica combinacional con diseño clásico
 ┃  ┣ 📘 semana-1.md     # Sistemas numéricos, códigos y compuertas lógicas
 ┃  ┣ 📗 semana-2.md     # Álgebra de Boole, formas canónicas y simplificación
 ┃  ┣ 📙 semana-3.md     # Mapas de Karnaugh, condiciones indiferentes y NAND/NOR
 ┃  ┗ 📕 semana-4.md     # Circuitos aritméticos combinacionales y ALU
 ┗ 📁 unidad 2/          # Unidad 2: Análisis de la lógica secuencial con diseño clásico
    ┣ 📜 README.md       # Portada, mapa conceptual, índice y conclusiones de la Unidad 2
    ┣ 📓 semana-5.md     # Selección y codificación de datos (MUX, DEMUX, BCD-7seg)
    ┣ 📒 semana-7.md     # Lógica secuencial, latches, reloj y temporizador NE555
    ┣ 📘 semana-8.md     # Flip-flops D, JK y T, entradas asíncronas y conversión
    ┗ 📗 semana-9.md     # Máquinas de estados finitos (Moore y Mealy) y diseño sincrónico
```

---

<div align="center">

| 🏠 Inicio | [Unidad 1: Semana 1 ➡](unidad%201/semana-1.md) | [Unidad 2: Portada ➡](unidad%202/README.md) |
| :--- | :---: | ---: |

</div>
