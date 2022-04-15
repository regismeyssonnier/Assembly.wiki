## 1. Link symbolic

The file **lnk.asm** can create a _**symbolic link**_ for a file where you want.

It asked you what is the file where you **want** to create the **link** and the **destination** where you want to put the 

_**link symbolic**_ (**shortcut**).


## 2. Syscall link

The _**syscall link**_ is called to create this **link**.

```assembly
    link:
    	enter 0, 0
    	mov rax, 86 
    	mov rdi, [rbp+24] 
    	mov rsi, [rbp+16] 
    	syscall  
    	leave
    	ret