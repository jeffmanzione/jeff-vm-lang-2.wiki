# Description
A toy Virtual Machine with a high-order language compiler to virtual instructions.

Successor to [jeff-vm-lang](https://github.com/jeffreymanzione/jeff-vm-lang).

Influenced by: Java, Python, Ruby

# Example source
    ; hello.jl
    ;
    ; Created on: 201/03/21
    ; Author: Jeff (jeffreymanzione@gmail.com)
    
    import io
    
    io.println('Hello, world!')
# Example instructions
    rmdl  io
    mdst  io
    push  io
    res   'Hello, world!'
    call  println
    exit  0
