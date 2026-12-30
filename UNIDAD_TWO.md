# 📘 Diseño de Circuitos — Cuaderno de síntesis

**Carrera de Computación · Universidad Nacional de Loja · Ciclo 2 · Septiembre 2026 – marzo 2027**
**Docente:** Luis Sinche Cueva

# Unidad 1 · Lógica combinacional

> **Combinacional:** la salida depende solo de las entradas presentes.

## Semana 5

### Selección y codificación de datos

**Definiciones clave**

- **Bloque funcional:** circuito combinacional ya armado que cumple una tarea específica.
- **Decodificador:** recibe un número binario y activa una sola salida, la que le corresponde.
- **Codificador:** hace lo inverso; entrega el número binario de la entrada activada.
- **Multiplexor (MUX):** elige una de varias entradas y la envía a una única salida.
- **Demultiplexor (DEMUX):** envía un dato de entrada a una de varias salidas.
- **Líneas de selección:** bits que indican qué entrada o salida se usa.
- **Habilitación (enable):** entrada que enciende o apaga todo el bloque.
- **Activo en bajo:** la señal actúa cuando vale 0.
- **BCD:** código que representa cada dígito decimal con 4 bits.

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

**Decodificador y codificador: operaciones inversas** (ejemplo con la posición 2)

```mermaid
flowchart LR
    N["Número 10"] --> DEC["Decodificador 2 a 4"] --> L["Solo Y2 = 1"]
    T["Solo I2 = 1"] --> COD["Codificador 4 a 2"] --> M["Número 10"]
```

**Para recordar:**
- Un decodificador de `n` entradas tiene `2ⁿ` salidas.
- El codificador con **prioridad** atiende la entrada de mayor número.
- **Display:** ánodo común enciende con 0 (74LS47); cátodo común enciende con 1 (74LS48).
- 74LS138, 74LS148 y 74LS47 usan salidas **activas en bajo**.

**Segmentos del display:**

```text
<img width="1004" height="625" alt="image" src="https://github.com/user-attachments/assets/700d5a94-1612-4915-b82c-7753749499d0" />

```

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

**Definiciones clave**

- **Bit:** unidad mínima de información (0 o 1).
- **Estado:** valor que el circuito tiene guardado en un momento dado (Q).
- **Biestable:** circuito con dos estados estables; puede guardar 1 bit.
- **Latch:** biestable que responde al nivel de sus entradas.
- **Set / Reset:** poner Q en 1 / poner Q en 0.
- **Estado prohibido:** combinación de entradas que deja a Q y Q' sin ser opuestas.
- **Señal de reloj:** onda periódica que marca el ritmo del circuito.
- **Diagrama de tiempos:** gráfico que muestra cómo cambian las señales.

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

**La señal de reloj**

```text
         |<-- tH -->|<-- tL -->|
         ┌──────────┐          ┌──────────┐
CLK ─────┘          └──────────┘          └─────
         |<------- T (periodo) ------->|
```

`tH` es el tiempo en alto y `tL` el tiempo en bajo.

**Generador de reloj con NE555**

```mermaid
flowchart LR
    RC["R1, R2 y C: fijan los tiempos"] --> T["NE555 astable"] --> CLK["Señal de reloj"] --> L["EN del latch"]
```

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

**Definiciones clave**

- **Flip-flop:** biestable que cambia su salida solo en el flanco del reloj.
- **Flanco:** instante en que el reloj cambia de 0 a 1 (subida ↑) o de 1 a 0 (bajada ↓).
- **Tabla característica:** indica el próximo estado según las entradas.
- **Tabla de excitación:** indica qué entradas se necesitan para lograr un cambio de estado.
- **Entradas síncronas:** actúan junto con el reloj (D, J, K, T).
- **Entradas asíncronas:** actúan de inmediato (PRE, CLR).
- **Q y Q⁺:** estado actual y estado siguiente.

**Latch frente a flip-flop D** (misma señal, ambos inician en 0)

```text
           1     2     3     4     5     6     7     8   
               ┌───────────┐           ┌───────────┐
CLK      ──────┘           └───────────┘           └─────
          ───────────┐           ┌───────────┐
D                    └───────────┘           └───────────
               ┌─────┐                 ┌─────┐
Q latch  ──────┘     └─────────────────┘     └───────────
               ┌─────────────────────────────────────────
Q f-f    ──────┘
```

El latch sigue a D mientras CLK = 1; el flip-flop solo copia D cuando CLK sube.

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

**Cronograma** (cada número es un flanco; Q muestra el valor después de él):

```text
           1     2     3     4     5     6     7     8   
          ─────┐           ┌───────────
J              └───────────┘
          ─────┐     ┌─────┐     ┌─────
K              └─────┘     └─────┘
          ───────────┐     ┌─────┐
Q                    └─────┘     └─────
```

---

## Semana 9

### Circuitos sincrónicos y máquinas de estados

En un circuito **sincrónico** todos los flip-flops comparten el reloj. El **estado** es lo que el circuito recuerda.

**Definiciones clave**

- **Máquina de estados finitos (FSM):** modelo de un circuito con un número limitado de estados.
- **Transición:** paso de un estado a otro según la entrada.
- **Diagrama de estados:** dibujo con los estados (círculos) y las transiciones (flechas).
- **Tabla de estados:** la información del diagrama organizada en filas.
- **Asignación de estados:** dar un código binario a cada estado.
- **Ecuaciones de entrada:** expresiones que alimentan a los flip-flops.
- **Solapamiento:** el final de una secuencia detectada sirve como inicio de otra.

**Estructura general**

```mermaid
flowchart LR
    X["Entrada X"] --> C["Lógica combinacional"]
    C --> FF["Flip-flops (estado)"]
    CLK["Reloj"] --> FF
    FF --> C
    C --> Z["Salida Z"]
```

| | Moore | Mealy |
|---|---|---|
| La salida depende de | El estado | El estado y la entrada |
| Salida en el diagrama | Dentro del estado | En la flecha |
| Cantidad de estados | Suele ser mayor | Suele ser menor |

**Ejemplo visual de Moore:** la salida vale 1 si han llegado una cantidad impar de unos.

```mermaid
stateDiagram-v2
    direction LR
    state "Par, Z=0" as P
    state "Impar, Z=1" as I
    [*] --> P
    P --> P : X=0
    P --> I : X=1
    I --> I : X=0
    I --> P : X=1
```

**Pasos de diseño**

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

## ❓ Dudas pendientes

- [ ] 
- [ ] 

## 📚 Referencias

- Sinche Cueva, L. D. (2026). *Sílabo y material de clase de Diseño de Circuitos*. Universidad Nacional de Loja.
- Carpinelli, J. D. (2023). *An Animated Introduction to Digital Logic Design*. New Jersey Institute of Technology.

## 🤖 Declaración de uso de IA

Se utilizó Claude (Anthropic) para sintetizar los contenidos, crear los diagramas y proponer los ejercicios.
**Verificación realizada por el estudiante:** _(completar)_
