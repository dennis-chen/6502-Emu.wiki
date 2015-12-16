### Introduction: who is this guide for?

This guide is for people who want to write a really rudimentary emulator for the 6502 CPU. While much of this guide is related to the CPU and programming language we chose to implement our emulator in, there are a lot of computer architecture and emulation concepts that you might find interesting. If you’re comfortable with a programming language and you’ve heard some computer architecture terms before, this guide should be interesting to you! We’ll walk you through the process we went through in writing a primitive 6502 emulator, and discuss some computer architecture concepts along the way. This is only a surface level treatment of the topic, and this guide does not cover things like cycle timing emulation. We hope that this will be a useful resource for someone trying to get started writing a small emulator on their own. Please feel free to email us if you spot errors!

### What’s the goal?

“Emulating the 6502” is a vague sounding statement that doesn’t tell us much about where to start. For our purposes, the goal was to build software that can act like a 6502 CPU. What does the 6502 do? At a high level, it should take 6502 assembly code, execute it, and output the results of running the code. So we’d like our emulator to do all of this too! 

### Breaking down the 6502

6502 assembly code that we write looks like this:

     LDX #0
     
     LDY #0

This assembly program loads the value of zero into the X and Y registers of the 6502 CPU. If you aren’t familiar with registers, think of them as the scratch space that a CPU uses to do its calculations. The 6502 instruction set, or all of the possible programming instructions you can give the CPU (LDX and LDY are two such instructions) has instructions for reading from memory into the registers or scratch space, performing manipulations on values in the scratch space, and writing values from this scratch space back out to memory. 

You may wonder how the CPU ‘knows’ what to do when it gets a command like ‘LDX #$00’. In fact, the CPU doesn’t. An assembler translates ‘LDX #$00’ to ‘a2 00’ in hexadecimal, or base 16, before the CPU ever sees it. If you are unfamiliar with hexadecimal or binary, the wiki page [here](https://en.wikipedia.org/wiki/Hexadecimal) would be a good read. The 6502 CPU expects everything it sees to be stored in bytes, eight bits at a time. The byte ‘1010 0010’, or ‘a2’ in hexadecimal notation, represents the LDX instruction in the immediate addressing mode. The CPU understands when it sees ‘a2’ that it needs to perform the LDX instruction using an immediate. What is an immediate? It’s a byte value that is specified directly by the user in the program, and in assembly we denote immediate values with a ‘#$’ before them. When the CPU sees a2, it thinks ‘Oh! I need to get an immediate byte value to load into register X. I know that I can find this immediate value directly after the LDX instruction. So I’ll look at the byte following a2 for that value.’ The CPU then loads the byte ‘00’ into the X register.

Don’t worry if this doesn’t quite all make sense yet. The high level takeaway here is that the 6502 will interpret a byte as a specific instruction it needs to execute with a specific addressing mode. This point can be confusing- the LDX in immediate mode is represented by a different byte than LDX in zero page (zero page is another kind of addressing mode). LDX immediate is ‘a2’, while LDX zero page is ‘a6’. We need to distinguish between the two because the CPU behavior changes based on the addressing mode. If it helps, you can think of LDX immediate and LDX zero as distinct commands you are giving the CPU that result in different things. The commands just happen to share some things in common, so they are both considered LDX instructions. 

One thing we haven’t mentioned yet is the program counter (PC). The program counter is a special CPU register that has one very important job: keep track of which instruction the CPU should run next. Two important things to note about the program counter for the 6502: It is an unusual register because it holds 16 bits, not 8 bits, and it starts off with the value greater than or equal to 0x0200 when the 6502 is powered on (0x denotes that the numbers following it are hex values). The program counter changes with every instruction.

Why does the program counter have 16 bits when every other register has 8 bits? It needs 16 bits to keep track of which instruction to run because the 6502 has memory that needs to be addressed with 16 bits. Anything that needs to be stored for the long term goes into memory. So that includes the program the CPU is running, something called the stack (we’ll talk about that later), and any values that we want to keep around for the duration of the program. Note that registers I mentioned earlier are entirely separate from this memory! How much memory does the 6502 have? Well, it has 65,536 or 2^16 bytes of memory. A strangely specific number, huh? Well, the memory is this size exactly so that we can address it with 16 bits! For our CPU to keep track of where something is within memory, it needs 16 bits, where 0x0000 refers to the zeroth (or the first, sequentially) byte of memory, and 0xFFFF refers to the 2^16 (or last) byte of memory. 

Now why does the program counter start with a value of 0x0200 or greater? And what’s this about it constantly changing? Well, on the 6502, the first 0x01FF bytes of memory are reserved for zero-page memory and the stack, something we’ll discuss later. So, when we choose to load our programs into memory, we have to place it after 0x1FF. Exactly where depends on how a manufacturer chooses to use the chip. On the NES, which uses a 6502 chip, for instance, programs are loaded into memory starting at 0x0600. It’s just important to pick a value and stick with it, setting our PC to that value when execution of our program starts. Why does the program counter constantly change? Well, because we want to go through our program sequentially! After each instruction is run, our program counter is automatically incremented by some amount so that the next instruction can run. How much the program counter increments depends on the instruction length. Some instructions are one byte long, but others can be two, three, or four bytes. We’ll have to think about this later when we code the CPU. Additionally, there are some instructions that directly change the value of the program counter in order to jump execution elsewhere in the code. This simple seeming concept of being able to change the program counter value gives us all of our control flow statements in programming, like if statements, for loops, and while loops. 

### What does our emulator need?

Now that we’ve discussed some aspects of the CPU, we actually have enough to start thinking about how we plan on implementing it. Let’s break our program down into smaller parts. We’ll need:

* An assembler that can take 6502 assembly and turn it into the corresponding hex code. In other words, it transforms something that looks like ‘LDX #$00’ into something like ‘a2 00’. This is technically not part of the emulator itself, but it’s something we’ll need if we want to actually run assembly code.
* Something that takes hex code generated by the assembler and loads it into our representation of the system’s memory.
* The emulator itself- something that fetches instructions from memory based on the program counter value and executes fetched instructions, changing the state of the registers and memory appropriately.

The third part is the most complex, so we’ll start by walking through what it takes to model the hardware state of the 6502 and to emulate execution of instructions. 

### Modeling the 6502

First, we need to figure out what we need to represent the hardware state of the 6502 in order to emulate it. Based on our discussion so far, we need to represent the registers and the memory. So, we can start with a simple program that declares all of these things and write a getCPU function that returns a struct representing the hardware state of our emulated 6502. The example code below is in C.

    typedef struct cpu {
        uint16_t PC; //PC stands for program counter
        //8 bit registers
        int8_t status;
        int8_t stack; 
        int8_t x;
        int8_t y;
        int8_t accum;
        //hardware memory
        int8_t *memory;
    } CPU; 

    CPU * getCPU(){
        CPU *c = malloc(sizeof(CPU));
        c->PC = 0x600; //set program counter to start at 0x600 in memory
        c->stack = 0xFF; //initialize stack pointer to 0xFF (we’ll discuss this later)
        c->status = 0b00100000 //set unused bit to 1 (we’ll discuss this later)
        //initialize address space
        int MEMORY_SIZE = 65536;
        int8_t *m = calloc(MEMORY_SIZE,sizeof(int8_t));
        c-> memory = m;
        return c;
    }