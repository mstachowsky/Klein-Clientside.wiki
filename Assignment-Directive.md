## The !Assignment Directive

**Syntax**: `!Assignment AssignmentName`

The text string "AssignmentName" may contain spaces and special characters.  It is displayed at the top of an Assignment and is not optional.

## The !Question Directive

**Syntax**: `!Question QuestionName`

**Ending Tag:** `!endQuestion`

The text string "QuestionName" may contain spaces and special characters. It is best to keep it short since it will be displayed on a sidebar of limited width.  It is optional.  If your question page does not have a name then it will be assigned a numerical question number, starting at 1 and incrementing each time a new Question environment is created, even if the other environments have names.

Question environments let you edit the content for an Assignment in a single file.  However, for very long files or files where there will be re-use of content, this is not a good idea.  Instead, it is best to use a Question file and add it via the !addQuestion directive.

## The `!addQuestion` directive 

To use this directive, first create a file with the \*.pg file extension, and populate the file as you would a question page in an assignment file.  Inside that file must be a single Question environment, to which you add text. Then in your book file use !addQuestion [path to question]. 

Note the path to the question is automatically set to the `ASSIGNMENTS` directory; \Klein-Clientside\serverside\klein\static\BOOKS.

For example let's say we have a markdown file called "test", and a folder called "questions" that contain questions 1 to 3 with the names "question1", "question2", "question3". All of this is within the `ASSIGNMENTS` directory. The file structures can be seen below.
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