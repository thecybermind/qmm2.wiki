# QVM
A QVM file is mod designed to run in the *Quake* *V*irtual *M*achine.

It is a binary bytecode format that is created by the id-provided q3asm assembler, after being compiled by the q3lcc compiler, which is a modified version of the public lcc compiler.

A QVM mod can only utilize external functions that are specifically provided by the game engine, and as such, QVM mods is considered "safe" to run.

I have written a small basic disassembler for QVM files called `qvmops`, which can be found [here](https://github.com/thecybermind/qvmops).

## File Format
The format of the QVM file itself is relative simple. It starts with a header that looks like:

| Field | Size (bytes) | Meaning  |
| --- | --- | --- |
| magic | 4 | 0x44 0x14 0x72 0x12 |
| opcount | 4 | number of opcodes in code segment |
| codeoffset | 4 | offset into file where code segment starts |
| codelength | 4 | length of code segment in file |
| dataoffset | 4 | offset into file where data segment starts |
| datalen | 4 | length of the initialized-data part of the data segment |
| litlen | 4 | length of the literal-data part of the data segment (this is for string literals) |
| bsslen | 4 | amount of uninitialized-data space required when the QVM is loaded into memory - this is not stored in the file |

The code segment contains sequential 1-byte opcodes and their associated parameters, with no padding. The following opcodes contain parameters, which are the bytes immediately following the opcode:

| Opcode | Parameter size in bytes |
| --- | --- | 
| OP_ENTER | 4 |
| OP_LEAVE | 4 |
| OP_CONST | 4 |
| OP_LOCAL | 4 |
| OP_EQ | 4 |
| OP_NE | 4 |
| OP_LTI | 4 |
| OP_LEI | 4 |
| OP_GTI | 4 |
| OP_GEI | 4 |
| OP_LTU | 4 |
| OP_LEU | 4 |
| OP_GTU | 4 |
| OP_GEU | 4 |
| OP_EQF | 4 |
| OP_NEF | 4 |
| OP_LTF | 4 |
| OP_LEF | 4 |
| OP_GTF | 4 |
| OP_GEF | 4 |
| OP_BLOCK_COPY| 4 |
| OP_ARG | 1 |

## VM notes
### Loading the file
Loading the QVM file into memory is relatively straight-forward:
1. Calculate total size of memory needed and allocate
2. Copy code segment into memory
3. Copy data segment (including initialized and literal sections) into memory

### Calculate total size
The total size will generally be determined from the following calculation:

    header->numops * sizeof(qvmop_t) + header->datalen + header->litlen + header->bsslen + stacksize

Since the OP_CALL, OP_JUMP, etc. instructions operate by moving a specific number of instructions, rather than bytes, in memory, the simplest way to handle the code segment is to have each instruction take the same space, even if the opcode doesn't actually use a param. So in our case, we treat an instruction in memory as a simple struct of opcode and param that is always the same size:

    struct qvmop_t {
        int op;
        int param;
    };

The code segment is then accessed using a qvmop_t*, so pointer arithmetic makes jumping and incrementing simple. Therefore, you can load the code segment into memory by looping through each byte of the code segment in the file and copying it to each qvmop_t->op, followed by a 4 or 1 byte param in the file (based on the above Parameter Size table) being copied into that qvmop_t->param.

The data segment is copied directly from the file's data segment into memory, for a total length of header->datalen + header->litlen (the bss segment is not actually in the file since it is all uninitialized anyway).

The stack segment (the final segment) stays empty for now.

### Executing the QVM
In order to execute the QVM, we should go over how it is laid out in memory:

| Segment | Size | Notes |
| --- | --- | --- |
| Code | header->numops * sizeof(qvmop_t) | Never changes once loaded |
| Data (initialized) | header->datalen | All initialized global/static variables |
| Data (literal) | header->litlen | All string literals from source |
| Data (bss) | header->bsslen | All uninitialized global/static variables|
| Stack segment | stacksize (1MB default) | 
