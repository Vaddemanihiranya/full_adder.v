# Full Adder using Verilog HDL

This project implements a Full Adder using Verilog HDL.

## Features
- Performs binary addition
- Generates Sum and Carry outputs

## Verilog Code

```verilog
module full_adder(
    input A,
    input B,
    input Cin,
    output Sum,
    output Cout
);

assign Sum = A ^ B ^ Cin;
assign Cout = (A & B) | (B & Cin) | (A & Cin);

endmodule
```

## Tools Used
- Verilog HDL
- Xilinx Vivado / ModelSim

## Author
Hiranya Reddy
