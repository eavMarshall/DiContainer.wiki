[What is boiler plate code?](https://github.com/eavMarshall/DiContainer/wiki/What-is-boiler-plate-code%3F)

### A - Z tests
This test creates classes A - Z. Class B has a dependency on A, Class C has a dependency on B, all the way down to Z

Class | Dice | DIContainer | PHP-DI | Boiler plate
--- | --- | --- | --- | ---
A|0.42ms|0.28ms|2.31ms|0.15ms
B|0.97ms|0.74ms|3.59ms|0.27ms
C|1.69ms|1.18ms|3.63ms|0.36ms
D|2.37ms|1.6ms|3.37ms|0.51ms
E|5.73ms|3.46ms|5.95ms|1ms
F|5.9ms|4.05ms|4.3ms|0.74ms
G|4.38ms|2.87ms|3.41ms|0.77ms
H|4.99ms|3.25ms|3.46ms|0.88ms
I|5.55ms|3.73ms|3.53ms|1ms
J|6.27ms|4.36ms|3.85ms|1.12ms
K|7.18ms|4.97ms|3.63ms|1.22ms
L|8.35ms|5.77ms|3.63ms|1.25ms
M|8.13ms|5.39ms|3.36ms|1.39ms
N|8.8ms|5.79ms|3.42ms|1.48ms
O|9.38ms|6.28ms|3.45ms|1.54ms
P|10.07ms|6.66ms|3.51ms|1.72ms
Q|10.92ms|7.53ms|3.81ms|1.9ms
R|12.15ms|7.56ms|3.72ms|1.92ms
S|12.89ms|8.68ms|3.54ms|2.11ms
T|13.06ms|8.41ms|3.42ms|2.18ms
U|13.66ms|9.04ms|3.74ms|2.26ms
V|14.25ms|9.77ms|3.61ms|2.43ms
W|14.83ms|9.9ms|3.43ms|2.49ms
X|15.62ms|11.29ms|3.59ms|2.77ms
Y|16.06ms|10.96ms|3.35ms|2.77ms
Z|17.14ms|11ms|3.41ms|2.71ms

### Create class SessionInfo as a singleton and inject it into new instance of ClassHoldingSessionInfoIsUpdated 1000 times
Container | Time
--- | ---
Dice|1.14ms
DiContainer|0.69ms

### Create instance 3 level deep x2 each layer 1000 times
Container | Time
--- | ---
Dice|4.34ms
DiContainer|3.05ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on all the A - Z classes

Container | Time
--- | ---
Dice|275.68ms
DiContainer|155.66ms
PHP DI|24.12ms

### Create AllClassesAToZDependenciesWithDice 1000 times
This class has a dependency on dice, a single instance and AllClassesAToZDependencies

Container | Time
--- | ---
Dice|235.29ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on DIContainer, a single instance and AllClassesAToZDependenciesWithDiContainer

Container | Time
--- | ---
DiContainer|153.15ms

### Inject itself into class 1000 times
Container | Time
--- | ---
Dice|1.6ms
DiContainer|0.71ms