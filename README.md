# DE WORKSHOP
## workshop-DE

## DEVELOPED BY:JAYADEV PALLINTI
## REGISTER NO: 212223240058
## VERILOG CODE:
```
module fulladder (S, Co, X, Y, Ci); 
input X, Y, Ci; 
output S, Co; 
wire w1, w2, w3; 
xor G1(w1, X, Y); 
xor G2(S, w1, Ci); 
and G3(w2, w1, Ci); 
and G4(w3, X, Y); 
or  G5(Co, w2, w3); 
endmodule 
module workshop(S, Cout, X, Y, Cin); 
input  [3:0] X, Y; 
input Cin; 
output [3:0] S; 
output Cout; 
wire w1, w2, w3; 
fulladder u1(S[0], w1, X[0], Y[0], Cin); 
fulladder u2(S[1], w2, X[1], Y[1], w1); 
fulladder u3(S[2], w3, X[2], Y[2], w2); 
fulladder u4(S[3], Cout, X[3], Y[3], w3); 
endmodule
```
## RTL VIEW:
```
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/6f203f02-6142-41dc-93bb-946e193534d7" />

```
## RUN TIME SIMULATION:
```
<img width="1919" height="1079" alt="Screenshot 2025-11-26 190734" src="https://github.com/user-attachments/assets/62f0c9d4-a415-494f-bd12-5ac31554c360" />

```
# RESULT:
THE VERILOG CODE IS SUCCESSFULLY EXECUTED.
