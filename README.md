# Lab Reflection: Git Version Control + Debugging (BuggyProgram)

## Student name
Abu Koroma.

## GitHub Repository URL
Paste your GitHub repository URL here.

---https://github.com/abkoroma/cmsc-project.git

# Commit 1: Initial Commit

## What did you include in this commit?
- The BuggyProgram starter project, the Task1Test, Task2Test and Task3Test JUnit classes, and README.md, with no changes to the code.

## What was the purpose of this commit?
- To save the untouched starting version as a baseline, so every later fix can be compared against it.

---To save the untouched starting version as a baseline, so every later fix can be compared against it.

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
-Task1Test, I fixed the getGrade function to verify if test is >= 90 and if test >= 80

## What was the issue in the code?
-The "Meets" and "Exceeds" labels were swapped, and the comparisons used > instead of >=, so the boundary scores of 90 and 80 were classified wrongly.

## What change did you make to fix it?
-I returned "Exceeds" for scores of 90 or higher, "Meets" for 80 or higher, and "Does Not Meet" otherwise, using >=.

## How did the tests help guide your fix?
-The failing boundary tests showed exactly which scores were wrong, so I could tell that both the labels and the comparison operators needed to change.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
-Task2Test

## What was the issue in the code?
-The sum started at 1 instead of 0, which made every result one too high, and the loop condition i <= values.length went past the end of the array and caused an ArrayIndexOutOfBoundsException.

## What change did you make to fix it?
-I initialized sum to 0 and changed the loop condition to i < values.length.

## How did the tests help guide your fix?
-One group of failures showed answers off by exactly 1, which pointed to the starting value, and the exception pointed to the loop bound.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-Task3Test

## What was the issue in the code?
- None. All Task3Test cases passed when I ran them against the original sumRange method.

## What change did you make to fix it?
- No change to the logic was needed. I only updated the README to record this result.

## How did the tests help guide your fix?
- The tests confirmed that the method already handled the cases they covered, so I avoided changing working code. This showed me that a passing test suite is evidence a method is correct, and that not every method needs a fix.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-Task 1, because the failing tests clearly showed that the labels and the boundaries were wrong, and the fix was a small change.

## Which task was the most difficult? Why?
- Task 2

## How did Git help you track your progress through the debugging process?
- Each commit saved one fixed method, so I could see what changed at each step and go back to a working version if a change broke something.

## Why is it important to make small, frequent commits when debugging code?
- Small commits isolate each fix, so if a test breaks I know which change caused it, and the history is easier to read and review.

## What did you learn about using JUnit tests to guide debugging?
- Tests tell you exactly which inputs fail, including boundary cases I might not think to check by hand, and they confirm that a fix works and did not break anything else.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- I filled in my name and repository URL, completed the reflection for all three tasks, and answered the Overall Reflection questions.

## Why is it useful to document your work after completing a programming task?
- Documentation records what was wrong and why the fix works, which helps me and others understand and maintain the code later.