BACKLOG → READY → IN PROGRESS → IN REVIEW → DONE



| Type | Used for | Example |
| -- | -- | -- |
| Epic | Group a large product area | Take a Quiz |
| User Story | Describe value for the user | As a user, I want to start a quiz... |
| Task | Technical work needed to implement the US | Create quiz details page |
| Bug | Fix incorrect behavior | Quiz timer does not reset |

Hierarchy

EPIC → USER STORY → TASKS

- EPIC: Take a Quiz
  - US: Start a Quiz
    - TASK: Create quiz details page
    - TASK: Add start quiz action
    - TASK: Add quiz session state
  - US: Answer Questions
    - TASK: Create question component
    - TASK: Implement answer selection
    - TASK: Persist selected answer
  - US: Track Quiz Progress
    - ...
  - US: Finish a Quiz
    - ...