Main steps:
1. Function function address
2. Generate pattern using https://github.com/MinoMino/minfuncfind
3. Paste pattern in `patters.h`
4. Define function header in `quake_common.h`
5. Paste code that imports this function in `dllmain.c`

How to do step 2 can be found in `minfuncfind`'s [readme](https://github.com/MinoMino/minfuncfind/blob/master/README.md)

Examples of step 3-5 are implemented in [this](https://github.com/MinoMino/minqlx/commit/79f51724b3074eeb46e3dd8f2014f6725e786794) and [this](https://github.com/MinoMino/minqlx/commit/b5efca9a36402bfcce2068933e91c7f831d2de82) commit.

Different methods of generating step 1 are shown below.

ToDo