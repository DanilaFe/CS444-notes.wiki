## System Calls
System calls assume `currenv` is real. This is because `currenv` IS real unless there is a kernel bug! System calls are by definition a way to give control back to the kernel from a user process. If the kernel is system calling itself...why would it do that?
