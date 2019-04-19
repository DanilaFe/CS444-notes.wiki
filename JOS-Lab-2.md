## Page directory
* Why `-KERNBASE` in `entry_pgdir`? Because the symbols are resolved based on the link addres, which is high (link high, load low). Since we link exactly KERNBASE bytes above
where we load, we subtract to get the physical address.
* We obviously need the physical addresses here because otherwise we'd get stuck in a virtual address lookup loop.

## Files
memlayout.h:148
* Why [?] does it point to itself? Design decision? Numbers work out? Is it because of where we store the PD?
* [UVPT, UVPT+PGSIZE) because 1 page directory entry covers that much
* This entry points at the entire directory. The remaining 22 bits of the address become the index into the page directory.
* But we're interpreting the page directory as a page table! So instead of going to a physical page, we go to a page table, one whose number corresponds to bits 22:12.
* Finally, the address 12 bits are added to the page table. We use the last 12 bits to access the part of that page that we need.
* The result is that we can look at any page table!

kclock.h & kclock.c:
* Manual [here](https://www.nxp.com/docs/en/data-sheet/MC146818.pdf)
    * The component has 50 bytes of ram.
    * Seems like this little chip is wehre the BIOS stores memory info
    * Uses port 70 to interface.

pmap.c & pmap.h:
* [?] What units is BASELO and so on? Why divide by 1024?
* Kernel crashes when commenting out tests. This is because the virtual table setup function itself sometimes needs to reach pretty far into memory, which isn't mapped by the entry table we get. Once we get more memory and switch to the more robust table, it's fine.
