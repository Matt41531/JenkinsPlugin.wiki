Project Description: Jenkins plugin used to automatically test random inputs and generated edge cases where applicable. This plugin will use a Junit test written by the user and then fill in the inputs with the randomly generated inputs, thus to make testing a breeze!



1: 	
Title: Test Random Inputs Type Bool

	Priority: 1
	
Units (Story Points): 1

	As a user, I want to test random inputs of type bool so that I can quickly check if my test cases work correctly.

2: 	
Title: Test Random Inputs Type Int

	Priority: 1
	
Units (Story Points): 1

	As a user, I want to test random inputs of type int so that I can quickly check if my test cases work correctly.

3: 	
Title: Test Random Inputs Type Double/Float

	Priority: 1
	
Units (Story Points): 1

	As a user, I want to test random inputs of double/float so that I can quickly check if my test cases work correctly.

4: 	
Title: Test Random Inputs Type Char

	Priority: 2
	
Units (Story Points): 3

	As a user, I want to test random inputs of type char so that I can quickly check if my test cases work correctly.

5: 	
Title: Test Random Inputs Type String

	Priority: 2
	
Units (Story Points): 3

	As a user, I want to test random inputs of type string so that I can quickly check if my test cases work correctly.

6: 	
Title: Test Type Errors for Generic E

	Priority: 2
	
Units (Story Points): 5

	As a user, I want to test that different inputs for Generic type <E> do not crash the program.

7: 	
Title: Test Comparison Edge Cases <,>,=

	Priority: 3
	
Units (Story Points): 8

	As a user, I want to test the edge cases for comparisons for my test cases to ensure they work as intended.

8: 	
Title: Test Edge Cases for -,+(ints)

	Priority: 3
	
Units (Story Points): 8

	As a user, I want to automatically have the edge cases determined by the plugin and then test those edge cases for -,+.

9: 	
Title: Test Edge Cases for -,+(float/double)

	Priority: <3>
	
Units (Story Points): 8

	As a user, I want to automatically have the edge cases determined by the plugin and then test those edge cases for -,+ for floats and doubles.

10: 	
Title: Test Edge Cases for *(ints)

	Priority: 3
	
Units (Story Points): 8

	As a user, I want to automatically have the edge cases determined by the plugin (positive and negative) and then test those edge cases for *.

11: 	
Title: Test Edge Cases for /(ints)

	Priority: 3
	
Units (Story Points): 8

	As a user, I want to automatically have the edge cases determined by the plugin (rounding errors, negatives) and then test those edge cases for /.

12: 	
Title: Test Edge Cases for *(float/double)

	Priority: 3
	
Units (Story Points): 8

	As a user, I want to automatically have the edge cases determined by the plugin and then test those edge cases for * for floats and doubles.

13: 	
Title: Test Edge Cases for /(float/double)

	Priority: 3
	
Units (Story Points): 13

	<As a user, I want to automatically have the edge cases determined by the plugin and then test those edge cases for / for floats and doubles.>


  Iteration 1:

** Week 1:
Set up infrastructure for the plugin project

** Week 2:
Create code to generate random numbers for ints and bools, as the first step toward testing random inputs
   
  Iteration 2:

** Week 3:
<Test Random Inputs Type Bool (1)>
<Test Random Inputs Type Int (2)>

** Week 4:

<Test Random Inputs Type Double (3)>
<Test Random Inputs Type Char (4)>

  Iteration 3:

** Week 5:
<Test Random Inputs Type String (5)>

** Week 6:
<Test Random Inputs Type Generic (6)>

User Story 13 Tasks:
Task A: Open up the code, to allow searching

Task B: Look at the code for float and double division

Task C: Do all the other edge cases for other operations to simplify the expression

Task D: All that is left to do now is set the x to 0 or a negative int for the division operation edge case
