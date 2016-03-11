#Design documentation

As of now, llv8 can compile a rather large subset of JavaScript features including arithmetic, control flow operations, object manipulation, arrays and whatnot (although some cases remain unimplemented). The most challenging issues have been safepoints, relocations, deoptimization, inlining support and proper ABI. This document provides a high-level architectural overview and goes into some detail on each of these topics.

##Overview

##Relocations

##Deoptimization

##Safepoints

##Inlining

##Application binary interface