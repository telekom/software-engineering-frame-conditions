# Property Based Testing
This is a form of randomized testing similar to [fuzzing](#fuzzing). The goal here is to give random input to functions and systems and let them run on the input and then afterwards check if the output fulfills specific properties.  It is applicable to unit, integration, and system testing.  In case of blackbox testing it is often used to create a model of the behavior of the blackbox regarding a specific property and test the system by feeding multiple requests or commands into the blackbox and checking if the replies correspond to the model itself.

## Main advantages
* Property based test verify the behavior of a component instead of testing a single aspect thus capturing the very same

## Challenges
* Like [fuzzing](#fuzzing), choosing the appropriate tool is very important

## Tools
* Java: [junit-quickcheck](http://pholser.github.io/junit-quickcheck) (on top of junit)
