# ColumnExtractor
Receives a file with several columns and writes one of the columns to another file.

### Execution
~~~~
java -cp target/PathwayMatcher-1.0/PathwayMatcher-1.0.jar no.uib.pathwaymatcher.tools.ColumnExtractor../../../ERC/zBMI3-autosome.result
~~~~

### Command line parameters
|        Parameter names     | Required | Default value | Description |
| ------- | --- | --- |--- |
| `-i,--input` | Yes | (empty) | File to parse |
| `-o,--output` | No | "./output.csv" | Output file path and name |
| `-c,--column` | No | 2 | Index of the desired column. Count starting with 0,1,2... |
| `-s,--separator` | No | " " | The string used as field separator. For example: "\t", " ", "," |
