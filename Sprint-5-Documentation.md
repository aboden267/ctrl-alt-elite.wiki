## Goals / Tasks

| Task | Assigned To | Story Points | Status |
|---|---|---:|---|
| Extract constants from API and Core (api/, apps/core/) | Aden | 3 | Finished |
| Extract constants from Classes and User (apps/classes/, apps/user/) | Yutian | 3 | Finished |
| Extract constants from Event Calendar and Pamphlets (apps/event_calendar/, apps/pamphlet/) | Bill | 3 | Finished |
| Combine constants into shared apps/core/constants.py | Bill | 2 | Finished |
| Add legacy/regression tests and verify functionality | Aden, Yutian, Bill | 3 (1 point per person) | Finished |
| Integrate changes, run full Django tests and Ruff checks | Aden, Yutian, Bill | 2 | Finished |

## Testing / Coverage


### Django

**Coverage Report:**  
The Django automated test suite was run using Coverage.py.

- 213 tests discovered
- 213 tests ran
- 0 failures
- 0 errors
- Overall code coverage: **81%**
- Total statements: 4,894
- Missing statements: 919

**Tests Added:**  
New regression tests were added during Sprint 5.

Aden added tests for:
- Missing or invalid guest API keys
- Missing guest key renewal headers
- Firebase event topic formatting

Additional communication and notification regression tests were added by team members.

**Test Results:**  
The full Django test suite completed successfully with all 213 tests passing and 0 failures or errors.

### Flutter

**Test Results:**  
Bill ran the Flutter tests during Sprint 5 and generated updated coverage data.

**Coverage Report:**  
The Flutter test run generated coverage data for `lib/api`.

- Line coverage: **61.6%**
- Total lines: 292
- Lines hit: 180

<img width="2272" height="868" alt="image" src="https://github.com/user-attachments/assets/1bd3250a-527e-41d3-9f23-cfa4fe404bb9" />


## Work Accomplished

### Bill


**Flutter Testing and Code Review**

- Refined the existing Flutter test suites to improve test coverage.
- Worked on ensuring that the test coverage exceeded the project requirements.
- Reviewed the Arts and Culture Django repository to understand its code structure.

**Final Sprint Planning and Task Distribution**

- Discussed the remaining project requirements with team members.
- Distributed the remaining tasks among team members for the final sprint.
- Reviewed the assigned tasks and began working on their implementation.

**Django Code Refactoring**

- Reviewed the code in the apps/event_calendar/ and apps/pamphlet/ directories.
- Identified hardcoded string literals that should be extracted into constants.
- Created a new constants.py file in the apps/core/ directory.
- Worked on replacing hardcoded string literals with constants to improve code readability and maintainability.

**Final Project Wrap-Up**

- Run all test suites to ensure that the tests pass successfully.
- Make necessary changes to the existing test suites.
- Verify that the application can be built successfully.

### Yutian Luo


**Django Testing and Code Review**

- Reviewed the Django repository during Thanksgiving break to check for issues from the previous sprint.
- Tested the existing features in the event_calendar application to make sure they worked correctly.
- Checked for potential problems before the final project submission.

**Final Sprint Planning and Task Distribution**

- Discussed the remaining tasks with team members.
- Distributed the final sprint tasks among team members.
- Assigned Aden as the team auditor.
- Began working on the remaining assigned tasks.

**Django Code Refactoring**

- Reviewed the code in the apps/classes/ and apps/user/ directories.
- Identified hardcoded values that could be replaced with constants.
- Extracted constants from the Classes and User applications.
- Improved code readability and maintainability by reducing hardcoded values.

**Final Project Wrap-Up**

- Worked with teammates to complete the remaining project tasks.
- Reviewed and finalized the final sprint document.
- Pushed all changes to the project repository.

### Aden


**Constants Refactoring – API**

- Reviewed the api/ directory and identified hardcoded strings and configuration values.
- Refactored api/views.py to use shared constants for guest authentication, Firebase notifications, throttle scopes, and error messages.
- Refactored api/qr_generator.py to use constants for QR code configuration.

**Constants Refactoring – Core**

- Refactored apps/core/models.py to use constants for guest API keys and synchronization settings.
- Updated apps/core/permissions.py, signals.py, and admin.py to use shared constants for Firebase topics, cache keys, and guest key statuses.
- Refactored apps/core/views.py to use constants for permission messages, AJAX requests, notification restrictions, and home page configuration.

**Regression Testing**

