# Test Cases
## Test Case Folder
[Test Cases](https://github.com/iagrant/CS460TEAM/src/tests)
## Compiling: 
![Alt Text](https://media.discordapp.net/attachments/483816542694539264/502692439685988353/compilationProof.png)
### Case 1:
Showing the Lexical Analyzer Output
#### Case 1a: Error when reading in a token and Setting line number and column number
![Lexical Analyzer Error](https://cdn.discordapp.com/attachments/483816542694539264/502698365239164928/Lex_Errors.png)
#### Case 1b: Correctly finding all tokens in a file

#### Case 1c: Source Code Debug Flags
Ran with the command ```./fcc -i tests/input -o out```
![Lexer Source Debug Flags](https://cdn.discordapp.com/attachments/483816542694539264/502716617403138058/dl.png)
### Case 2:
Showing the Parser Output
#### Case 2a: Error in code that does not syntactically match the grammar
![Parser Error](https://cdn.discordapp.com/attachments/483816542694539264/502701902564425748/Parser_Error.png)
Source code where the parsing error occured:
![Parser Error Source Code](https://media.discordapp.net/attachments/483816542694539264/502703043356262410/Parser_Error_Source_Code.png)
#### Case 2b: Parsing a file correctly and outputting all of the productions

#### Case 2c: Ability to toggle productions on and off inside the file  
Ran with the command ```./fcc -i tests/input -o out```
![Parser Print in File](https://cdn.discordapp.com/attachments/483816542694539264/502716614182174730/dp.png)
#### Case 2d: Ability to output to a file

#### Case 2e: Insert and Lookup mode in correct locations

### Case 3: 
Showing the Symbol Table Output
#### Case 3a: Warning: Shadowing a variable
![Shadowing](https://github.com/iagrant/CS460TEAM/blob/master/wiki-images/shadowing.png)
#### Case 3b: Error: Redefinition of a previous variable
![Redefinition Error](https://github.com/iagrant/CS460TEAM/blob/master/wiki-images/reDef.png)
#### Case 3c: Correctly Matching all of the variables and storing them 

#### Case 3d: Searching for a Symbol in the Top Level

#### Case 3e: Searching for a symbol and returning that level

#### Case 3f: Pushing and Popping Levels on the Symbol Table
![STPushPop](https://github.com/iagrant/CS460TEAM/blob/master/wiki-images/symbolTablePushPop.png)
#### Case 3g: The Table is a stack of BSTs

#### Case 3h: Write Symbol Table to File
![printSymbolTableToFile](https://github.com/iagrant/CS460TEAM/blob/master/wiki-images/printSTtoFIle.png)
