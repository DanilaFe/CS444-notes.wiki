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

[?] All of main.c

[?] Real vs protected mode

Storage / disk reference [here](https://os.unexploitable.systems/ref.html)

