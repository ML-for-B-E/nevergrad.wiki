## What is my responsibility as a code reviewer?

- Read all the code in the PR and understand what it does.

- Non-exhaustive things to look for in a PR (**P0** = very important, **P1** = important, **P2** = nice to have):

  - **P0**: Does the code actually answer the goal explained in the description / the associated issue ?

  - **P0**: Does the code has appropriate unit tests? Are edge cases covered in the unit tests ?

  - **P0**: Check that the code isn’t more complex than it needs to be.

  - **P0**:: Are there other parts of the code that should have been changed as well ?

  - **P1**:: If the PR changes how users build, test, interact with, or release code, check to see that it also updates associated documentation, including READMEs.

  - **P1**: Is this code consistent with the rest of the project's code ?

  - **P1**: Was there a better way to achieve the same goal ?

  - **P1**: The developer used clear names for everything.

  - **P1**: The comments are clear and useful, and mostly explain why instead of what.

  - **P1**: The code is well formatted.