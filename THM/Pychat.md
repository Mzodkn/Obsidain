heloo guys i am moaz yasir a beginer and this my first write up for an easy THM room and how i couldn't solve it 
i hope you find it help full and remember to avoide my mistakes.
obviously i start scaning with nmap
`nmap IP` just real quaick scan `remeber to scna all the port at some point`
and i opend firefox and type the ip but no result found so no web http
the scan result outpot 2 ports
3000 unknow and 21 ssh
i focused on 3000 port  and retype it in my browser
nothing found again ) :
so i used `nc -nv IP 3000` 

idk what is this but it looks like a chat sevices and its askign to search for it in github and i did , and oh boi almost half hour i wasted it
the first mistake i did is i didn't i didn't type thm or tryhackme in serach pychat github and taht bring for me another repo with the same name 
so i was searching in alot of files thinking i will find somthing 
at this point i was shoked  this is an easy challange untle i  didn't know what to do so . . . i opend a write up ,sorry i couldn't think of anything else :( 
and in the write up it open another repo . . .  i close it for now and search for the other github page and suprisingly it was clear with the source code

see in the source tehre is tow functions 
one `[MESSAGE]` and its useless and the other `[REPORT]` which run a bash command and include the name inside it 
you know what it means os injection time 
i did this 
and i get a shell but it was not usefull as no data is being returend 
i was suprised and wondering why my reverse shell is working but no data is being returend 
there was an error every time  i get connection to the server  i though it was the problem and google it nut nothing worked 
untle now i was thinkin the doce is being executed as :
so i asked gemini about why is this happing 
and its said to add ; to the end of my payload , wait a min whu is that? 
as most of you see from mu prespective the echo was't make any sense but i though its part of the echo command
my code wasn't including at the end , it was including at the center of the code 
i added ; and finaly it works 
i stabilized my shell which took 5 min to end idk why 
i get the firest flag which is easy 
now for pri esculation which i love 
sudo -l 
a nopass for python script nice 
ls -la on it , cant edit it , no problem sure it wil be like other boring ctfs just command ijnection 
no the code way importing another libary and interactin with it 
no inputs is being aasked 
i run find / -type f 
and ther was alot of thins couldn;t determine which one 
asked gemini , but no usefull tips 
so i went back to the write up again : 0 
he used grep comare.py which is that lib 
after  i get this info i went back to it and try my best 
i cant eedit it also 
and there is nothing importint with it . at this time i spend alot of time tring to solve it and my free time is about to end 
itook the hole sudo -l to gemini 
and before i complete i want to tell you something i get it very delyed , if you found somting sus dont hesitete and explore it 
in the comand ther was pythonpath
this the first time i see it but i did't have any ides about it
gemini response with we can jus modify the path 
what i thought the only path is just path 
search very fast about it and get with somthing python lib hijacking
it recommend to create a file with the same compare.py name and take its path to pythonpath here the original code 
but i did't do it imedily because i am tring to learn , so i just add the path and run sudo ---- 
nothing works  back to this code...
i run it and i get a root access

