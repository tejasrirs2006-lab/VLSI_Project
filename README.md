# VLSI_Project
`timescale 1ns/1ps

module clock_multiplier(
input wire clk_in,
input wire reset,
output wire clk_out
);

reg clk_delayed;
wire xor_out;
wire reset_n;

initial begin
    clk_delayed = 0;
end

always @(clk_in) begin
    #2 clk_delayed = clk_in;
end

not G1(reset_n, reset);
xor G2(xor_out, clk_in, clk_delayed);
and G3(clk_out, xor_out, reset_n);

endmodule  #designcode


`timescale 1ns/1ps

module clock_multiplier_tb;

reg clk_in;
reg reset;
wire clk_out;

clock_multiplier dut(
    .clk_in(clk_in),
    .reset(reset),
    .clk_out(clk_out)
);

initial begin
    clk_in = 0;
    forever #5 clk_in = ~clk_in;
end

initial begin
    reset = 1;
    #13 reset = 0;
    #50 $finish;
end

initial begin
    $dumpfile("clock_multiplier.vcd");
    $dumpvars(1, clock_multiplier_tb);
end

initial begin
    $display("CLOCK MULTIPLIER SIMULATION");

    $monitor("Time=%0.1f ns | CLK_IN=%b | RESET=%b | CLK_OUT=%b",$realtime, clk_in, reset, clk_out);
end

endmodule  #testbench_code
Designed and simulated a Verilog-based clock multiplier using delayed clock signals, XOR logic, and reset control. Implemented RTL design and testbench verification with waveform generation to analyze output pulses at both rising and falling edges.
