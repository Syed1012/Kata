# Refactoring using the Object Calisthenics rules from Jeff Bay
## Introduction
The class `/tennis-kata/src/main/java/com/cgi/tennis/ToBeRefactored.java` contains an implementation of the scoring system for a tennis game. Unfortunately, unlike you, the developer did not focus on code readability, which now needs to be corrected.
## Task
Jeff Bay has considered which criteria are crucial for him to achieve good design and code readability. (`/tennis-kata/DevelopersAnonymous-ObjectCalisthenics.pdf`) The goal of this task is to gradually adapt the implementation of the tennis game so that as many of Jeff's rules as possible are applied.
## Procedure
To protect yourself from breaking the implementation in one step during refactoring, the unit test `/tennis-kata/src/test/java/com/cgi/tennis/TennisTest.java` covers all edge cases of the game and can be considered complete. The unit test searches in the package `com.cgi.tennis` for implementations of the `TennisGame` interface and tests them.
## Evaluation
To ensure the traceability of your steps for evaluation, create as many copies of the tennis game as needed and name them Step1, Step2, etc. Please document about 10 steps. Alternatively, you can use GitHub or similar and regularly push the steps.
Try to implement as many of Jeff's rules as possible to make the code more readable and understandable. If you need additional packages/classes for structuring, you can of course create them. It is important that the tests remain green at every step.
The choice of IDE does not matter.
