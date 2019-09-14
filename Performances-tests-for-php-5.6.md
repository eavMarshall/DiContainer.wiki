[What is boiler plate code?](https://github.com/eavMarshall/DiContainer/wiki/What-is-boiler-plate-code%3F)

### A - Z tests
This test creates classes A - Z. Class B has a dependency on A, Class C has a dependency on B, all the way down to Z

Class | Dice | DIContainer | PHP-DI | Boiler plate
--- | --- | --- | --- | ---
A|0.55ms|0.45ms|10.93ms|0.19ms
B|1.85ms|1.19ms|24.97ms|0.4ms
C|3.32ms|2.1ms|23.56ms|0.65ms
D|5.08ms|3.03ms|25.62ms|0.96ms
E|6.16ms|4.84ms|25.49ms|1.27ms
F|8.8ms|4.89ms|28.42ms|1.72ms
G|9.83ms|5.38ms|27.69ms|1.77ms
H|11.27ms|6.55ms|23.79ms|2.15ms
I|13.02ms|7.81ms|22.96ms|2.34ms
J|12.8ms|7.64ms|23.18ms|2.16ms
K|15.47ms|8.61ms|22.72ms|2.59ms
L|15.93ms|9.47ms|24.4ms|2.73ms
M|18.51ms|10.52ms|23.22ms|2.97ms
N|18.74ms|10.86ms|24.46ms|4.25ms
O|20.77ms|12.41ms|23.7ms|3.62ms
P|21.27ms|12.74ms|24ms|3.93ms
Q|29.49ms|14.19ms|23.27ms|4.05ms
R|25.42ms|14.63ms|23.1ms|4.46ms
S|28.75ms|15.01ms|23.38ms|5.09ms
T|28.22ms|16.16ms|23.39ms|4.77ms
U|29.42ms|17.03ms|22.46ms|5.47ms
V|31.32ms|17.85ms|23.36ms|5.62ms
W|31.94ms|18.33ms|22.96ms|5.85ms
X|33.18ms|19.9ms|23.88ms|7.75ms
Y|34.54ms|21.24ms|23.52ms|6.04ms
Z|36.73ms|20.56ms|22.58ms|6.59ms

### Create class SessionInfo as a singleton and inject it into new instance of ClassHoldingSessionInfoIsUpdated 1000 times
Container | Time
--- | ---
Dice|2.03ms
DiContainer|1.14ms

### Create instance 3 level deep x2 each layer 1000 times
Container | Time
--- | ---
Dice|9.41ms
DiContainer|7.12ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on all the A - Z classes

Container | Time
--- | ---
Dice|592.64ms
DiContainer|291.67ms
PHP DI|179.37ms

### Create AllClassesAToZDependenciesWithDice 1000 times
This class has a dependency on dice, a single instance and AllClassesAToZDependencies

Container | Time
--- | ---
Dice|516.82ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on DIContainer, a single instance and AllClassesAToZDependenciesWithDiContainer

Container | Time
--- | ---
DiContainer|328.05ms

### Inject itself into class 1000 times
Container | Time
--- | ---
Dice|1.61ms
DiContainer|1.61ms