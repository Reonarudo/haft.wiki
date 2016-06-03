# LLVM-Exception Handling

-The Landing Pad Model makes use of the `call site` table that was popularised through the Itanium C++ ABI(Application Binary Interface) . LLVM follows the same model for compatibility.

## Landing Pad in LLVM

* **invokes** are calls with an **unwinding** edge.
* `%ehvals` represent an alternate return value in eax, ..., edx on x86
* The landing pad must be the first non-phi instruction in the basic block.
* The _catch handler dispatch_ uses compare and branch on the selector.

Traditionally:
```llvm
define void @f() personality i32(...)* @__gxx_personality_vo{
...
invoke void @maythrow() to label %normal unwind label %lpad
normal:
...
lpad:
%ehvals=landingpad{i8*, i32} catch i8* null
...
}
```

New Exception Handling based on Itanium

```C++
int main(){
 try{
  maythrow();
 } catch (A){
  handle(A);
 } catch(B){
  handle(B);
 }
}
```
```C++
try{
  maythrow();
 }
```
Turns into:
```LLVM
invoke void@maythrow()
   to label %try.cont
   unwind label %dispatch.a
```
where `%try.cont` is the normal successor and `%dispatch.a` is the exception successor

```C++
catch(A){
  handle(A);
}
```
Turns into:
```LLVM
dispatch.a:
%cpA=catchpad[%rtti.A* @A.Type]
   to label %handle.a
   unwind label %dispatch.b
handle.a:
   invoke void@handleA()
      to label %catchret.a
      unwind label %catchend
catchret.a:
   catchret %cpA to label %exit
```
```C++
catch(B){
  handle(B);
}
```
Turns into:
```LLVM
dispatch.b:
%cpB=catchpad[%rtti.B* @B.Type]
   to label %handle.b
   unwind label %dispatch.b
handle.b:
   invoke void@handleB()
      to label %catchret.b
      unwind label %catchend
catchret.b:
   catchret %cpB to label %exit
```
```LLVM
catchpad[%rtti.A*@A.Type]
```
Produces a token that is then consumed in:
```LLVM
catchret.a:
   catchret %cpA to label %exit
```

## How to avoid this in Rust so that HAFT doesn't have to handle this?

`-Z no-landing-pads`

"it causes LLVM calls to be generated instead of invoke (i.e. code isn't generated to run destructors early), and marks all functions nounwind. Panic description strings are still generated though."

Alternately unwinding can be disabled in a Cargo.toml file by adding panic = 'abort'.

Sources:
* https://doc.rust-lang.org/book/error-handling.html
* https://internals.rust-lang.org/t/stage1-tests-and-landing-pads/2606
* https://internals.rust-lang.org/t/disabling-panic-handling/1834
* http://lucumr.pocoo.org/2014/10/30/dont-panic/
* http://mentorembedded.github.io/cxx-abi/abi-eh.html
* http://libcxxabi.llvm.org/spec.html
* https://www.youtube.com/watch?v=9TlR9hNZbck
* https://lifthrasiir.github.io/rustlog/why-is-a-rust-executable-large.html