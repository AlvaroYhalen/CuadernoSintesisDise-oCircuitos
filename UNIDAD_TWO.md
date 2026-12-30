# 📘 Diseño de Circuitos — Cuaderno de síntesis

**Carrera de Computación · Universidad Nacional de Loja · Ciclo 2 · Septiembre 2026 – marzo 2027**
**Docente:** Luis Sinche Cueva

## 🗂️ Índice

| Unidad | Semana | Tema |
|---|---|---|
| 1. Lógica combinacional | [1](#semana-1) | Sistemas numéricos y compuertas |
| | [2](#semana-2) | Álgebra de Boole y formas canónicas |
| | [3](#semana-3) | Mapas de Karnaugh y universalidad |
| | [4](#semana-4) | Circuitos aritméticos |
| | [5](#semana-5) | Selección y codificación de datos |
| 2. Lógica secuencial | [7](#semana-7) | Latches y reloj |
| | [8](#semana-8) | Flip-flops |
| | [9](#semana-9) | Máquinas de estados |
| | [10](#semana-10) | Contadores y registros |

> Las semanas 6 y 11 son de repaso y evaluación, por lo que no tienen tema nuevo.

```mermaid
flowchart LR
    A["Números y compuertas"] --> B["Boole y Karnaugh"] --> C["Bloques combinacionales"]
    C --> D["Latches"] --> E["Flip-flops"] --> F["Máquinas de estados"] --> G["Contadores y registros"]
```

---

# Unidad 1 · Lógica combinacional

> **Combinacional:** la salida depende solo de las entradas presentes.

## Semana 1

### Sistemas numéricos, códigos y compuertas

| Sistema / código | Idea clave |
|---|---|
| Binario | Base 2 (0 y 1) |
| Octal | Base 8; cada dígito equivale a 3 bits |
| Hexadecimal | Base 16 (0–9, A–F); cada dígito equivale a 4 bits |
| Complemento a 2 | Representa negativos: invertir los bits y sumar 1 |
| BCD | Cada dígito decimal se escribe con 4 bits |
| Gray | Entre valores consecutivos cambia un solo bit |
| ASCII | Código numérico para caracteres |

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---|---|-----|----|------|-----|-----|------|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

**NOT** invierte la entrada: 0 → 1 y 1 → 0.

### ✏️ Ejercicio: convertir 45

```mermaid
flowchart LR
    D["45 decimal"] --> B["101101 binario"]
    B --> O["101 101 → 55 octal"]
    B --> H["0010 1101 → 2D hex"]
    B --> G["111011 Gray"]
    D --> BCD["0100 0101 BCD"]
```

**−45 en complemento a 2 (8 bits):** `00101101` → invertir `11010010` → sumar 1 → **`11010011`**

---

## Semana 2

### Álgebra de Boole y formas canónicas

| Ley | Expresión |
|---|---|
| Identidad | `A + 0 = A` · `A · 1 = A` |
| Complemento | `A + A' = 1` · `A · A' = 0` |
| Idempotencia | `A + A = A` · `A · A = A` |
| Absorción | `A + A·B = A` |
| Distributiva | `A·(B + C) = A·B + A·C` |
| De Morgan | `(A·B)' = A' + B'` · `(A+B)' = A'·B'` |

- **Minitérmino:** producto (AND) con todas las variables; vale 1 en una sola fila.
- **Maxitérmino:** suma (OR) con todas las variables; vale 0 en una sola fila.
- **Suma de productos (Σm):** se toman las filas donde F = 1.
- **Producto de sumas (ΠM):** se toman las filas donde F = 0.

```mermaid
flowchart LR
    E["Enunciado"] --> T["Tabla de verdad"] --> C["Forma canónica"] --> S["Simplificación"] --> Q["Circuito"]
```

### ✏️ Ejercicio: simplificar F(A,B,C) = Σm(1, 3, 6, 7)

```text
F = A'B'C + A'BC + ABC' + ABC
  = A'C(B' + B) + AB(C' + C)
  = A'C + AB
```

```mermaid
flowchart LR
    A((A)) --> N["NOT"] --> G1["AND"]
    C((C)) --> G1
    A --> G2["AND"]
    B((B)) --> G2
    G1 --> O["OR"]
    G2 --> O
    O --> F((F))
```

---

## Semana 3

### Mapas de Karnaugh y universalidad

El **mapa K** ordena la tabla de verdad en código Gray para ver qué términos se pueden unir.

- Agrupar unos en bloques de 1, 2, 4, 8… lo más grandes posible.
- Los bordes del mapa se conectan entre sí.
- Una **X** (condición indiferente) se usa solo si ayuda a agrandar un grupo.
- **NAND y NOR son universales:** con una sola de ellas se construye cualquier circuito.

### ✏️ Ejercicio: F = Σm(0, 2, 5, 7, 8, 10) + d(13, 15)

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| **00** | 🟦 1 | 0 | 0 | 🟦 1 |
| **01** | 0 | 🟩 1 | 🟩 1 | 0 |
| **11** | 0 | 🟩 X | 🟩 X | 0 |
| **10** | 🟦 1 | 0 | 0 | 🟦 1 |

🟦 cuatro esquinas → `B'D'`  🟩 bloque central → `BD`

**F = B'D' + BD** (es decir, B XNOR D)

Solo con NAND:

```mermaid
flowchart LR
    B((B)) --> NB["NAND como NOT"]
    D((D)) --> ND["NAND como NOT"]
    NB --> G1["NAND"]
    ND --> G1
    B --> G2["NAND"]
    D --> G2
    G1 --> G3["NAND"]
    G2 --> G3
    G3 --> F((F))
```

---

## Semana 4

### Circuitos aritméticos

| Bloque | Qué hace | Ecuaciones |
|---|---|---|
| Semisumador | Suma 2 bits | `S = A ⊕ B` · `C = A·B` |
| Sumador completo | Suma 2 bits y el acarreo de entrada | `S = A ⊕ B ⊕ Cin` · `Cout = A·B + Cin·(A ⊕ B)` |
| Sumador paralelo | Encadena sumadores completos | El acarreo se propaga (genera retardo) |
| Restador | `A − B = A + B' + 1` | Complemento a 2 |
| Comparador | Indica `A > B`, `A = B` o `A < B` | Compara desde el bit más significativo |

### ✏️ Ejercicio: sumar 1011 + 0110 (11 + 6)

```mermaid
flowchart RL
    F0["Bit 0: 1+0<br/>S=1"] -- "C=0" --> F1["Bit 1: 1+1<br/>S=0"]
    F1 -- "C=1" --> F2["Bit 2: 0+1<br/>S=0"]
    F2 -- "C=1" --> F3["Bit 3: 1+0<br/>S=0"]
    F3 -- "C=1" --> C4["Acarreo final = 1"]
```

**Resultado:** `10001` = 17 ✅

---

## Semana 5

### Selección y codificación de datos

| Bloque | Función | Ejemplo cotidiano | Integrado |
|---|---|---|---|
| Decodificador | Número → una línea | Botón de ascensor | 74LS138 |
| Codificador | Línea → número | Teclado | 74LS148 |
| Multiplexor (MUX) | Varias entradas → una salida | Canales de TV | 74LS151 / 74LS153 |
| Demultiplexor (DEMUX) | Una entrada → varias salidas | Cartero y buzones | 74LS138 |
| BCD a 7 segmentos | Número → dígito visible | Display | 74LS47 / 74LS48 |

```mermaid
flowchart LR
    subgraph MUX["MUX: varias a una"]
        I0((I0)) --> M["MUX 4:1"]
        I1((I1)) --> M
        I2((I2)) --> M
        I3((I3)) --> M
        M --> Y((Y))
    end
    subgraph DEMUX["DEMUX: una a varias"]
        E((D)) --> X["DEMUX 1:4"]
        X --> Y0((Y0))
        X --> Y1((Y1))
        X --> Y2((Y2))
        X --> Y3((Y3))
    end
```

**Para recordar:**
- Un decodificador de `n` entradas tiene `2ⁿ` salidas.
- El codificador con **prioridad** atiende la entrada de mayor número.
- **Display:** ánodo común enciende con 0 (74LS47); cátodo común enciende con 1 (74LS48).
- 74LS138, 74LS148 y 74LS47 usan salidas **activas en bajo**.

### ✏️ Ejercicio: H(A,B,C) = Σm(2, 3, 4, 7) con un MUX 4:1

Se usan A y B como selectores, y C entra por los datos.

| A B | H con C=0 | H con C=1 | Entrada |
|---|---|---|---|
| 00 | 0 | 0 | `I0 = 0` |
| 01 | 1 | 1 | `I1 = 1` |
| 10 | 1 | 0 | `I2 = C'` |
| 11 | 0 | 1 | `I3 = C` |

```mermaid
flowchart LR
    Z["0"] -->|I0| M["MUX 4:1"]
    U["1"] -->|I1| M
    NC["C'"] -->|I2| M
    C["C"] -->|I3| M
    S["A, B (selectores)"] --> M
    M --> H((H))
```

---

# Unidad 2 · Lógica secuencial

> **Secuencial:** la salida depende de las entradas y del estado guardado (tiene memoria).

## Semana 7

### Latches y señal de reloj

La **realimentación** (la salida vuelve a la entrada) permite guardar 1 bit.

```mermaid
flowchart LR
    R((R)) --> N1["NOR"]
    S((S)) --> N2["NOR"]
    N1 --> Q(("Q"))
    N2 --> NQ(("Q'"))
    N1 -.-> N2
    N2 -.-> N1
```

| S | R | Latch SR (NOR) |
|---|---|---|
| 0 | 0 | Memoria |
| 1 | 0 | Set (Q = 1) |
| 0 | 1 | Reset (Q = 0) |
| 1 | 1 | ⛔ Prohibido |

- **Latch con NAND:** igual idea, pero sus entradas se activan con 0.
- **Latch D:** con `EN = 1` copia D; con `EN = 0` retiene. No tiene estado prohibido.
- **Reloj:** `f = 1/T` y ciclo de trabajo `D = tH / T × 100 %`.
- **Tiempos:** establecimiento (dato estable antes), mantenimiento (estable después) y propagación (retardo de la salida).
- **NE555 astable:** genera el reloj, con `f = 1,44 / ((R1 + 2·R2)·C)`.

### ✏️ Ejercicio: seguir un latch D (inicia en Q = 0)

```text
           1     2     3     4     5     6     7     8   
               ┌───────────┐           ┌───────────┐
EN       ──────┘           └───────────┘           └─────
          ───────────┐     ┌─────┐     ┌───────────┐
D                    └─────┘     └─────┘           └─────
               ┌─────┐                 ┌─────────────────
Q        ──────┘     └─────────────────┘
```

Q copia a D mientras EN = 1 (intervalos 2, 3, 6 y 7) y retiene en los demás.

---

## Semana 8

### Flip-flops disparados por flanco

Un **latch** responde por nivel. Un **flip-flop** cambia solo en el flanco del reloj (subida ↑ o bajada ↓).

| Tipo | Ecuación | Comportamiento |
|---|---|---|
| D | `Q⁺ = D` | Copia el dato |
| JK | `Q⁺ = J·Q' + K'·Q` | 00 memoria · 01 reset · 10 set · 11 conmuta |
| T | `Q⁺ = T ⊕ Q` | Con T = 1 conmuta |

**Tabla de excitación** (qué entrada se necesita para cada cambio; X = no importa):

| Q → Q⁺ | D | J K | T |
|---|---|---|---|
| 0 → 0 | 0 | 0 X | 0 |
| 0 → 1 | 1 | 1 X | 1 |
| 1 → 0 | 0 | X 1 | 1 |
| 1 → 1 | 1 | X 0 | 0 |

**Entradas asíncronas:** `PRE` pone Q = 1 y `CLR` pone Q = 0 **sin esperar al reloj** (suelen activarse con 0).

### ✏️ Ejercicio: flip-flop JK (inicia en Q = 0)

| Flanco ↑ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| J K | 1 1 | 0 0 | 0 1 | 1 0 | 1 1 |
| Acción | Conmuta | Memoria | Reset | Set | Conmuta |
| **Q** | **1** | **1** | **0** | **1** | **0** |

---

## Semana 9

### Circuitos sincrónicos y máquinas de estados

En un circuito **sincrónico** todos los flip-flops comparten el reloj. El **estado** es lo que el circuito recuerda.

| | Moore | Mealy |
|---|---|---|
| La salida depende de | El estado | El estado y la entrada |
| Salida en el diagrama | Dentro del estado | En la flecha |
| Cantidad de estados | Suele ser mayor | Suele ser menor |

```mermaid
flowchart LR
    A["Enunciado"] --> B["Diagrama de estados"] --> C["Tabla de estados"] --> D["Asignación binaria"] --> E["Excitación"] --> F["Karnaugh"] --> G["Circuito"]
```

### ✏️ Ejercicio: detector de la secuencia 011 (Mealy, flip-flops D)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0
    S0 --> S0 : 1 / 0
    S0 --> S1 : 0 / 0
    S1 --> S1 : 0 / 0
    S1 --> S2 : 1 / 0
    S2 --> S1 : 0 / 0
    S2 --> S0 : 1 / 1
```

*Las flechas se leen como `X / Z`.*

| Estado (Q1Q0) | X = 0 → Q⁺ / Z | X = 1 → Q⁺ / Z |
|---|---|---|
| S0 = 00 | 01 / 0 | 00 / 0 |
| S1 = 01 | 01 / 0 | 10 / 0 |
| S2 = 10 | 01 / 0 | 00 / 1 |

Usando el estado 11 como indiferente: **D1 = Q0·X** · **D0 = X'** · **Z = Q1·X**

**Prueba:** `X = 0 1 1 0 0 1 1 1` → `Z = 0 0 1 0 0 0 1 0` ✅

---

## Semana 10

### Contadores y registros de desplazamiento

| Elemento | Idea clave |
|---|---|
| Contador asíncrono | Cada flip-flop activa al siguiente; el retardo se acumula |
| Contador síncrono | Todos usan el mismo reloj; es más rápido y predecible |
| Módulo N | Recorre N estados (0 a N−1) |
| Registro | Grupo de flip-flops que guarda varios bits |
| Registro de desplazamiento | Mueve los bits una posición por pulso |

| Registro | Entrada → Salida |
|---|---|
| SISO | Serie → Serie |
| SIPO | Serie → Paralelo |
| PISO | Paralelo → Serie |
| PIPO | Paralelo → Paralelo |

```mermaid
flowchart LR
    IN((Dato serie)) --> A["FF D"] --> B["FF D"] --> C["FF D"] --> D["FF D"] --> OUT((Salida serie))
    CLK((CLK)) -.-> A
    CLK -.-> B
    CLK -.-> C
    CLK -.-> D
```

### ✏️ Ejercicio: contador síncrono módulo 5 (flip-flops D)

```mermaid
stateDiagram-v2
    direction LR
    000 --> 001
    001 --> 010
    010 --> 011
    011 --> 100
    100 --> 000
```

| Q2 Q1 Q0 | Siguiente (D2 D1 D0) |
|---|---|
| 000 | 001 |
| 001 | 010 |
| 010 | 011 |
| 011 | 100 |
| 100 | 000 |

Con 101, 110 y 111 como indiferentes: **D2 = Q1·Q0** · **D1 = Q1 ⊕ Q0** · **D0 = Q2'·Q0'**

Si cae en un estado no usado, regresa solo a la cuenta: 101 → 010, 110 → 010, 111 → 100.

---

## ❓ Dudas pendientes

- [ ] 
- [ ] 

## 📚 Referencias

- Sinche Cueva, L. D. (2026). *Sílabo y material de clase de Diseño de Circuitos*. Universidad Nacional de Loja.
- Carpinelli, J. D. (2023). *An Animated Introduction to Digital Logic Design*. New Jersey Institute of Technology.

## 🤖 Declaración de uso de IA

Se utilizó Claude (Anthropic) para sintetizar los contenidos, crear los diagramas y proponer los ejercicios.
**Verificación realizada por el estudiante:** _(completar)_
