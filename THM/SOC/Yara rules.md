A SOC tool used to identified malicious files.
## Yara rule is build from several key element
- **Metadata** : information about the rule itself.`Creater, date,etc . .`
- **Strings** : The clues YARA search for :`text, byte sequence,` or regular expression  that mark SUS content
- **Conditions** : the logic that decides when the rule triggers , 

```php
rule TBFC_KingMalhare_Trace
{
    meta:
        author = "Defender of SOC-mas"
        description = "Detects traces of King Malhare’s malware"
        date = "2025-10-10"
    strings:
        $s1 = "rundll32.exe" fullword ascii
        $s2 = "msvcrt.dll" fullword wide
        $url1 = /http:\/\/.*malhare.*/ nocase
    condition:
        any of them
}
```
## Strings
there is three main main types of it
### Text strings
the most common one ,represent words or short text fragments that might appear in a file ,script ,or memory. By default its ASCII and case sensitive 
- **Case-insensitive strings - nocase** `Ignore letter casing`
```php
strings:
    $xmas = "Christmas" nocase
```
- **Wide-character strings - `wide ascii`**
- **XOR strings - xor**
- **Base64 strings - base64, base64wide**

### **Hexadecimal strings**
```php
rule TBFC_Malhare_HexDetect
{
    strings:
        $mz = { 4D 5A 90 00 }   // MZ header of a Windows executable
        $hex_string = { E3 41 ?? C8 G? VB }

    condition:
        $mz and $hex_string
}
```

### **Regular expression strings**
```php
rule TBFC_Malhare_RegexDetect
{
    strings:
        $url = /http:\/\/.*malhare.*/ nocase
        $cmd = /powershell.*-enc\s+[A-Za-z0-9+/=]+/ nocase

    condition:
        $url and $cmd
}
```
## Conditions 
The condition tells YARA  when the rule should trigger.
```php
//Match a single string
condition:
	$xmas
//match any strings will trigger if cathe any sign
condition:
	any of them
//Mathc all strings
condition:
all of them
//logics :and or, not
condition:
    ($s1 or $s2) and not $benign
//comparisons like: filesize, entrypoint, or hash
condition:
    any of them and (filesize < 700KB)


```