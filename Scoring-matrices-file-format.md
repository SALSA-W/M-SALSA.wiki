# Scoring matrices file format
In order to use a user defined matrix it is necessary to call M-SALSA with the -scoringMatrixPath option (see [M-SALSA web page](http://salsa-w.github.io/M-SALSA/) for more details). The option value is interpreted as the path of the matrix file.

Such a file must be written following a particular syntax:
* the first line must be the list of characters of the alphabet (nucleotides or amino acids) separated by spaces
* next lines should contain only integer numbers separated by spaces or new lines. The order of those number must reflect the order of the characters in the first line
