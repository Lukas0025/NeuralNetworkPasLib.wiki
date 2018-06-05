# Welcome to the NeuralNetworkPasLib wiki!

here you will find documentation of the output functions offered by the library.

**Functions:**

[Create](Create)

[RandomSynapticWeights](RandomSynapticWeights)

[learn](learn)

[think](think)

[targetToOutput](targetToOutput)

[outputToTarget](outputToTarget)

**Variable:**

[synapticWeights](../wiki/VAR:-synapticWeights)

**Constants:**

```
numOfinputs = 2; // number of inputs (+1)
```
The number of symptoms that help the neuronal network help determine the probability of individual facts. For example, the number of blue circles or the age of people. It is always necessary to enter the numbers 0 and 1 and the numbers between them. Thus, the number of blue circles can be entered as `number of blue circles / number of all circles`.
```
numOfoutupts = 0; // number of outputs (+1) 
```
It's the number of different facts you want to decide whether they are true or not. For example, the number 1 or number 2 are two different facts about which we can determine whether they are true or not -> for this sample would be 1 (fact 0 and fact 1).


**types:**

```
inputArray = array [0 .. numOfinputs] of integer;
outputArray = array [0 .. numOfoutupts] of double;
synapticArray = Array [0 .. numOfoutupts, 0 .. numOfinputs] of double;
```