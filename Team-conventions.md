## What is my responsibility as a code reviewer?

- Read all the code in the PR and understand what it does.

- Let 

- Non-exhaustive things to look for in a PR (**P0** = very important, **P1** = important, **P2** = nice to have):

  - **P0**:
    - Does the code actually answer the goal explained in the description / the associated issue ?
    - Does the code has appropriate unit tests? Are edge cases covered in the unit tests ?
    - Check that the code isn’t more complex than it needs to be.
    - Are there other parts of the code that should have been changed as well ?

  - **P1**: 
    - If the PR changes how users build, test, interact with, or release code, check to see that it also updates associated documentation, including READMEs.
    - Is this code consistent with the rest of the project's code ?
    - Was there a better way to achieve the same goal ?
    - The developer used clear names for everything.
    - The comments are clear and useful, and mostly explain why instead of what.
    - The code is well formatted.