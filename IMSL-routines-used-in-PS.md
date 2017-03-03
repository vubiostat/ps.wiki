There are a number of IMSL routines used in the Fortran parts of the PS program.  We cannot continue to use these routines since IMSL is not open source.  If we want to continue to use the Fortran routines then we will need to find a way to replace these routines.


| Fortran routine name  | IMSL routine(s) used  |
|---|---|
| fisherest  | LSARG  |
| invttail  | TIN  |
| ldeltasi  | TIN  |
| lpower| TIN  |
| lsamples| ZREAL|
| mhor| ZBREN|
| mhpower  | ANORIN, ANORDF|
| mhsize| ZBREN|
| phi  | DERF, DERFC|
| survrelh  | ?|
| tcrvalue| ?|
| tcumfcn| ?|
| tdeltasi| TIN|
| tpower| TIN|
| tsamples  | ?|
| tsize| TIN|
