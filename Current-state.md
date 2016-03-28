## What is supported

The only supported architecture right now is x86-64. Being a prototype, LLV8 is not able to compile all of the JavaScript at the moment. However, the working subset is substantial. And most of the conceptual issues (I believe) are resolved. Most notably, interactions of the compiled code with the garbage collector.

For more information see our [list of issues](https://github.com/ispras/llv8/issues) and the [design doc](Design doc).


## Profit?
Talking about speed-ups might be a bit early, because the right time for optimization is just about to come. However what we have observed so far is that the performance of the code is pretty much the same as for Crankshaft. 

Compile times (not surprisingly) are much larger. To give some numbers, the compile times can be about 400 ms (llvm) vs. 10 ms (crankshaft) for a medium-sized asm.js program. One of the reasons for such long compile times is that we are using the standard `-O3` set of IR transformation passes of which we really only need a few. 

We've had measurable speed-ups on some tests (again, this information here is only to give the readers a feel of what's going on):



|`bitops-bits-in-byte`  |||
|---|:---:|:---:|
|Number of iterations| Original x 100     | Original x 1000 |
| Total execution time using Crankshaft, s  | 0.19 | 1.88       |
| Total execution time using LLV8, s        | 0.09 | 0.54       |
| Speedup                                   | **2.11** | **3.48**       |

This test benefits from the loop unrolling optimization present in the set of LLVM optimization passes.

As the tables show, we modified the tests to do more iterations in order to run longer.

## Failing tests
21 out of 160 tests are failing in `llv8-regtests` 
```
(going to post the list later).
```