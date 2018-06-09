FileGeneratorUG is a simple command line tool for generating files of desired sizes.
Example use:

[ ] - mandatory parameter  
{ } - optional parameter

`java -jar FileGeneratorUG.java [path to the file] {units (kb,mb,gb, default is bytes)} {num of lines per which file size is checked} {num of lines per which data is flushed to the file}`

1 - units (kb,mb,gb). Default is bytes
2 - num of lines per which file size is checked. Default is 1000
3 - num of lines per which data is flushed to the file. Default is 1000
