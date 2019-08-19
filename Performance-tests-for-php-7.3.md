[What is boiler plate code?](https://github.com/eavMarshall/DiContainer/wiki/What-is-boiler-plate-code%3F)

### A - Z tests
This test creates classes A - Z. Class B has a dependency on A, Class C has a dependency on B, all the way down to Z

Class | Dice | DIContainer | PHP-DI | Boiler plate
--- | --- | --- | --- | ---
A|0.32ms|0.27ms|2.21ms|0.16ms
B|0.94ms|0.73ms|3.72ms|0.44ms
C|1.67ms|1.15ms|3.71ms|0.44ms
D|2.31ms|1.55ms|5.73ms|1.05ms
E|6.2ms|2ms|3.37ms|0.59ms
F|3.63ms|2.49ms|3.42ms|1.02ms
G|4.85ms|2.85ms|3.4ms|0.77ms
H|4.87ms|3.24ms|3.34ms|0.9ms
I|5.58ms|3.71ms|3.86ms|1.01ms
J|7.76ms|4.1ms|3.35ms|1.09ms
K|6.78ms|4.48ms|3.3ms|1.2ms
L|7.5ms|4.86ms|3.33ms|1.28ms
M|8.15ms|5.37ms|3.31ms|1.37ms
N|8.76ms|5.74ms|3.31ms|1.49ms
O|9.35ms|6.13ms|3.39ms|1.58ms
P|10.01ms|6.58ms|3.33ms|1.67ms
Q|10.72ms|7.17ms|3.38ms|1.77ms
R|11.31ms|7.56ms|3.33ms|1.9ms
S|13.28ms|8ms|3.41ms|2.03ms
T|12.98ms|8.41ms|3.65ms|2.25ms
U|15.5ms|8.75ms|3.32ms|2.26ms
V|14.44ms|9.01ms|3.32ms|2.3ms
W|17.04ms|9.61ms|3.38ms|2.52ms
X|16.39ms|10.34ms|3.48ms|2.86ms
Y|16.7ms|10.91ms|3.48ms|2.87ms
Z|17.57ms|11.02ms|4.55ms|2.71ms

### Create class SessionInfo as a singleton and inject it into new instance of ClassHoldingSessionInfoIsUpdated 1000 times
Container | Time
--- | ---
Dice|1.18ms
DiContainer|0.71ms

### Create instance 3 level deep x2 each layer 1000 times
Container | Time
--- | ---
Dice|4.06ms
DiContainer|3.06ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on all the A - Z classes

Container | Time
--- | ---
Dice|232.75ms
DiContainer|151.44ms
PHP DI|22.47ms

### Create AllClassesAToZDependenciesWithDice 1000 times
This class has a dependency on dice, a single instance and AllClassesAToZDependencies

Container | Time
--- | ---
Dice|238.37ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on DIContainer, a single instance and AllClassesAToZDependenciesWithDiContainer

Container | Time
--- | ---
DiContainer|152.79ms

### Inject itself into class 1000 times
Container | Time
--- | ---
Dice|1.33ms
DiContainer|0.13ms