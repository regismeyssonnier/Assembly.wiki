## 1. Kill

The function `kill` in the file **kill.asm** _**kill all the process**_ in the computer !!!!!

```assembly
    kill:
    	enter 0, 0
    	;push rbp
    	;mov rbp, rsp
    	mov rax, 62
    	mov rdi, [rbp+24]   ; all proc
    	mov rsi, [rbp+16] ; SIGKILL
    	syscall  
    	leave
    	;mov rsp, rbp
    	;pop rbp
    	ret
```

## 2. Call the function Kill

The function **kill** is called like that in the **code** with this parameter (below).

```assembly
        push 2295
    	push 9
    	call kill 
