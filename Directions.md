# Directions to Run FCC
### Installing Dependencies  
Flex and Bison are the main programs that generate the Lexical Analyzer and the Bottom Up Parser. To install these on Linux run:
```
sudo apt install flex bison
```
Then download the project files from GitHub in the terminal by running:
```
git clone https://github.com/iagrant/CS460TEAM
```
Once all of the files have downloaded, cd into the directory that you cloned the files into and run:
```
make
```
This will build all of the files that are needed to run the compiler.  

To run the compiler:  
After the ``` make ``` command has been run, the binary is called ```fcc```.  
The options to run the compiler include:  
* -i <inputfile> (Required) [This option specifies the input file that will be compiled.  
* -o <outputfile> (Optional) [This option specifies a file that the debug output will be placed in. If none is specified, then the compiler defaults to output.txt]
* -d [This option runs all of the debug options that are included with the compiler]
* -dl [This option 