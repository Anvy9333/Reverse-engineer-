# [HiddenFlag]

**Platform:** crackmes.one

**Difficulty:** 2.0

**Category:** Reverse Engineering

**Date solved:** 2026-11-30

**Tools:** Ghidra 

**Author:** micky23310

---

## Challenge

Flag discovery through static analysis

- File name: HiddenFlag.exe
- Arch: x86-64
- language: C/C++


## Analysis

Starting from the entry function we follow the function calls to end on this specific function:

`FUN_140001802`


![alt text](image.png)

This is where the program asks the user to enter a flag and compare it to the real flag value.


`longlong local_38 [5];` is allocated as space on the stack. It is reused in multiple functions so we can assume it is the flag buffer for the user input. Let's rename it to `FlagBuffer` 

There are a lot of functions calls we can't analyse all of them so let's directly look for the comparison function

```c
uVar4 = FUN_140001760(FlagBuffer);
  if ((char)uVar4 == '\0') {
    FUN_1400c3930((longlong *)&DAT_1400ccbe0,"Wrong flag. Try again.\n",param_3,param_4);
    uVar4 = 1;
  }
  else {
    FUN_1400c3930((longlong *)&DAT_1400ccbe0,"Correct! You found the hidden flag.\n",param_3,param_4
                 );
    uVar4 = 0;
  }

``` 


## Solution

Inside `FUN_140001760` 

```c

undefined8 FUN_140001760(undefined8 *FlagBuffer)

{
  byte bVar1;
  longlong lVar2;
  undefined8 uVar3;
  byte *pbVar4;
  char *pcVar5;
  ulonglong local_10;
  
  lVar2 = FUN_140032230((longlong)FlagBuffer);
  if (lVar2 == 0x1c) {
    for (local_10 = 0; local_10 < 0x1c; local_10 = local_10 + 1) {
      pbVar4 = (byte *)FUN_1400328c0(FlagBuffer,local_10);
      bVar1 = *pbVar4;
      pcVar5 = (char *)FUN_14002dc80(0x1400ce050,local_10);
      if ((byte)((char)local_10 * '\x03' + (bVar1 ^ 0x5a)) != *pcVar5) {
        return 0;
      }
    }
    uVar3 = 1;
  }
  else {
    uVar3 = 0;
  }
  return uVar3;
}

``` 
Let me explain this code :

`FUN_140032230` checks if the flag size is correct (here 28)
`FUN_1400328c0` returns a pointer to the character at the current index; *pbVar4 then reads that byte.
`FUN_14002dc80(0x1400ce050,Counter)` is the interesting part, it takes 2 values : one from the memory and the second is the Counter (local_10) 
 
 ```c
 {
  if (0x1b < Counter) {
    FUN_1400c6f00(2.65291210560157e-314,0xdb,2.65291198702582e-314,0x1400ce2d2);
  }
  return Counter + 0x1400ce050;
}

 ``` 
 This function returns the address of byte Counter in the array at 0x1400ce050
 This value is the key and in fact when we check in the bytes we find : 

 ![alt text](image-1.png)


Last step is to retrieve the flag using the comparison formula

``` c      
if ((byte)((char)Counter * '\x03' + (bVar1 ^ 0x5a)) != *pcVar5) {
        return 0;
}
```  

expected[i] =  i-th byte of the array at 0x1400ce050

1) Start from expected[i]
2) Subtract counter * 3
3) XOR with 0x5a
4) all is mod 256 (that is the (byte) cast) 

flag[i] = ((expected[i] - i*3) & 0xFF) ^ 0x5a (see solver script)

[solver script](solver.py)

## Technique learned

- Do not try to reverse all functions, focus on the functions that directly impact the goal