- Added three regression tests to api/tests/test_permissions.py covering guest authentication and Firebase event topic formatting.
- Ran focused Django tests after making changes to verify existing functionality.
- Ran the full Django test suite and Ruff linting/formatting checks to confirm the refactoring did not introduce regressions.

**Git Integration and Collaboration**

- Coordinated with Bill to integrate the team's constants into the shared apps/core/constants.py file.
- Used Git stash and rebase to preserve local changes and incorporate teammates' updates.
- Successfully committed and pushed the refactored files to GitHub, then verified the project again after pushing.

**Final Sprint Documentation**

- Updated the Sprint 5 wiki to document task assignments, work accomplished, and individual contributions.
- Documented regression testing results, Django test coverage, and Ruff linting/formatting verification.
- Prepared the final sprint analysis and video walkthrough summarizing the team's refactoring changes and testing process.

## Individual Time Logs

### Aden Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| 11/17 | 1 hr 15 minutes | In-class lecture |  |
| 11/19 | 1 hr 15 minutes | In-class workday |  |
| 11/21 | 1 hr 15 minutes | Spent time filling out the redemption and computing assignment. |  |
| 12/1 | 1 hr 15 minutes | In-class lecture |  |
| 12/3 | 3 hr 30 minutes | In-Class Workday + Individual Workday: Spent the in-class workday determining what needed to be accomplished for our final sprint. Outside of class, I reviewed the project folders to identify which files would need to be modified for the constants refactoring. I also created a new TODO list outlining the necessary steps and divided the work among team members by assigning each person specific folders and files. |  |
| 12/4 | 4 hours | Individual Workday: Worked on refactoring the api/ and apps/core/ folders by moving hardcoded strings and configuration values into apps/core/constants.py. Updated the corresponding files to reference the new constants while preserving existing functionality. Added regression tests and ran the Django test suite and Ruff checks to verify that all changes worked correctly. |  |
| 12/5 | 5 hours | Individual Workday: Pulled the latest changes from GitHub, including Bill's updated constants.py, and integrated them with my refactored files. Ran the Django test suite and Ruff checks to verify everything worked before pushing my changes to GitHub. I also completed the final sprint documentation, created the sprint chart, and recorded the final sprint video explaining our team's changes. | **17 hr 30 min** |

### Yutian Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| Nov 17 | 1 hr 15min | Class lecture |  |
| Nov 21 | 2 hrs | Thanksgiving break: check is there anything wrong from Django repository since last sprint. |  |
| Nov 22 | 3 hrs | Thanksgiving break: Test on the features for event_calendar, and check everything is working correctly |  |
| Dec 1 | 1 hr 15min | Class Lecture |  |
| Dec 3 | 1 hr 15min | Workday: Discussed the distribution of final sprint tasks. Assigned the team auditor (Aden). Began working on the remaining tasks. |  |
| Dec 4 | 3 hr | Individual workday:  Extract constants from Classes and User (apps/classes/, apps/user/) |  |
| Dec 5 | 4 hr | Workday: work with other teammates, final wrap up of our final sprint document. Push all the changes to the repository. | **15 hr 45 min** |

### Bill Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| Nov 17 | 1hr 15min | Class Lecture |  |
| Nov 19 | 2hr 15min | Workday: Worked on refining the Flutter project tests. Make sure the test coverage is greater than expected. Started to work on the arts and culture Django repository. |  |
| Nov 20 | 3hr | Continue yesterday's progress and began to review the code base for the repository. |  |
| Dec 1 | 1hr 15min | Class Lecture |  |
| Dec 3 | 2hr 15min | Workday: Discussed the rest of the final sprint distribution of tasks. Assigned the team auditor (Aden). Worked through the remaining tasks and began working on those tasks. |  |
| Dec 4 | 2hr | Worked on extracting the string literals to constant on the assigned files: apps/event_calendar/ and apps/pamphlet/. Figure out what string literal should be extracted, and created a new file called constants.py in apps/core/. |  |
| Dec 5 | 4hr | Final wrap up for the project. Making sure the tests all pass and app could be build successfully. Making necessary changes to the test suites. | **16 hr** |


## Individual Reflections

### Aden

**Connect**

This sprint connected directly to software engineering principles such as refactoring and regression testing. By moving hardcoded values into a shared constants.py file, we improved code readability and reduced duplication without changing existing functionality. I also applied testing and version control practices from class by running Django tests, using Ruff, and managing changes through Git.

**Inspect**

