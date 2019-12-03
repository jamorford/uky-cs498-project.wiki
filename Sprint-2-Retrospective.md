# Retrospective questions
## Connor:
1. The implementation of the Janitor class to sanitize attribute inputs went very well.
2. I didn't necessarily learn anything new but I earned valuable experience with writing test cases for boundary value analysis.
3. My first attempt to commit my 2 tasks could have gone better as I forgot to separate them into two separate commits, and did not review my own code to look for redundancies or any other possible issues.
4. I think I could have been a bit more proactive outside our meetings with the coding aspect of this sprint. Other than that, I can't find any issues.

## Jonathan:
1. **What went well:** More redundant code was combined into the Janitor class, which made implementation easy
2. **What did you learn:** Unit tests don't have to stub every outside component to be effective and can be written in such a way that changing the implementation of the function being tested does not change the unit test outcome, as long as the function takes the same inputs and produces the same outputs.
3. **What could have gone better:** It would have helped to talk more or documented about how previously written snippets were expected to be used. That would have cleared up some issues in code review.
4. **What would you like to change:** Work on making unit tests more modular instead of making lots of copies for readability and usability purposes.

## David:
1. Contrary to the first coding phase, we did better at setting up more meetings and time to code together. We found solutions to problems that came up faster.
2. I learned more about javascript and how to manipulate DOM elements.
3. Even though we did better with scheduling meetings, we could still have met more to resist the temptation to procrastinate.
4. I think we need to schedule more frequent meetings to keep everyone on the same page.

# Topics:
## What went well
1. Modular code with the Janitor class was helpful
    - Made it where you were doing less redundant code
    - Allowed more collaboration using the same class
    - Had to worry about timing as the implementation for the janitor class had to be implemented before more implementation could be made
2. More meetings and time to code together really helped
    - More meetings helped avoid procrastination
    - Collaboration helped with instant feedback on problems
    - Working with others helped with motivation
    - Hard to do outside of group because lack of motivation
## What did you learn
1. Working with JavaScript
    - Experience with new libraries such as Node.js, Express.js
    - Experience with testing libraries such as Mocha.js
2. Unit tests don't have to be implementation-specific
    - Experience with making test cases modular and not reliant on other implementations
    - Freedom to view a function as a black box and test the input and output rather than the implementation details
## What could have gone better
1. Cleaner code commits
    - Emphasis on making small stable commits
    - Figuring out when to do rebase and squashing to be able to have a cleaner commit history
2. Documentation of common classes
    - Should have documentation of very commonly used classes/functions that are going to be used/called multiple times in a project
    - Documentation will allow easier implementation with developers using commonly used classes
    - There were instances that lack of documentation led to a waste of a developer’s time
## What would you like to change
1. Being proactive about scheduling meetings and making progress outside of them
    - Because meetings were so valuable, we need to prioritize meetings going forward
    - A lack of meetings would deteriorate motivation and more issues would come due to a lack of collaboration
2. Modular/less redundant unit tests
    - Our unit tests had lots of duplicate code across the classes
    - To avoid redundancy, we could have used more abstraction to get rid of duplicate code
    - Duplication of unit cases made it easier to make mistakes and harder to understand/read
