# Move Method
A method is using or used by more features of another class than the class on which it is defined.

*Create a new method with a similar body in the class it uses most*

## Mechanics 

1. Examine all features used by the source method that are defined on the source class. Consider whether they also should be moved. 
2. Check the sub- and superclasses of the source class for other declarations of the method. 
3. Declare the method in the target class. 
4. Copy the code from the source method to the target. Adjust the method to make it work in its new home. 
5. Compile the target class
6. Determine how to reference the correct target object from the source 
7. Turn the source method into a delegating method
8. Compile and test 
9. Decide whether to remove the source method or retain it as a delegating method
10. If you remove the source method, replace all the references with references to the target method. 
11. Compile and test 