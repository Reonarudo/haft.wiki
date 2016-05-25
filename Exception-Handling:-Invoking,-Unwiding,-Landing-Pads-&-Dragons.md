# LLVM-Exception Handling

-The Landing Pad Model makes use of the `call site` table that was popularised through the Itanium C++ ABI(Application Binary Interface) . LLVM follows the same model for compatibility.

## Landing Pad in LLVM

* **invokes** are calls with an **unwinding** edge.
* `%ehvals` represent an alternate return value in eax, ..., edx on x86
* The landing pad must be the first non-phi instruction in the basic block.
* The _catch handler dispatch_ uses compare and branch on the selector.

Traditionally:

`define void @f() personality i32(...)* @__gxx_personality_vo{`
`...`
`invoke void @maythrow() to label %normal unwind label %lpad`
`normal:`
`...`
`lpad:`
`%ehvals=landingpad{i8*, i32} catch i8* null`
`...`
`}`

New Exception Handling

``````int main(){``````
``````try{``````
``````maythrow();``````
``````} catch (A){``````
``````handle(A);``````
``````} catch(B){``````
``````handle(B);``````
``````}``````
``````}``````