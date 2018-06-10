# Background
File  I/O is provided as class wrappers of C FILE I/O functions.

# FileReader
`FileReader` exposes read-only methods:
* `gets(n)`: returns n characters from the file.
* `getline()`: returns a whole line from the file.
* `getlines()`: returns the entire contents of the file.

# FileWriter
`FileWriter` exposes write-only methods:
* `write(s)`: writes s to the file.
* `writeln(s)`: writes s and a newline to the file.

# Shared methods:
Shared methods between FileReader and FileWriter
* `rewind()`: Rewinds to the beginning of the file.
* `close()`: Closes the file. (Also called on deconstruction.)
***
# Example:
    import io
    
    fw = io.FileWriter('test.out', False, False)
    fw.write('Hello')
    fw.close()
    fr = io.FileReader('test.out', False)
    io.println(fr.readlines())
# Output:
    Hello
***
The source for these classes can be found in [io.jl](https://github.com/jeffreymanzione/jeff-vm-lang-2/blob/master/JL/io.jl).
