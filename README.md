# 4-Bit-Synchronous-Up-Counter-using-Verilog
## Reg No:212226370004
## Name: SANTHOSH P
## EXPT. NO. :2   DESIGN OF 4-BIT SYNCHRONOUS UP COUNTER
## Aim:
To design and simulate a 4-bit synchronous up counter using JK flip-flops in
structural Verilog, and verify its functionality through simulation in Xilinx Vivado.
## Requirement:
1. System Verilog-supported software (ModelSim or Xilinx Vivado)
2. Computer system with a supported operating system (Windows/Linux/Mac) 
## Verilog Code:
a. JK Flip-Flop Module (jkff)
```
module jkff ( input
clk, reset, j, k,
 output reg q
);
 always @(posedge clk or posedge reset) begin
if (reset) q <= 0; else if (j == 1 && k ==
1)
 q <= ~q;
else if (j == 1)
q <= 1; else if
(k == 1) q <=
0; end
endmodule
```
b. 4-bit Counter (cntr_struct) 
```
module cntr_struct ( input clk, reset,
 output [3:0] Q
);
 jkff ff0(clk, reset, 1'b1, 1'b1, Q[0]);
jkff ff1(Q[0], reset, 1'b1, 1'b1, Q[1]);
jkff ff2(Q[1], reset, 1'b1, 1'b1, Q[2]);
jkff ff3(Q[2], reset, 1'b1, 1'b1, Q[3]);
endmodule
```
c. Testbench (counter_tb)
```
module counter_tb;
 // Inputs
reg clk; reg
reset; //
Outputs
 wire [3:0] Q;
 // Instantiate the Unit Under Test (UUT)
 cntr_struct uut (
.clk(clk),
 .reset(reset),
 .Q(Q)
 );
 // Clock generation initial begin clk = 0;
forever #5 clk = ~clk; // 10 ns clock period
end
 // Test Sequence
initial begin
reset = 1;
 #15 reset = 0; // Deassert reset after 15 ns
#200 $stop; // Stop simulation after 200 ns end
 // Monitor outputs
initial begin
 $monitor("Time = %0d, clk = %b, reset = %b, Q = %b", $time, clk, reset, Q);
end
endmodule
```
## Theory:
 • A synchronous counter is a type of counter where all flip-flops receive the clock pulse simultaneously. 
• A 4-bit up counter counts from 0 to 15 (0000 to 1111) and then resets to 0. 
• JK flip-flops are used to construct the counter. They toggle their state when both J and K inputs are 1. 
• The counter's least significant bit (LSB) toggles on each clock pulse, while subsequent flip-flops toggle based on the state of the preceding flip-flop outputs. 

## Procedure:
1. Create a New Project:
• Launch Vivado and select Create Project.
• Choose RTL Project and provide a project name and location.
• Skip adding sources initially and proceed to the project summary.
2. Add Source Files:
• Right-click on Design Sources and select Add Sources.
• Choose Add or Create Design Sources and add the jkff and cntr_struct
modules.
• Similarly, add the testbench by selecting Add or Create Simulation Sources.
3. Design Verification:
• Ensure the counter module is structurally connected using JK flip-flops.
• Verify there are no syntax errors by clicking Run Synthesis.
4. Set Simulation Top Module:
• Right-click on the testbench (counter_tb) and select Set as Top.
5. Simulate the Design:
• Go to Simulation > Run Behavioral Simulation.
• The waveform window will open, showing clk, reset, and Q signals.
6. Analyze the Waveform:
• The counter starts at 0000 and increments at each clock cycle.
• If reset is asserted (1), the counter returns to 0000.
• After reset is de-asserted, the counter resumes counting.
## Output:
<img width="2720" height="1530" alt="4 bit synchronous op" src="https://github.com/user-attachments/assets/1ca5c69d-4d16-40ad-8682-e75e80dfbc0a" />

## Conclusion:
• A 4-bit synchronous up counter was successfully implemented using JK
flipflops in structural Verilog.
• The simulation demonstrated the expected counting sequence from 0 to 15
and proper reset functionality
