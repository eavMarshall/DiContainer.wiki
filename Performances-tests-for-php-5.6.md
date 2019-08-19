[What is boiler plate code?](https://github.com/eavMarshall/DiContainer/wiki/What-is-boiler-plate-code%3F)

### A - Z tests
This test creates classes A - Z. Class B has a dependency on A, Class C has a dependency on B, all the way down to Z

Class | Dice | DIContainer | PHP-DI | Boiler plate
--- | --- | --- | --- | ---
A|0.71ms|0.66ms|11.91ms|0.26ms
B|2.36ms|1.6ms|28.22ms|0.52ms
C|4.21ms|2.56ms|28ms|0.83ms
D|5.91ms|3.54ms|27.83ms|1.11ms
E|7.61ms|4.54ms|27.85ms|1.41ms
F|9.25ms|5.47ms|28.09ms|1.69ms
G|11.02ms|6.47ms|28.22ms|1.97ms
H|14.96ms|11.34ms|32.04ms|2.35ms
I|15.05ms|8.95ms|29.74ms|2.68ms
J|17.39ms|10.06ms|29.46ms|3.17ms
K|21.74ms|11.99ms|30.74ms|3.23ms
L|20.63ms|12.68ms|31.13ms|3.58ms
M|22.74ms|13.6ms|30.5ms|3.87ms
N|24.17ms|14.13ms|29.48ms|4.08ms
O|25.79ms|14.97ms|29.26ms|4.52ms
P|27.89ms|16.59ms|29.68ms|5.03ms
Q|29.89ms|17.26ms|29.47ms|5.28ms
R|30.01ms|17.5ms|27.96ms|5.39ms
S|31.65ms|18.32ms|28.02ms|5.69ms
T|33.21ms|19.22ms|27.93ms|5.92ms
U|35.06ms|20.72ms|28.21ms|6.34ms
V|36.76ms|21.26ms|27.86ms|6.65ms
W|38.71ms|22.21ms|27.91ms|6.96ms
X|40.67ms|23.35ms|28.24ms|7.35ms
Y|42.76ms|24.62ms|27.99ms|7.7ms
Z|44.47ms|25.31ms|27.89ms|7.98ms

### Create class SessionInfo as a singleton and inject it into new instance of ClassHoldingSessionInfoIsUpdated 1000 times
Container | Time
--- | ---
Dice|2.59ms
DiContainer|1.47ms

### Create instance 3 level deep x2 each layer 1000 times
Container | Time
--- | ---
Dice|10.25ms
DiContainer|7.67ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on all the A - Z classes

Container | Time
--- | ---
Dice|595.47ms
DiContainer|345.75ms
PHP DI|216.16ms

### Create AllClassesAToZDependenciesWithDice 1000 times
This class has a dependency on dice, a single instance and AllClassesAToZDependencies

Container | Time
--- | ---
Dice|683.76ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on DIContainer, a single instance and AllClassesAToZDependenciesWithDiContainer

Container | Time
--- | ---
DiContainer|354.46ms

### Inject itself into class 1000 times
Container | Time
--- | ---
Dice|2.1ms
DiContainer|0.31ms