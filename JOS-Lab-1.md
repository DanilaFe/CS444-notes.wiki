## main.S
Port 0x64 is keyboard port. Its bits are as follows:
```
0   Output buffer status (0 = empty, 1 = full) (must be set before attempting to read data from IO port 0x60)
1   Input buffer status (0 = empty, 1 = full) (must be clear before attempting to write data to IO port 0x60 or IO port 0x64)
2   System Flag - Meant to be cleared on reset and set by firmware (via. PS/2 Controller Configuration Byte) if the system passes self tests (POST)
3   Command/data (0 = data written to input buffer is data for PS/2 device, 1 = data written to input buffer is data for PS/2 controller command)
4   Unknown (chipset specific) - May be "keyboard lock" (more likely unused on modern systems)
5   Unknown (chipset specific) - May be "receive time-out" or "second PS/2 port output buffer full"
6   Time-out error (0 = no error, 1 = time-out error)
7   Parity error (0 = no error, 1 = parity error)
```

This means that we poll until we can write to the keyboart IO port. [See here](https://stackoverflow.com/questions/21078932/why-test-port-0x64-in-a-bootloader-before-switching-into-protected-mode).

To enable A20, we write 0xd1 followed by 0xdf to the output port. 0xd1 is a command for the PS/2 controller ([see here](https://wiki.osdev.org/%228042%22_PS/2_Controller)). It tells the controller to forward the next byte to the controller output port. The controller port's bit 1 is what turns on A20 (0xdf is basically a bunch of flags).

GDT = [Global Description Table](https://en.m.wikipedia.org/wiki/Global_Descriptor_Table).

cr0 = [Control Register 0](https://wiki.osdev.org/CPU_Registers_x86#CR0). 

Bit 0 (set during boot via "or 1") = enable protected mode.

[?] ljmp with two arguments + kernel data segment selector?

## main.c

[?] All of main.c

[?] Real vs protected mode

Storage / disk reference [here](https://os.unexploitable.systems/ref.html)

### Disassembly
This was my first time reading disassembled C, and it might also be some of yours. Here's what I learned:

1. SP is pretty volatile. When a function is called, it creates its own __stack frame__. It basically marks a new "bottom"
of the stack via the EBP register (which is pushed onto the stack just before). This means that no matter what you do, right before return,
you set SP to EBP, thus clearning the function's effect on the stack.
2. It looks like the code following this deals with parameter passing. Note the offsets from ebp: 0x8, 0xc, 0x10. All of these differ by 4, and the params are all uint32_t's.
They're passed in via the stack. The return address is pushed after them, as well as EBP (discussed above), which are both 32-bit (4 bytes). Thus, we start 8 bytes in, and read them into registers for easy access.
3. Seems like pa is in ebx and count is in esi.
4. Seems like the symbol table is gone, so the address of bootmain is just 0x7d19 (in case you want to break there)
5. Actually, I'll include a table of useful locations below.
6. This is just asm in general, but here's an [explanation](https://stackoverflow.com/questions/1658294/whats-the-purpose-of-the-lea-instruction) of what `lea` does.
7. `movzwl` zero-extends and moves. Notice that e_phnum is 16-bit, while registers are 32-bit.
8. Why `shl`? Aha! Pointer math :) We need to add the value in e_phnum to a pointer of type Proghdr, which it seems is 32 bytes. So, we move 32*ephnum bytes. Multiplying by 32 is the same as shifting left 5 times.

__Note__: These addresses are compiler dependent. I found them on the server; They may not be the same elsewhere.

|Location|Explanation|
|---|---|
|0x7d0a|`bootmain`|
|0x7cd1|`readseg`|
|0x7d20|Right after `bootmain`'s call to `readseg`|
|0x7d61|Right after `bootmain`'s for loop|
|0x10000c| Entry point|
|0xf010009d| `i386_init` |

## ELF

> The linker encodes the link address in the binary in various ways, such as when the code needs the address of a global variable, with the result that a binary usually won’t work if it is executing from an address that it is not linked for.

[?] ^ Above quote

[?] Does the BIOS's bootloader location determine the ELF header's load address, or is it the other way around?

## Kernel
PG = Paging. We enable paging in the Kernel, which [?] somehow triggers address translation via what I imagine is the GDT? Or whatever is inside `entrypgdir.c`. [?]

### VGA / CGA
[?] Why B8000? Where would I find the specification for this number? Can't seem to see it in the VGA/CGA pages.

0xa55a is a __random value__. Notice `*cp = .. 0xA55A` followed by `if (*cp != 0xA55A)`. This tests if memory is writable. `cp` points to the CGA buffer, and if it's not writeable we have to use MONO instead of CGA.

[?] MONO? CGA? Where are these things explained?
[?] How does VGA / CGA determine what location in video memory it's reading from?

Writing to VGA seems to be in the form (8 bits of attributes)(8 bits of character)
