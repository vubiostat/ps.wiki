There are a number of IMSL routines used in the Fortran parts of the PS program.  We cannot continue to use these routines since IMSL is not open source.  If we want to continue to use the Fortran routines then we will need to find a way to replace these routines.


| Fortran routine name  | IMSL routine(s) used  | Description |
|---|---|---|
| fisherest  | LSARG  | |
| invttail  | TIN  | evaluates the inverse of the Student's t cumulative distribution function|
| ldeltasi  | TIN  | evaluates the inverse of the Student's t cumulative distribution function|
| lpower| TIN  | evaluates the inverse of the Student's t cumulative distribution function|
| lsamples| ZREAL| |
| mhor| ZBREN| |
| mhpower  | ANORIN, ANORDF| |
| mhsize| ZBREN| |
| phi  | DERF, DERFC| |
| survrelh  | ?| |
| tcrvalue| ?| |
| tcumfcn| ?| |
| tdeltasi| TIN| evaluates the inverse of the Student's t cumulative distribution function|
| tpower| TIN|evaluates the inverse of the Student's t cumulative distribution function |
| tsamples  | ?| |
| tsize| TIN| evaluates the inverse of the Student's t cumulative distribution function|
