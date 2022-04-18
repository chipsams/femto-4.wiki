if cost is unspecified, it can be assumed to be 0.
#### a,b,c,x,y
general purpouse registers. can hold any lua number as of currently. (planned: change to 16.16 fixxed point)
#### t
condition register. for the most part works like a general purpouse register, but its value is set by [[tst|instructions#tst-test]] and checked by [[cjp|instructions#cjp-conditional-jump]].
#### rnd
cost: 1 cycle/access<br>
random register. as of current, returns a random integer from 0-255 (planned: return random number >=0 and <1.)
#### stk
stack register. reads are pops, writes are pushes. (the stack is contained within memory, `0x360 - 0x3ff`, with the pointer to the head at 0x35f)<br>
**warning: no safety as of yet for pushing past the maximum size, will start to overwrite other portions of memory**

