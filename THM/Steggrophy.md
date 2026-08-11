
to check othe files inside img
```shell
steghide info gum_room.jpg
steghide extract -sf room.jpg
```
- file
- strings `strings -n 10 <filename>`
- exiftool
- binwalk  `binwalk -e <filename>`

## Non jph
xxd img | head
hexedit img



## Decode
rot13
**echo -n “wbxre” | tr ‘A-Za-z’ ‘N-ZA-Mn-za-m'**
y2RPJ4QaPF!B
y2RPJ4QaPF!B