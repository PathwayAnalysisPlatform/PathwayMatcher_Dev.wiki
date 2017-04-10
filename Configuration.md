It is possible to customize the functions of PathwayMatcher editing configuration variables present in a configuration file.

The configuration file is called "config.txt" and it must be located in the same folder as the executable "PathwayQuery-X.X.jar". 

It is possible to specify the value of none, some or all variables. PathwayMatcher has internal default values for each of the configuration variables. If a new value is specified in the configuration file, then the default value is replaced. If a variable is not specified in the configuration file, then the default value is preserved.



The available configuration variables are the following.
### General configuration
| Variable | Values | Type | Description |
| --- | --- | --- | --- |
| `verboseConsole` | true \| false | Boolean | Output messages during the execution of the program. |
| `inputListFile` | ./path/to/input/file.type | String | Path to the input file.  |
| `ignoreMisformatedRows` | true \| false | Boolean | When the input file has rows not following the expected format. If the variable is set to "true" then the row is skiped and the program continues with the execution. If value is "false" then the execution of PathwayMatcher stops in the first misformatted row. |

### Neo4j database access
| Variable | Values | Type | Description |
| --- | --- | --- | --- |
| `host` | bolt://localhost | String| The url where Neo4j is accessible with Reactome knowledgebase loaded. |
| `username` | username | String | The username to access the database.  |
| `password` | password | String | The password associated to the username specified.  |

* Notes:
- If the new value specified to a variable does not match the expected type (integer, boolean or string) then the value is ignored and the default value is used in the execution.