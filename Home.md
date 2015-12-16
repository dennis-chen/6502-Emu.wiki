### Introduction: Who is This Guide For?

This guide is for people who want to write a really rudimentary emulator for the 6502 CPU. While much of this guide is related to the CPU and programming language we chose to implement our emulator in, there are a lot of computer architecture and emulation concepts that you might find interesting. If you’re comfortable with a programming language and you’ve heard some computer architecture terms before, this guide should be interesting to you! We’ll walk you through the process we went through in writing a primitive 6502 emulator, and discuss some computer architecture concepts along the way. This is only a surface level treatment of the topic, and this guide does not cover things like cycle timing emulation. We hope that this will be a useful resource for someone trying to get started writing a small emulator on their own. Please feel free to email us if you spot errors!

### What’s Our Goal?

“Emulating the 6502” is a vague sounding statement that doesn’t tell us much about where to start. For our purposes, the goal was to build software that can act like a 6502 CPU. What does the 6502 do? At a high level, it should take 6502 assembly code, execute it, and output the results of running the code. So we’d like our emulator to do all of this too! 

### Breaking Down the 6502

6502 assembly code that we write looks like this:

     LDX #00
     
     LDY #00

This assembly program loads the value of zero into the X and Y registers of the 6502 CPU. If you aren’t familiar with registers, think of them as the scratch space that a CPU uses to do its calculations. The 6502 instruction set, or all of the possible programming instructions you can give the CPU (LDX and LDY are two such instructions) has instructions for reading from memory into the registers or scratch space, performing manipulations on values in the scratch space, and writing values from this scratch space back out to memory. 

You may wonder how the CPU ‘knows’ what to do when it gets a command like ‘LDX #$00’. In fact, the CPU doesn’t. An assembler translates ‘LDX #$00’ to ‘a2 00’ in hexadecimal, or base 16, before the CPU ever sees it. If you are unfamiliar with hexadecimal or binary, the wiki page [here](https://en.wikipedia.org/wiki/Hexadecimal) would be a good read. The 6502 CPU expects everything it sees to be stored in bytes, eight bits at a time. The byte ‘1010 0010’, or ‘a2’ in hexadecimal notation, represents the LDX instruction in the immediate addressing mode. The CPU understands when it sees ‘a2’ that it needs to perform the LDX instruction using an immediate. What is an immediate? It’s a byte value that is specified directly by the user in the program, and in assembly we denote immediate values with a ‘#$’ before them. When the CPU sees a2, it thinks ‘Oh! I need to get an immediate byte value to load into register X. I know that I can find this immediate value directly after the LDX instruction. So I’ll look at the byte following a2 for that value.’ The CPU then loads the byte ‘00’ into the X register.

Don’t worry if this doesn’t quite all make sense yet. The high level takeaway here is that the 6502 will interpret a byte as a specific instruction it needs to execute with a specific addressing mode. This point can be confusing- the LDX in immediate mode is represented by a different byte than LDX in zero page (zero page is another kind of addressing mode). LDX immediate is ‘a2’, while LDX zero page is ‘a6’. We need to distinguish between the two because the CPU behavior changes based on the addressing mode. If it helps, you can think of LDX immediate and LDX zero as distinct commands you are giving the CPU that result in different things. The commands just happen to share some things in common, so they are both considered LDX instructions. 

One thing we haven’t mentioned yet is the program counter (PC). The program counter is a special CPU register that has one very important job: keep track of which instruction the CPU should run next. Two important things to note about the program counter for the 6502: It is an unusual register because it holds 16 bits, not 8 bits, and it starts off with the value greater than or equal to 0x0200 when the 6502 is powered on (0x denotes that the numbers following it are hex values). The program counter changes with every instruction.

Why does the program counter have 16 bits when every other register has 8 bits? It needs 16 bits to keep track of which instruction to run because the 6502 has memory that needs to be addressed with 16 bits. Anything that needs to be stored for the long term goes into memory. So that includes the program the CPU is running, something called the stack (we’ll talk about that later), and any values that we want to keep around for the duration of the program. Note that registers I mentioned earlier are entirely separate from this memory! How much memory does the 6502 have? Well, it has 65,536 or 2^16 bytes of memory. A strangely specific number, huh? Well, the memory is this size exactly so that we can address it with 16 bits! For our CPU to keep track of where something is within memory, it needs 16 bits, where 0x0000 refers to the zeroth (or the first, sequentially) byte of memory, and 0xFFFF refers to the 2^16 (or last) byte of memory. 

Now why does the program counter start with a value of 0x0200 or greater? And what’s this about it constantly changing? Well, on the 6502, the first 0x01FF bytes of memory are reserved for zero-page memory and the stack, something we’ll discuss later. So, when we choose to load our programs into memory, we have to place it after 0x1FF. Exactly where depends on how a manufacturer chooses to use the chip. On the NES, which uses a 6502 chip, for instance, programs are loaded into memory starting at 0x0600. It’s just important to pick a value and stick with it, setting our PC to that value when execution of our program starts. Why does the program counter constantly change? Well, because we want to go through our program sequentially! After each instruction is run, our program counter is automatically incremented by some amount so that the next instruction can run. How much the program counter increments depends on the instruction length. Some instructions are one byte long, but others can be two, three, or four bytes. We’ll have to think about this later when we code the CPU. Additionally, there are some instructions that directly change the value of the program counter in order to jump execution elsewhere in the code. This simple seeming concept of being able to change the program counter value gives us all of our control flow statements in programming, like if statements, for loops, and while loops. 

