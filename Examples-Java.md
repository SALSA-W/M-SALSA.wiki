## Example constants
For the examples we define some common constants:
* `<input_file_path>`: full path to the input file with sequences to process
* `<input_tree_file_path>`: full path of input file with phylogenetic tree
* `<output_file_path>`: full path of desired output file
* `<clustal_w_path>`: full path to ClustalW2 program http://www.clustal.org/clustal2/
* `<clustal_o_path>`: full path to Clustal Omega program http://www.clustal.org/omega/

## Example of constants value
### Windows
* `<input_file_path>` = "C:\Users\username\Documents\SALSA\input.txt"
* `<input_tree_file_path>` = "C:\Users\username\Documents\SALSA\input.dnd"
* `<output_file_path>` = "C:\Users\username\Documents\SALSA\output.fasta"
* `<clustal_w_path>` = "C:\Program Files (x86)\ClustalW2\clustalw2.exe"
* `<clustal_o_path>` = "C:\Program Files (x86)\clustal-omega\clustalo.exe"

### Linux
* `<input_file_path>` = "/home/username/Documents/SALSA/input.txt"
* `<input_tree_file_path>` = "/home/username/Documents/SALSA/input.dnd"
* `<output_file_path>` = "/home/username/Documents/SALSA/output.fasta"
* `<clustal_w_path>` = "/home/username/clustal/clustalw/clustalw2"
* `<clustal_o_path>` = "/home/username/clustal/clustalo"

## Examples:

### Input in FASTA format already processed from other alignment algorithm
The input for this examples must be already processed by other algorithms.


`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> -phTreeFile <input_tree_file_path>`

M-SALSA will improve input aligment and produce the output aligment in the desired file.

### ClustalW and ClustalOmega Installed


`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> --clustalPath <clustal_o_path>`

M-SALSA will use ClustalOmega to perform the pre-alignment. 
M-SALSA will then improve alignment and produce the output alignment in the desired file.


`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> --clustalPath <clustal_o_path> -generatePhTree -clustalWPath <clustal_w_path>`

M-SALSA will use ClustalOmega to perform the pre-alignment.
M-SALSA will then improve alignment and produce the output alignment in the desired file.
Using ClustalW2 the phylogenetic neighbour-joining tree will be generated from the output M-SALSA alignment. 

### Only ClustalW Installed
`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> --clustalPath <clustal_w_path>`

This example requires that the input <clustal_w_path> process name must be "clustalw2". From input given the other data are implicitly understood.
M-SALSA will use ClustalW2 to perform the pre-alignment. 
M-SALSA will then improve alignment and produce the output alignment in the desired file.


`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> --clustalPath <clustal_w_path> -clustal CLUSTAL_W`

M-SALSA will use ClustalW2 to perform the pre-alignment. 
M-SALSA will then improve alignment and produce the output alignment in the desired file.


`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> --clustalPath <clustal_w_path> -generatePhTree`

This example requires that the input <clustal_w_path> process name must be "clustalw2". From input given the other data are implicitly understood.
M-SALSA will use ClustalW2 to perform the pre-alignment. 
M-SALSA will then improve alignment and produce the output alignment in the desired file.
Using ClustalW2 the phylogenetic neighbour-joining tree will be generated from the output M-SALSA alignment. 


`java -jar msalsa-cli.jar -inputFile <input_file_path> -outputFile <output_file_path> --clustalPath <clustal_w_path> -clustal CLUSTAL_W -generatePhTree -clustalWPath <clustal_w_path>`

M-SALSA will use ClustalW2 to perform the pre-alignment. 
M-SALSA will then improve alignment and produce the output alignment in the desired file.
Using ClustalW2 the phylogenetic neighbour-joining tree will be generated from the output M-SALSA alignment. 