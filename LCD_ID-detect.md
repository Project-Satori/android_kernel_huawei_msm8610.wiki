```c
function: get lcd id by gpio

*data structure*
*	   ID1	  ID0   * 
 *	----------------- * 
 *	|   |   |   |   | * 
 *	|   |   |   |   | * 
 *	----------------- *
 For each Gpio :
		00 means low  ,
		01 means high ,
		10 means float,
		11 is not defined,

 lcd id(hex):
 0	:ID0 low,	ID1 low
 1	:ID0 high,	ID1 low
 2	:ID0 float,	ID1 low

 4	:ID0 low,	ID1 high
 5	:ID0 high,	ID1 high
 6	:ID0 float,	ID1 high

 8	:ID0 low,	ID1 float
 9	:ID0 high,	ID1 float
 A	:ID0 float,	ID1 float, used for emulator
 ***************************************************************/
/*
G730:
BOE:     ID[1:0]   {1:1} --->is is 5
tianma:  ID[1:0]   {0:0} --->id is 0
youda:   ID[1:0]   {1:0} --->id is 4
BYD:     ID[1:0]   {0:1} --->id is 1


BOE    IC     NT35517 
tianma IC     HX8389-B 
youda  IC     RM68190 
BYD    IC     NT35517 
```