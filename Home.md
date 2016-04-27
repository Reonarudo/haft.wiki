Max optimization settings for rust compilation:
rustc -C opt-level=3 --prefer-dynamic --emit=llvm-ir foo.rs -o foo.ll

"Rust's failure system is not compatible with exception handling in other languages" The Rust Reference 12.3

Attributes that might be relevant:

no_builtins;
no_main;
no_start;
no_std;
no_mangle;
inline(always/never);
derive;
cold;
debug_assertions;

In Rust the following are not considered unsafe:

Deadlocks;
Leaks;
Exiting without calling destructors;
Integer overflow.


