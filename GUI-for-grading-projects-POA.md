Issue [#208](https://github.com/DavidWhitlock/PortlandStateJava/issues/208) requests a graphical user interface for grading student submissions.  This will improve the speed at which Grader who are not expert at a text edit can grade projects.  This Plan of Attack lays out the workflow and designs some of the implementation of the applications that enable the workflow.

## Student project submissions are assessed using a series of test cases

Each project submission is compiled, packaged, and executed against a series of test cases.  The output of these test cases for the foundation of what the project submission grader application works with.  This output can be described as follows:

```
class ProjectSubmission {
  String projectName;  // Such as "Project2".  This is should match what the Submit program uses
  String studentId;  // Such as "whitlock"
  String mainClassName;  // Such as "edu.pdx.cs410J.whitlock.Student
  DateTime gradingTime;  // When the submission was graded
  double maxScore;
  double score;  // Can't exceed maxScore

  List<TestCaseOutput> testCases;
}

class TestCaseOutput {
  String testCaseName;  // Such as "Compiling" or "Test 1"
  String testCaseDisplayName // Such "Compiling source code" or "Test 1: No arguments"
  String commandLine;  // The command line that was executed
  List<TestCaseFile> filesBeforeTestIsRun;
  String programOutput;
  List<TestCaseFile> filesAfterTestIsRun;
}
```

## Test case output is converted into a format that is compatible with the project grader GUI

## Grader transfers test case output files to his/her local machine

## Grader uses project grader GUI to review and assign grades to projects

### Grader views all project submissions

### Grader views output of a project submission's test case

### Grader records the number of points deducted for a test case

### Grader assigns a total score for the submission

### Scoring information is saved to the submission output file

### Submission files are transferred back to a PSU machine

### Human-readable grade reports are generated from submission output file

### Grade report is emailed to the student who submitted it