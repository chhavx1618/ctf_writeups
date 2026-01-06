# Learning RE

## CTFs

Starting out

### 1. Introduction to RE - https://crackmes.one/crackme/6940b5870992a052ab22235b

A very simple crackme. You get a zip file which contains an executable, 'passguess'.
You have to run it, and it asks for a password. To find the password, you start looking into the executable.
You can check the filetype, and do the usuals. Then you should run the 'strings _' command on the file.

You will find a bunch of stuff, some readable, some not. You will come across this snippet - 

```
PTE1
u3UH
7Wtyr
Guess The Pass: 
%255s
[OK] Passowrd Found
[ERROR] Password is incorrect
;*3$"

```

Well, certainly the password is somewhere right there. Try all the three-four combinations given there, one of them has got to be it.

```
$ ./passguess
Guess The Pass: %255s
[ERROR] Password is incorrect

$ PTE1
PTE1: command not found

$ ./passguess
Guess The Pass: PTE1
[ERROR] Password is incorrect

$ ./passguess
Guess The Pass: u3UH
[ERROR] Password is incorrect

$ ./passguess
Guess The Pass: 7Wtyr
[OK] Passowrd Found

```
Yay!


### 2. 

