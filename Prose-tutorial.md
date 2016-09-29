Welcome to the prose-tutorial wiki!

In this tutorial, we will learn how to synthesize programs for learning string transformations. 
 
## Part 1: Writing your first witness function

1. Checkout the "part1" branch. There are 4 important components in this branch: 

** ProseTutorial/grammar/substring.grammar - It contains the syntax of the DSL that represents string transformations

** ProseTutorial/Semantics.cs - It contains the semantics of our DSL

** ProseTutorial/WitnessFunctions.cs - It contains the witness functions used by Prose to learn programs using examples

** ProseTutorial/SubstringTest.cs - It contains test cases that we will use to guide the tutorial. 


1. Run the testcase "TestSubstringProgram". It should pass. This test case shows how to manually write a program in our DSL and then use this program to extract a substring from an input string. 

1. Run the testcase "TestLearnSubstringSingleExample". It should fail. This test case learns a substring program from an example and test whether the actual output of the program matches the expected one. 

* Prose cannot learn a substring program for this test case because we didn't implement all witness functions. 

* Go to the WitnessFunctions class and implement the missing ones.

* Make the test case pass  

4. The completed code for this part of the tutorial can be found in the branch "part1-complete"