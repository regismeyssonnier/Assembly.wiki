## 1. Spamu

The program **spamu** can send some _**data AAAAAAAA**_ to a **server** and try to **flood it** with all the amount of data sent.

## 2. What is it ?

This program may be a joke or annoying for some people. It's a very complicated program.

## 3. Use Socket UDP

The data are sent by the _**UDP protocol**_. The **`socket`** syscall do that.

```assembly
    socket:
    	enter 0, 0
    	mov rdx, 17  ;udp
    	mov rsi, 2   ;SOCK_DGRAM
    	mov rdi, 2   ;AF_INET
    	mov rax, 41
    	syscall
    	leave
    	ret

```

## 4. How to use it ?

The program ask you the **IP address** and the **port** of the target.
