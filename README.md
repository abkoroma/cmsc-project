# Lab Reflection: Git Version Control + Debugging (BuggyProgram)

## Student name
Abu Koroma.

## GitHub Repository URL
Paste your GitHub repository URL here.

---https://github.com/abkoroma/cmsc-project.git

# Commit 1: Initial Commit

## What did you include in this commit?
- The unchanged BuggyProgram starter project: BuggyProgram.java, the Task1Test, Task2Test, and Task3Test JUnit classes, and README.md.

## What was the purpose of this commit?
- To save the untouched starting version as a baseline, so every later fix can be compared against it.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- Both tests failed: testGrades and testEdges.

## What was the issue in the code?
- The "Meets" and "Exceeds" labels were swapped, so a score like 95 returned "Meets". The comparisons also used > instead of >=, so a score of exactly 90 or 80 was classified in the wrong category.

## What change did you make to fix it?
- I returned "Exceeds" for scores of 90 or higher and "Meets" for scores of 80 or higher, using >=, and kept "Does Not Meet" for everything else.

## How did the tests help guide your fix?
- testGrades showed that the labels were wrong, and testEdges checked 90, 80, and 79, which showed that the boundary comparisons needed to change as well.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- All 3 tests failed: testSumEvenNumbers, testOddNumbers, and testEmpty.

## What was the issue in the code?
- The sum started at 1 instead of 0, which made every result one too high, and the loop condition i <= values.length went one index past the end of the array and caused an ArrayIndexOutOfBoundsException.

## What change did you make to fix it?
- I initialized sum to 0 and changed the loop condition to i < values.length.

## How did the tests help guide your fix?
- testEmpty failed even with no numbers in the array, which pointed to the loop bound, and testOddNumbers expected 0, which pointed to the starting value of the sum.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- testSumRangeReverseOrder failed. testSumRangeNormalOrder and testSumRangeSingleValue passed.

## What was the issue in the code?
- The method assumed start was always less than or equal to end. When called with sumRange(5, 1), the loop never ran and the method returned 0 instead of the expected 15.

## What change did you make to fix it?
- I added a check at the start of the method that swaps start and end when start is greater than end, so the loop always counts upward.

## How did the tests help guide your fix?
- The method looked correct for normal input, so I might not have noticed the problem on my own. The reverse-order test showed a case I had not considered, and the two passing tests confirmed my fix did not break the normal and single-value cases.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- Task 1, because the failing tests clearly showed that the labels and the boundaries were wrong, and the fix was a small change.

## Which task was the most difficult? Why?
- Task 2, because it had two separate bugs, the starting value of the sum and the loop bound, and both made every test fail. I had to work out that the answers being off by exactly 1 and the exception came from two different causes.

## How did Git help you track your progress through the debugging process?
- Each commit saved one fixed method, so I could see what changed at each step and go back to a working version if a change broke something.

## Why is it important to make small, frequent commits when debugging code?
- Small commits isolate each fix, so if a test breaks I know which change caused it, and the history is easier to read and review.

## What did you learn about using JUnit tests to guide debugging?
- Tests show exactly which inputs fail, including cases like reverse order and boundary scores that I might not check by hand, and they confirm that a fix works without breaking other behavior.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- I filled in my name and repository URL, completed the reflection for all three tasks, and answered the Overall Reflection questions.

## Why is it useful to document your work after completing a programming task?
- Documentation records what was wrong and why each fix works, which helps me and others understand and maintain the code later.