I believe I contributed effectively by completing my assigned API and Core refactoring tasks, adding regression tests, and helping coordinate the team's work. One thing I learned was how important it is to communicate and coordinate changes when multiple developers are working with the same shared file.

**Adapt**

Although this was our final sprint, I would improve future projects by establishing shared constants and coding standards earlier in development. I would also encourage teammates to communicate changes more frequently to reduce potential Git conflicts and integration problems.

### Yutian

**Connect**

During this sprint, I applied the software testing principles I learned in Software Engineering. I reviewed the Django repository and tested the event calendar features to make sure they worked correctly. I also extracted constants from the Classes and User applications. This helped make the code easier to read and maintain.

**Inspect**

I think I contributed well to the final sprint. I spent time checking the existing features and improving the code. I also worked with my teammates to complete the remaining tasks and finalize the sprint document. However, I could have completed my individual tasks earlier. This sprint helped me understand the importance of testing the code regularly.

**Adapt**

In future projects (Though this is the last project for this semester), I will improve my time management by starting my tasks earlier. I will also test the code more often so that problems can be found early. I want to communicate more with my teammates about my progress. This will help us work together more effectively.

### Bill

**Connect**

During this sprint, I applied software engineering principles such as software testing and code refactoring. I improved Flutter test coverage and applied the DRY principle by extracting hardcoded string literals into constants.

**Inspect**

I contributed through improving the Flutter tests and refactoring the Django code. However, I spent more time than expected understanding the Django repository. I also learned that not every string literal needs to be extracted into a constant, since unnecessary constants can increase code complexity.

**Adapt**

Since this is our final sprint, I can improve my effectiveness by better communication with teammates. I can help my teammates by communicating my progress and assisting with code reviews and testing. In future projects, I will spend more time becoming familiar with the codebase earlier.

## Sprint Analysis

**Throughput:** Completed all 16 story points planned for Sprint 5.

**Stability:** 0 known bugs introduced after integration, based on the team’s reported results. The full Django suite and Ruff checks passed.

**Velocity Projection:** This was the final sprint, so no next sprint is scheduled. A hypothetical future sprint would be projected at approximately 16 points.

**Corrections:** Continued applying the professor’s feedback by adding regression tests, verifying functionality before and after refactoring, and improving coordination during integration.

## Sprint Velocity Chart

| Sprint | Completed Story Points |
|---|---:|
| Sprint 1 | Not recorded |
| Sprint 2 | 2 |
| Sprint 3 | 2 |
| Sprint 4 | 9 |
| Sprint 5 | 16 |

```mermaid
xychart-beta
    title "Sprint Velocity"
    x-axis ["Sprint 2", "Sprint 3", "Sprint 4", "Sprint 5"]
    y-axis "Story Points Completed" 0 --> 16
    bar [2, 2, 9, 16]
```

Sprint 1 consisted of a security review, and no completed story-point total was recorded. It is excluded from the chart rather than being represented as zero.

## Project Improvements

- Added public and private event visibility, including calendar defaults and administrator overrides.
- Restricted guest API access to public events while maintaining authenticated-user access to private events.
- Updated Google Calendar synchronization to preserve manually changed event visibility.
- Expanded Django regression testing for guest permissions, event visibility, calendar caching, and Firebase event topics, and improved Flutter event-loading tests.
- Refactored hardcoded values across the Django applications into a shared `apps/core/constants.py` file for easier maintenance.
- Improved development environments, Git integration, task coordination, and project documentation.

## Total Time Spent for All Sprints

| Sprint | Aden | Yutian | Bill | Team Total |
|---|---:|---:|---:|---:|
| Sprint 1 | Not recorded | Not recorded | Not recorded | Not recorded |
| Sprint 2 | 17 hr 45 min | 16 hr | 18 hr | 51 hr 45 min |
| Sprint 3 | 15 hr 30 min | 15 hr 45 min | 19 hr 30 min | 50 hr 45 min |
| Sprint 4 | 15 hr 25 min | 15 hr | 15 hr 30 min | 45 hr 55 min |
| Sprint 5 | 17 hr 30 min | 15 hr 45 min | 16 hr | 49 hr 15 min |
| **Total (Sprints 2–5)** | **66 hr 10 min** | **62 hr 30 min** | **69 hr** | **197 hr 40 min** |

Sprint 1 was submitted as an individual code review, and no time logs were provided for that sprint. The totals above include all documented hours from Sprints 2–5.

## Additional Documentation

See [[Additional Documentation]] for detailed planning notes, feature scope, files involved, and the full TODO.