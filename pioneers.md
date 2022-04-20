the first people to do things, even if arguably it was not a good idea yet.
## first sprite
draws a pencil at the cursor<br>
horrifying code, thanks @vebrun on the discord!
```
sat:cls 0
stt mouse_x x
stt mouse_y y

plt x y 3

adc x + 1
plt x y 2
adc x + 1
plt x y 2
adc x - 2

adc y + 1
plt x y 2
adc y + 1
plt x y 2
adc y - 1

adc x + 1
plt x y 2
adc y + 1
adc x + 1
plt x y 2
adc y + 1
adc x + 1
plt x y 2
adc y + 1
adc x + 1
plt x y 2
adc x - 4
adc y - 3


adc y + 1
adc x + 1
plt x y 3
adc y + 1
adc x + 1
plt x y 3
adc y + 1
adc x + 1
plt x y 3
adc x - 3
adc y - 4

 

adc x + 1
adc y + 1
adc x + 1
plt x y 3
adc y + 1
adc x + 1
plt x y 3
adc y + 1
adc x + 1
plt x y 3
adc x + 2
adc y + 1
adc x - 6
adc y - 4

adc x + 3
adc y + 5
plt x y 2
adc x - 1
adc y - 1

plt x y 2
adc x - 1
adc y - 1
plt x y 2

adc x + 4

plt x y 2
adc x - 1
adc y - 1

plt x y 2
adc x - 1
adc y - 1
plt x y 2


deb x
deb y
flp
jmp sat
```