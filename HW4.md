**Scenario**: An amazing developer working at your company started a new C++ JSON library only to be hired away by a fancy startup, leaving the library half finished and untested! The code written so far is in the lec4 folder. Your job is to finish the code, adding all the standard functionality.

As usual, you will put your code in your ee590/hw4 directory. There is only one problem, with many parts. Each part should have its own test in the test directory. Please name your tests after the item numbers below. Also, please make your tests short and easy to understand. If we can't figure out how your test works, then you will only get partial credit, even if it passes.

1. Add destructors to all the classes developed so far. Note that testing destructors is hard, so you don't need a unit test for this. But we will check the code for your destructors (which should look very simple and readable).

1. Make a new exception class that derives from runtime exception (as in the matrix code) and refactor all throws in the existing code to use the new exception. Make sure to test that runtime exceptions throw the right kind of errors. Note that the developer decided that getting an array out of bounds or a hash key that doesn't exist should result in a runtime error and not return Null.

1. Add a keys method to the Hash class and finish the copy constructor for it. Note that you should use the Array class and your String class (see problem 6). You might need to add some convenience routines to your Array class, such as Array::length. Your should look like the test in test/2.cc passes (it fails now because the copy constructor is not implemented). 

1. Fix the set method for the Hash class so that it does not result in multiple keys.

1. The developer mentioned above wrote code that adjusts the size of an array when the user sets a value beyond the current max index range, but forgot to commit the code. He must have been so excited about his new job that he forgot. You should add this functionality back into the Array class. 

1. Add a String class that derives from Object. Use the <string> type from C++ for the underlying data. Implement the virtual methods required of the new class, in particular String::get().

1. Add a Boolean class that derives from Object. Use the C++ bool type. Implement the virtual methods required of the new class.

1. Test your code with this example JSON by making the appropriate objects, using their set methods, stringifying and printing the result. Spot check the resulting object with get methods, such as by checking that get("C++").get(1).get("adjective") equals "arcane". Note that you may have to add additional functionality beyond the above methods to ensure that this works.
```json
{
  "ee590": "is fun",
  "C++": [ "is", { "adjective": "arcane" } ],
  "Ruby": { "used by": "hipsters", "poetic": true },
  "Java": [ "JavaHomeworkAssignmentTestCodeLibraryAssessorFuncTest", 0, null, "zero", {} ],
  "Javascript": "Resistance is futile"
}
```
