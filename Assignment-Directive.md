## The !Assignment Directive

**Syntax**: `!Assignment AssignmentName`

The text string "AssignmentName" may contain spaces and special characters.  It is displayed at the top of an Assignment and is not optional.

## The !Question Directive

**Syntax**: `!Question QuestionName`

**Ending Tag:** `!endQuestion`

The text string "QuestionName" may contain spaces and special characters. It is best to keep it short since it will be displayed on a sidebar of limited width.  It is optional.  If your question page does not have a name then it will be assigned a numerical question number, starting at 1 and incrementing each time a new Question environment is created, even if the other environments have names.

Note for each input in a question, there must be a corresponding `!score`, and `!feedback` directive even if they are blank.

Question environments let you edit the content for an Assignment in a single file.  However, for very long files or files where there will be re-use of content, this is not a good idea.  Instead, it is best to use a Question file and add it via the !addQuestion directive.

## The !qGroup Directive

**Syntax**: `!qGroup QuestionName`

**Ending Tag:** `!endQGroup`

The Question Group directive works exactly like the `!Question` directive except it encloses other `!Question` directives and displays one of them randomly.

## The !addQuestion Directive 

To use this directive, first create a file with the \*.pg file extension, and populate the file as you would a question or question group page in an assignment file.  Inside that file must be a single Question or Question Group environment, to which you add text. Then in your book file use !addQuestion [path to question/questionGroup]. !addQuestion can be used to add questions to an assignment, add questions to a question group, or add a question group to an assignment.

Note the path to the question is automatically set to the `BOOKS` directory; \Klein-Clientside\serverside\klein\static\BOOKS.

For example let's say we have a markdown file called "test", and a folder called "questions" that contain questions 1 to 3 with the names "question1", "question2", "question3". All of this is within the `BOOKS` directory. The file structures can be seen below.
  ```
  >>test.md
  !Assignment AssignmentName 

  !addQuestion questions/question1.pg
  !addQuestion questions/question2.pg
  !addQuestion questions/question3.pg 
  ```

  ```
  >>question1.pg
  !Question QuestionName

    some content

  !endQuestion
  ```

## The !score Directive

**Syntax**: `!score scoreNumber`

The text "scoreNumber" is the value of the corresponding input. It is displayed with the feedBack of that question input. If it is left black the value of the question will be 1.

## The !feedback Directive

**Syntax**: `!feedback`

**Ending Tag:** `!endFeedback`

The text "scoreNumber" is the value of the corresponding input. It is displayed with the feedBack of that question input. If it is left black the value of the question will be 1.