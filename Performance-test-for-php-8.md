### A - Z tests
This test creates classes A - Z. Class B has a dependency on A, Class C has a dependency on B, all the way down to Z

Class | Dice | DIContainer | PHP-DI | Boiler plate
--- | --- | --- | --- | ---
A|0.28ms|0.37ms|3.64ms|0.22ms
B|2.11ms|1.37ms|5.66ms|0.39ms
C|4.8ms|1.95ms|7.2ms|0.68ms
D|7.26ms|2.85ms|4.97ms|0.65ms
E|5.35ms|3.59ms|5.28ms|0.86ms
F|7.85ms|4.83ms|7.13ms|1.96ms
G|8.2ms|5.92ms|9.48ms|1.08ms
H|10.45ms|5.57ms|5.4ms|1.73ms
I|13.15ms|7.83ms|5.7ms|2.48ms
J|12.55ms|10.19ms|5.59ms|2.19ms
K|18.37ms|9.49ms|5.03ms|2.01ms
L|18.7ms|13.59ms|5.14ms|1.74ms
M|17.59ms|9.47ms|5.13ms|2.72ms
N|18.84ms|13.52ms|5.54ms|2.12ms
O|18.17ms|19.8ms|5.71ms|2.9ms
P|26.37ms|17.73ms|9.76ms|2.17ms
Q|41.78ms|11.97ms|6.31ms|2.3ms
R|28.09ms|17.6ms|4.99ms|2.61ms
S|29.23ms|13.15ms|4.89ms|3.8ms
T|30.22ms|17.23ms|8.68ms|2.75ms
U|26.15ms|15.25ms|6.06ms|3.48ms
V|36.85ms|18.1ms|5.56ms|2.96ms
W|31.86ms|18.94ms|5.72ms|4.84ms
X|38.97ms|21.64ms|5.64ms|4.48ms
Y|36.99ms|20.86ms|7.15ms|3.94ms
Z|38.68ms|18.86ms|6.43ms|3.69ms

### Create class SessionInfo as a singleton and inject it into new instance of ClassHoldingSessionInfoIsUpdated 1000 times
Container | Time
--- | ---
Dice|2.29ms
DiContainer|1.11ms

### Create instance 3 level deep x2 each layer 1000 times
Container | Time
--- | ---
Dice|9.82ms
DiContainer|4.46ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on all the A - Z classes

Container | Time
--- | ---
Dice|493.58ms
DiContainer|308.76ms
PHP DI|39.91ms

### Create AllClassesAToZDependenciesWithDice 1000 times
This class has a dependency on dice, a single instance and AllClassesAToZDependencies

Container | Time
--- | ---
Dice|574.26ms

### Create AllClassesAToZDependencies 1000 times
This class has a dependency on DIContainer, a single instance and AllClassesAToZDependenciesWithDiContainer

Container | Time
--- | ---
DiContainer|323.82ms

### Inject itself into class 1000 times
Container | Time
--- | ---
Dice|1.7ms
DiContainer|0.95ms
