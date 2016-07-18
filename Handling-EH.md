Test code:

```c++
__attribute__((noinline))
int will_Throw_An_Exception(int argument){
    throw argument;
    return 1;
}
__attribute__((noinline))
int runs_After_Exception_Is_Caught(int argument){
    return 2+argument;
}

int main(){
    int result=42;
    try {
        result=will_Throw_An_Exception(result);
    } catch (int exception_value) {
        result=runs_After_Exception_Is_Caught(exception_value);
    }
    
    return result;
}
```
Generated LLVM IR with:
`clang++ -S -O3 -emit-llvm EHTest.cpp -o EHTest.ll`

```llvm
; ModuleID = 'EHTest.cpp'
target datalayout = "e-m:o-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-apple-macosx10.11.0"

@_ZTIi = external constant i8*

; Function Attrs: noinline noreturn ssp uwtable
define i32 @_Z23will_Throw_An_Exceptioni(i32 %argument) #0 {
entry:
  %exception = tail call i8* @__cxa_allocate_exception(i64 4) #4
  %0 = bitcast i8* %exception to i32*
  store i32 %argument, i32* %0, align 16, !tbaa !2
  tail call void @__cxa_throw(i8* %exception, i8* bitcast (i8** @_ZTIi to i8*), i8* null) #5
  unreachable
}

declare i8* @__cxa_allocate_exception(i64)

declare void @__cxa_throw(i8*, i8*, i8*)

; Function Attrs: noinline norecurse nounwind readnone ssp uwtable
define i32 @_Z30runs_After_Exception_Is_Caughti(i32 %argument) #1 {
entry:
  %add = add nsw i32 %argument, 2
  ret i32 %add
}

; Function Attrs: norecurse ssp uwtable
define i32 @main() #2 personality i8* bitcast (i32 (...)* @__gxx_personality_v0 to i8*) {
entry:
  %call = invoke i32 @_Z23will_Throw_An_Exceptioni(i32 42)
          to label %try.cont unwind label %lpad

lpad:                                             ; preds = %entry
  %0 = landingpad { i8*, i32 }
          catch i8* bitcast (i8** @_ZTIi to i8*)
  %1 = extractvalue { i8*, i32 } %0, 1
  %2 = tail call i32 @llvm.eh.typeid.for(i8* nonnull bitcast (i8** @_ZTIi to i8*)) #4
  %matches = icmp eq i32 %1, %2
  br i1 %matches, label %catch, label %eh.resume

catch:                                            ; preds = %lpad
  %3 = extractvalue { i8*, i32 } %0, 0
  %4 = tail call i8* @__cxa_begin_catch(i8* %3) #4
  %5 = bitcast i8* %4 to i32*
  %6 = load i32, i32* %5, align 4, !tbaa !2
  %call3 = tail call i32 @_Z30runs_After_Exception_Is_Caughti(i32 %6)
  tail call void @__cxa_end_catch() #4
  br label %try.cont

try.cont:                                         ; preds = %entry, %catch
  %result.0 = phi i32 [ %call3, %catch ], [ undef, %entry ]
  ret i32 %result.0

eh.resume:                                        ; preds = %lpad
  resume { i8*, i32 } %0
}

declare i32 @__gxx_personality_v0(...)

; Function Attrs: nounwind readnone
declare i32 @llvm.eh.typeid.for(i8*) #3

declare i8* @__cxa_begin_catch(i8*)

declare void @__cxa_end_catch()

attributes #0 = { noinline noreturn ssp uwtable "disable-tail-calls"="false" "less-precise-fpmad"="false" "no-frame-pointer-elim"="true" "no-frame-pointer-elim-non-leaf" "no-infs-fp-math"="false" "no-nans-fp-math"="false" "stack-protector-buffer-size"="8" "target-cpu"="core2" "target-features"="+cx16,+fxsr,+mmx,+sse,+sse2,+sse3,+ssse3" "unsafe-fp-math"="false" "use-soft-float"="false" }
attributes #1 = { noinline norecurse nounwind readnone ssp uwtable "disable-tail-calls"="false" "less-precise-fpmad"="false" "no-frame-pointer-elim"="true" "no-frame-pointer-elim-non-leaf" "no-infs-fp-math"="false" "no-nans-fp-math"="false" "stack-protector-buffer-size"="8" "target-cpu"="core2" "target-features"="+cx16,+fxsr,+mmx,+sse,+sse2,+sse3,+ssse3" "unsafe-fp-math"="false" "use-soft-float"="false" }
attributes #2 = { norecurse ssp uwtable "disable-tail-calls"="false" "less-precise-fpmad"="false" "no-frame-pointer-elim"="true" "no-frame-pointer-elim-non-leaf" "no-infs-fp-math"="false" "no-nans-fp-math"="false" "stack-protector-buffer-size"="8" "target-cpu"="core2" "target-features"="+cx16,+fxsr,+mmx,+sse,+sse2,+sse3,+ssse3" "unsafe-fp-math"="false" "use-soft-float"="false" }
attributes #3 = { nounwind readnone }
attributes #4 = { nounwind }
attributes #5 = { noreturn }

!llvm.module.flags = !{!0}
!llvm.ident = !{!1}

!0 = !{i32 1, !"PIC Level", i32 2}
!1 = !{!"clang version 3.8.0 (tags/RELEASE_380/final)"}
!2 = !{!3, !3, i64 0}
!3 = !{!"int", !4, i64 0}
!4 = !{!"omnipotent char", !5, i64 0}
!5 = !{!"Simple C/C++ TBAA"}
```

Important flow:
![Exception flow](https://docs.google.com/drawings/d/1lMC7v7Rb0ojDazLrenLorHdCH8LYvg21RdWA0xTON_A/pub?w=1105&h=863)

Notice that `__cxa_begin_catch` & `__cxa_end_catch` are libc++ specific exception handling functions and can be ignored in our context. 