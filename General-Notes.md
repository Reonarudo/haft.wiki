Max optimization settings for rust compilation:
rustc -C opt-level=3 --prefer-dynamic --emit=llvm-ir foo.rs -o foo.ll

"Rust's failure system is not compatible with exception handling in other languages" The Rust Reference 12.3

Attributes that might be relevant:

* no_builtins;
* no_main;
* no_start;
* no_std;
* no_mangle;
* inline(always/never);
* derive;
* cold;
* debug_assertions;

In Rust the following are not considered unsafe:

* Deadlocks;
* Leaks;
* Exiting without calling destructors;
* Integer overflow.


Using Rust 1.8.0 that uses LLVM 3.8.0

removing landingpads and unwiding on Rust generated LLVM: `-Z no-landing-pads`

build bc(bytecode) file: `rustc -g -C opt-level=3 --emit=llvm-bc <filenname> -o <bcfilename>`

building a pass (OSX): `clang++ -g -Wall -fno-rtti -fPIC -std=c++11 -stdlib=libc++ -dynamiclib <cpp_filename>-o <dylib_filename>`

applying pass to bc file (OSX): `opt -load <dylib_filename> -<pass_id> <bcfilename> -o <newbcfilename>`