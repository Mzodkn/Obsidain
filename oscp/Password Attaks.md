[[Hydera]]
cewl tool

### Wordlists

```
moz:$y$j9T$bGgKlWrcrtyhR/2Iea7Wb.$bRyUnGlME4c41I.esCrQKoEcbw.1M/bZxH9Z307TyV6:20271:0:99999:7:::
$y$ =ecn type

sam files \ LSA local secirout authority 
\windows\sys32\confug\sam
reg sam
```

Hashes 
NTLM/NT
1. LM hash algorithm (Win XP)
- the maximum pass is 14 character 
- the pass is convert to uppercase
- Null padded to 14 bytes if its not 14 char
- split into two 7-byte halves
- The values are used to create two  DES Keys (56bit).
1. NTLM Hashes
- NTLM authentication
```
- Auth Req - client
- NTLM challenge -server 
- NTLM Res - client
- Confirmation/Denial - server
```

Pass the hash attack PTH