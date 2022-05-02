if cost is unspecified, it can be assumed to be 0.
#### a,b,c,x,y
general purpouse registers. can hold any lua number as of currently. (planned: change to 16.16 fixxed point)
#### t
condition register. for the most part works like a general purpouse register, but its value is set by [[tst|instructions#tst-test]] and checked by [[cjp|instructions#cjp-conditional-jump]].
#### stka/stk
stack register. reads are pops, writes are pushes. (the stack is contained within memory, see the wiki page on memory for more)<br>
**warning: no safety as of yet for pushing past the maximum size, will start to overwrite other portions of memory**
#### stkb
similar to stka, but occupies a different memory position.