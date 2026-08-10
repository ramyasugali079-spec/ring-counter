# 4-Bit Ring Counter using Verilog

## Description

This project implements a 4-bit ring counter using Verilog HDL.

A ring counter is a shift register in which the output of the last
flip-flop is connected back to the input of the first flip-flop.

A 4-bit ring counter has one active bit that circulates through the
four flip-flops.

## Features

The design contains:

- Clock input (clk)
- Reset input (reset)
- 4-bit output (Q)

## Working Principle

When reset is active:

```text
Q = 0001