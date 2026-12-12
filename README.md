# Laboratorio 3 — Electrónica Digital I

Laboratorio #3 de la asignatura **Electrónica Digital I** (2026-2).
Diseño paso a paso en Verilog de un **PWM de 4 bits**.

Integrantes:
-Daniel Jiménez
-Taizoo Ávila
-Sebastian Poveda

## Video

[![Ver video](https://img.youtube.com/vi/OgCjWzaqi6o/hqdefault.jpg)](https://youtu.be/OgCjWzaqi6o)

## Contenido

- [Funcionamiento](#funcionamiento)
- [Módulos de verilog](#módulos-de-verilog)
  - [Módulo 1 — Divisor de frecuencia](#módulo-1--divisor-de-frecuencia)
  - [Módulo 2 — Contador de 4 bits](#módulo-2--contador-de-4-bits)
  - [Módulo 3 — Comparador](#modulo-3--comparador)

## Funcionamiento

Un PWM de 4 bits se construye con un contador que recorre los valores de 0 a 15 y un comparador que lo compara con el valor de ciclo útil `duty[3:0]`. La salida `pwm` permanece en alto mientras el contador sea menor que `duty`, por lo que el ciclo útil es `duty / 16`.

---

## Módulos de verilog

### Módulo 1 — Divisor de frecuencia

Reduce la frecuencia del clk de 50MHz de la FPGA para que sea visible el cambio del led.

```verilog
module Div(
input clk,
output clkd
);

reg[5:0] count = {6{1'b0}};

always @(posedge clk) begin
count <= count + 1;
end

assign clkd = count[5];

endmodule
```

### Módulo 2 — Contador de 4 bits

Contador ascendente de 0 a 15 que se reinicia al desbordarse y marca el período de la señal PWM (utiliza el clk dividido).

```verilog
module counter (
input clk,
output reg [3:0] Q = 4'b0000
);

always @(posedge clk)begin
Q <= Q + 1;
end
endmodule
```

### Módulo 3 — Comparador

Compara el valor del contador con `duty[3:0]` para así botar 1 cuando duty sea mayor, dando como salida un PWM.

```verilog
module comparator (
input clk,
input [3:0] duty,
output reg PWM
);

wire [3:0] count;
wire clkd;

Div div (clk, clkd);
counter counterrr (clkd, count);

always @(*)
begin
if (count < duty)
PWM <= 1;
else
PWM <= 0;
end
endmodule
```