### What Does Our Emulator Need?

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

Note that our CPU has five eight bit registers. The five registers are the X, Y, ACCUMULATOR, STATUS, and STACK registers. There’s lots of great documentation about these registers and their functionality online already, so we’d suggest taking a look at this [amazingly thorough guide](http://nesdev.com/6502.txt) to understand what specific registers are used for. As a quick summary, the X,Y, and ACCUMULATOR registers are general purpose registers where math operations take place. The stack register keeps track of where the top of the runtime stack is in memory. The status register is a register that is used to keep track of specific flags, or boolean conditions. These flags are often changed by or used for operations. For example, the Arithmetic Shift Left instruction with the Accumulator addressing mode shifts the byte in the ACCUMULATOR register to the left by one bit and then sets the CARRY flag of the STATUS register, based on the value that was shifted out. For example, if the status register initially looks like this:

    NVUBDIZC
    00000000 

where the letter above each bit denotes what flag that bit represents (In this case, C represents Carry flag), and the ACCUMULATOR register looks like this:

    0b11111111 ;equivalent to 0xFF

performing ASL in the accumulator addressing mode changes the state of the ACCUMULATOR to

    0b11111110

and changes the status register to

    NVUBDIZC
    00000001 

since the leftmost bit of the accumulator that got shifted out was a 1.

Now we have a struct that represents the hardware state of the CPU. Since we created a getCPU function, we should create a corresponding freeCPU function to make memory management easy. This function deallocates the CPU from memory, essentially destroying it.

    void freeCPU(CPU *c){
        free(c->addressSpace);
        free(c);
    }


Next, we’ll need a function to print out the CPU hardware state so that we’ll be able to reason out what’s going on with our program. 

    /* prints state of CPU registers */
    void print(CPU *c){
        printf("PC: ");
        printf("%x\n", c->PC);
        printf("SVUBDIZC\n");
        printf("%s\n",getStatus(c));
        printf("STACK REG: ");
        uint8_t stackVal = 0xFF & c->stack;
        printf("%x\n", stackVal);
        printf("ACCUM REG: ");
        uint8_t accumVal = 0xFF & c->accum;
        printf("%x\n", accumVal);
        printf("IND_X REG: ");
        uint8_t xVal = 0xFF & c->x;
        printf("%x\n", xVal);
        printf("IND_Y REG: ");
        uint8_t yVal = 0xFF & c->y;
        printf("%x\n", yVal);
    }

The getStatus function, which is omitted here for the sake of keeping things short, is a function that reads the status register and returns a binary string representing its value. We print out the status register in this special way because we care about the value of each individual bit or flag within it.

Great, so where are we now? We have a struct that represents the entire hardware state of our CPU. We can get, free, and print this CPU struct to examine it’s contents. If you’re following along, see if you can initialize and print out the object representing the hardware state of your emulator as the first step.

### Manipulating Hardware State

Before we begin implementing opcodes or looking at how we’ll get the emulator to execute instructions, we’ll need to build a few tools that will allow us to easily manipulate the hardware state. This includes:

* A function to set and clear specific flags in the status register
* A function to read from and write to memory
* A function to push to and pull (a.k.a pop) from the stack
* Functions to read from and write to different registers

Some of these functions are simple one liners and seem redundant when you could directly manipulate the CPU struct itself, but these functions are valuable because they’ll provide encapsulation, cut down on repetition, and can have input validation to protect you from making mistakes. You should really follow this step if you’re working in a dynamically typed language like Python, where it’d be possible to set values to the wrong type at run time.   

Setting and getting register values, flags, and memory values should be straightforward so we won’t include the full functions in the write-up here, but there are some gotchas you might come across when you write the push to and pull from stack functions. On the 6502, the stack is the part of memory from 0x100 to 0x1FF. The stack starts at 0x1FF and grows towards 0x100. The CPU keeps track of where the address of the top of the stack is in the eight bit stack register. Wait, hold up! We know that addresses are represented by sixteen bits. How is it possible for us to keep track of a sixteen bit value in an eight bit register? Well, since the top of the stack’s address is always between 0x0100 and 0x01FF, we only need the last eight bits to keep track of the top of the stack! We keep those last eight bits in the stack register, and know to interpret those bits as the ones that we add to 0x0100 in order to get the true stack pointer location. One other caveat: when I say ‘the top of the stack’, I really mean the ‘next memory location that new data will be pushed to’.  

The PUSH function should get the stack location, OR it with 0x0100 in order to get the full 16 bit address, write the byte we intend to push to that address location, and finally update the stack location in the stack register, decrementing it by one.  

    void PUSH(CPU *c, int8_t operand){
        uint8_t stackVal = getStackReg(c);
        uint16_t address = 0x0100 | stackVal;
        write(c, address, operand);
        uint8_t newStackVal = stackVal - 1;
        setStackReg(c, newStackVal);
    } 

The PULL function does the opposite of the PUSH function, as you might have guessed. First we fetch the address of the top of the stack, increment it by one to shrink the stack (remember, the stack starts at 0x1FF and grows towards 0x100, so incrementing the stack pointer shrinks it and decrementing the stack pointer expands it!), OR it with 0x0100 in order to get the full address to read from, and then return whatever we read from that address.

    int8_t PULL(CPU *c){
        uint8_t stackVal = getStackReg(c);
        uint8_t newStackVal = stackVal + 1;
        setStackReg(c, newStackVal);
        uint16_t address = 0x0100 | newStackVal;
        return read(c, address);
    }

In the two functions above there are a few functions we haven’t mentioned- getStackReg, setStackReg, and read. The first function takes a CPU struct and returns the byte value of the stack register in that struct. The second takes a CPU struct and a byte value, and then sets the stack register within the CPU struct. The last function reads from memory using a specified sixteen bit memory address, and the returns the byte read. These are some of the ‘tool’ functions we mentioned earlier. They’re straightforward, so we’ll leave it to you to figure out the implementation details!

### Instruction Set Implementation

Here comes the fun part! It’s time to implement the instruction set for our CPU. 
Walking through the implementation of each instruction would take forever, and you will pick up quickly on what to do once you implement a few instructions. For those reasons, we’ll present this section in FAQ form, with the questions we think you’ll find yourself asking as you go along.

**Q: Where do I start?**

A: Start by determining what subset of instructions you’ll implement initially! We started by implementing all the instructions present in [Pedro Franceschi’s 6502 program that calculates the 7th fibonacci number](https://gist.github.com/pedrofranceschi/1285964). It’s a good idea to do this because you’ll have a clear goal and you can test the functionality of your CPU as a whole without implementing all the instructions first. Besides, it’d get pretty boring to just try and implement every single instruction all in one go! Make it fun for yourself and build your understanding by implementing enough of your emulator to run a simple program, and then a more complex one, and so on.

Picked the instructions you plan on implementing? Good! Now head on over to this [excellent resource](http://nesdev.com/6502.txt) and read about the first instruction you plan on implementing. We found ourselves referring to this guide constantly throughout the process. After understanding what you need to implement, have at it! Write a function for your instruction that will change the CPU hardware state in the way the guide describes. Then write a test for your implementation, where you initialize a hardware state, run an instruction to change that state, and check that the hardware state changed in the way you expected. Writing tests for each instruction is critical for making development easier and faster! We don’t think this kind of project should be done without writing tests.

**Q: How should I structure the instruction functions I write?**

A: There are many ways to do it! If you’re curious about how we chose to do it, we copied the code structure of fogleman’s implementation of a 6502 emulator in go. Our function declarations for each instruction function look like this:

    void instructionName(CPU *c, OP_CODE_INFO *o);

Since C doesn’t easily support object oriented programming, we pass around a reference to our CPU struct to instruction functions and have them directly modify the emulated hardware state. What is the second argument, _o_? It’s a pointer to a OP_CODE_INFO struct that looks like this:

    typedef struct op_code_info {
        //holds information that instructions need to execute
        int8_t operand;
        //address that operand was fetched from
        uint16_t address;
        //enum describing addressing mode (immediate, zero indexed, etc.)
        MODE mode;
    } OP_CODE_INFO;

Each instruction function examines the OP_CODE_INFO struct for the information it needs to do its job. An instruction function does not always need all the info in the struct. It often uses only the “operand” field. Let’s take the LDX instruction as an example. It takes a byte value and loads it into the X register. It does not need to know the address that this byte value was fetched from, nor does it do anything addressing mode specific once the operand has been fetched. 

    void ldx(CPU *c, OP_CODE_INFO *o){
        setSign(c, o->operand);
        setZero(c, o->operand);
        setRegByte(c, IND_X, o->operand);
    }

The reason for structuring the code this way is to move code that deals with addressing modes out of instruction implementations. Without using this OP_CODE_INFO struct pattern, we would have to write a bajillion functions that are small variations of the same instruction, like ldxImmediate, ldxZeroPage, and so on. The only reason that the addressing mode is available in the OP_CODE_INFO struct at all (as a MODE enum) is that this separation of concerns breaks down with a few odd instructions like LSR and ASL. These instructions have addressing mode dependent behavior even after the operand has been fetched.

If this doesn’t entirely make sense at this point, don’t worry! Just know that if you follow along with this scheme, you should ignore addressing mode dependent behavior for now and trust that some other part of the program will use the addressing mode to load the correct values into the ‘operand’ and ‘address’ in the OP_CODE_INFO struct. Don’t use the mode information at all except in the ASL, LSR, ROL, or ROR instructions!