## EXAM COMPLETION PROCEDURES

Repeat the following steps for each of the exercises in this exam.

1. **Follow the instructions to complete the exercise**

    - Click on the exercise folder using the explorer view on the left.
    - Open the exercise-specific README to access the instructions and start
      working on the exercise.
    - Write your code in the supplied Python script file.

2. **Run the script to test it yourself**

    First run the script yourself to debug behavior, then run the automated
    tests before submitting. The automated tests may provide limited feedback,
    so you should not rely on automated tests alone while debugging.

    **Option 1**

    From the _terminal_, navigate to the appropriate exam part subfolder
    using the `cd` command. For example:
    ```bash
    cd 01-filter/
    ```

    Then execute the script directly. For example:
    ```bash
    python filter.py
    ```

    **Option 2**

    Alternatively you can simply execute your scripts using full relative paths.
    For example, from the repository root:
    ```bash
    python 01-filter/filter.py
    python 02-pathways/pathways.py
    ```

3. **Test the script**

    To check your work, run the local tests before you submit your code. Passing
    the visible tests is a strong check, but your final grade may also depend on
    hidden tests, rubric criteria, and following the instructions. If a test
    fails, check the failed test and revise your code.

    Follow these steps to test your code:

    - Click on the beaker icon on the left tab.
    - Locate the test you want to run.
    - Click on the play arrow to run the test.
    - If it is green, the visible local test passed.
    - If it is red, you possibly made a mistake. Check the error in the test "Test
      Results" tab on the view at the bottom of the screen (same location as the
      Terminal view)
    - Repeat the above for each exercise in this exam.

## General Tips

- Make sure to frequently save and push your changes to your GitHub repository.
- Run your code after each significant modification.
  + Also run the automated test for each exercise in this exam after each
    change when you are "done" but still tweaking.
- Commit and sync your code before you finish or take a break to ensure that
  your repository and Codespace stay in sync and you don't risk losing your work.

## How to Submit

Your exam is submitted through your GitHub repository. Your submission is
complete only when your final commit appears on GitHub before the exam deadline.
You can submit with the VS Code Source Control extension or with the terminal.

- Use the VS Code Source Control tab to submit your exam:
    - Click the `+` next to the list of "Changes" to stage all changes that you
      have made.
    - Write a commit message, e.g., "Finished with part 1" or "Finished with
      final exam"
      > _**YOU MUST SUPPLY A COMMIT MESSAGE OR YOU WILL GET ERRORS THAT YOU MAY
      > OR MAY NOT EVEN NOTICE**_
    - Click "Commit"
    - Click "Sync"
      > _**If "Sync" is unavailable, use "Push" or "Commit & Push" instead.**_

- Alternatively, you can use git to add, commit, and push your changes. Make
  sure you are in your final exam repository folder. `cd` your way there if not.
  Then type:
  
  ```bash
  git add .
  git commit -m "YOUR MEANINGFUL MESSAGE"
  git push
  ```
