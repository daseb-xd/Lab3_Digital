# Laboratorio 3 — Electrónica Digital I

Laboratorio #3 de la asignatura **Electrónica Digital I** (2026-2).
Diseño paso a paso en Verilog de un **PWM de 4 bits**.

## Video

[![Ver video](https://img.youtube.com/vi/wJ73tGrLLRk/hqdefault.jpg)](https://www.youtube.com/watch?v=wJ73tGrLLRk)

## Contenido

- [Funcionamiento](#funcionamiento)
- [Diseño paso a paso](#diseño-paso-a-paso)
  - [Paso 1 — Contador de 4 bits](#paso-1--contador-de-4-bits)
  - [Paso 2 — Comparador](#paso-2--comparador)
  - [Paso 3 — Módulo PWM](#paso-3--módulo-pwm)
  - [Paso 4 — Testbench](#paso-4--testbench)
- [Resultados](#resultados)
  - [Testbench](#testbench)
  - [GTKWave](#gtkwave)

## Funcionamiento

Un PWM de 4 bits se construye con un contador que recorre los valores de 0 a 15 y un comparador que lo compara con el valor de ciclo útil `duty[3:0]`. La salida `pwm` permanece en alto mientras el contador sea menor que `duty`, por lo que el ciclo útil es `duty / 16`.

---

## Diseño paso a paso

### Paso 1 — Contador de 4 bits

Contador ascendente de 0 a 15 que se reinicia al desbordarse y marca el período de la señal PWM.

```verilog
// Código del contador de 4 bits

```

### Paso 2 — Comparador

Compara el valor del contador con `duty[3:0]` para decidir el estado de la salida.

```verilog
// Código del comparador

```

### Paso 3 — Módulo PWM

Módulo principal que une el contador y el comparador.

```verilog
// Código del módulo PWM

```

### Paso 4 — Testbench

Testbench que genera el reloj, aplica distintos valores de `duty` y guarda las formas de onda.

```verilog
// Código del testbench

```

---

## Resultados

### Testbench

<!-- ![Testbench del PWM](img/testbench-pwm.png) -->

### GTKWave

<!-- ![Formas de onda del PWM en GTKWave](img/gtkwave-pwm.png) -->
