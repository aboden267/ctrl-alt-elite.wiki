## Goals / Tasks

| Task | Assigned To | Story Points | Status |
|---|---|---:|---|
| Add default visibility to each Google Calendar | Yutian | B: 3 | In progress |
| Add visibility to each Event | Yutian | B: 2 | In Progress |
| Allow admins to override event visibility | Bill | B: 4 | In progress |
| Filter private events from guests | Aden | B: 3 | Not Started |
| Verify Flutter event behavior | Bill | B: 3 | In progress |
| Add tests | Aden, Yutian, Bill | A:3 (1 point per person) | In progress |

## Testing / Coverage

### Django

**Coverage Report:**  
The Django automated test suite was run using Coverage.py.

- 97 tests discovered
- 97 tests ran
- 9 errors
- Overall code coverage: **67%**
- Total statements: 4,013
- Missing statements: 1,321

<img width="280" height="68" alt="image" src="https://github.com/user-attachments/assets/70b09f65-6978-4735-9580-489668b16684" />
<img width="616" height="31" alt="image" src="https://github.com/user-attachments/assets/8ccb803f-1811-4284-9e78-897a1c2e4817" />

**Tests Added:**  
New legacy/regression tests were added during Sprint 3.

Aden added legacy tests for guest access to the API event list and event detail endpoints.

Yutian added calendar cache tests for:
- `test_cache_table_exists()`
- `test_safe_cache_get()`
- `test_safe_cache_set()`

**Test Results:**  
The focused `ApiPermissionTests` class completed successfully with 13 tests passing and 0 failures.

The full Django test suite ran 97 tests but finished with 9 errors. The errors came from the newly added calendar view tests. These tests had previously been run individually, but after later shared repository changes they now reference cache-related functions or attributes that are not present in `apps.event_calendar.views`.

### Flutter

**Test Results:**

Bill ran the Flutter test suite during Sprint 3.

**Coverage Report:**  
The Flutter test run generated coverage data.

- Line coverage: **11.7%**
- Total lines: 1,953
- Lines hit: 228

<img width="1908" height="472" alt="image" src="https://github.com/user-attachments/assets/b9d44644-01c7-42bf-8808-004bae19989b" />

## Work Accomplished

### Bill

1. Researched IOS Development
   - Researched the requirements for developing and testing Flutter applications on iOS.
   - Discussed iOS development with Dr. Gothard and confirmed that a Mac is required for iOS development and testing.
   - Investigated alternative approaches because a Mac was not available.

2. Set up Android Development Environment
   - Decided to focus on Android development after discussing the limitations of iOS development with Dr. Gothard.
   - Installed and configured Android Studio and the required Android SDKs.
   - Set up an Android emulator to test the Arts & Culture Flutter application without a physical Android device.
   - Connected the Android emulator to the Flutter project.

3. Troubleshoot Flutter Build Issues
   - Investigated Gradle and Android build configuration errors.
   - Researched Firebase configuration issues affecting the Android build.
   - Worked with Nick to troubleshoot errors encountered while launching the application.
   - Configured the Android development environment and resolved the issues preventing the application from launching.

4. Successfully Launched Flutter Application
   - Successfully built and ran the Arts & Culture application on the Android emulator.
   - Verified that the Flutter project could run in the Android development environment.
   - Identified Firebase initialization issues during application testing.

5. Started Writing Application Tests
   - Begin developing tests for the Arts & Culture application.
   - Reviewed the project structure to prepare for further testing and development.t

### Yutian

1. Added Unit Tests for Calendar Cache Functions
   - Reviewed the calendar view functions to understand how the website stores and retrieves calendar data.
   - Added tests for test_cache_table_exists() to check whether the cache table exists, is missing, or encounters a database error.
   - Added tests for test_safe_cache_get() to verify that cached data can be retrieved and database errors are handled correctly.
   - Added tests for test_safe_cache_set() to check whether calendar data is saved correctly and whether the function handles missing tables and database errors.
   - Ran the new tests individually and confirmed they passed.

2. Fixed Testing Environment Issues
   - Used the project's virtual environment to run Django tests.
   - Used TEST_DB=True to run tests with SQLite instead of PostgreSQL.
   - Identified an existing authentication test failure caused by missing Azure AD configuration.

3. Resolved Git Conflicts and Pushed Changes
   - Pulled the latest changes from GitHub.
   - Resolved a merge conflict in test_calendar_view.py.
   - Updated imports to match the new apps.event_calendar project structure.
   - Rebasing the local branch allowed the new tests to be combined with teammates' changes.
   - Committed and pushed the calendar unit tests to GitHub.

### Aden

1. Added and Verified Legacy API Tests
   - Reviewed the existing API tests and current API behavior
   - Added legacy tests for guest access to the event list
   - Ran the ‘ApiPermissionTests’ class and confirmed all 13 tests passed
   - Ran the full Django test suite and confirmed all 86 tests passed with 0 failures
   - Committed and pushed the new legacy tests to the shared repository

2. Identified Shared Migration Issue
   - Attempted to run both the focused API tests and the full Django test suite after the recent shared repository changes
   - Confirmed that neither test run could start because Django failed while creating the test database
   - Investigated the failure and traced it to malformed Django migration model referenced introduced during the recent app-folder refactor
   - Confirmed the failure occurs before any tests execute
   - Reported the issue to the class so the shared migration problem can be addressed

3. Updated Sprint Planning Documentation
   - Updated the TODO to reflect the current Sprint 3 testing-first approach and current project structure
   - Updated the Files Involved section to match the refactored Django file paths
   - Applied the same updates to the team’s shared Sprint document
   - Updated the Additional Documentation section on the Wiki so the official documentation matches the current project structure and plan

4. Created Sprint 3 Documentation Page
   - Created and organized the Sprint 3 Documentation page on the team Wiki.
   - Filled out the Sprint 3 documentation using the information provided by myself and my teammates.

## Individual Time Logs

### Aden Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| 10/12/26 | 2 hr | Individual workday: Studied for test |  |
| 10/13/26 | 1 hr 15 min | In-class lecture / test |  |
| 10/15/26 | 1 hr 15 min | In-class workday: The head of IT presented his proposal for the app we worked on for the Requirements Project. |  |
| 10/22/26 | 1 hr 15 min | In-class workday: Worked with my team to establish the scope of work for Sprint 3, divided the Requirements Project into sections, and began working on our assigned portions. |  |
| 10/23/26 | 45 min | Individual workday: Completed the Fall and Computing discussion by posting my response and replying to another student’s discussion post. |  |
| 10/24/26 | 2 hr | Individual workday: Worked on the Requirements Project by completing the List of Requirements and Security Concerns sections. |  |
| 10/28/26 | 3 hr | Individual workday: Reviewed existing API tests, added legacy guest-access tests, ran focused and full Django test suites successfully, and committed/pushed the new tests |  |
| 10/29/26 | 45 min | Individual workday: Successfully downloaded and configured BlueStacks on my laptop and launched the Android emulator. |  |
| 10/31/26 | 3 hr 15 min | Individual workday: Troubleshot a Django test suite issue, identified invalid migration references from the recent app-folder refactor, and reported the issue to the class. In addition, I created and filled out a new Wiki Page for Sprint 3, filling out all necessary information from teammates and myself. | **15 hr 30 minutes** |

### Yutian Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| 10/15 | 1 hr 15min | In-class workday: The head of IT presented his proposal for the app we worked on for the Requirements Project |  |
| 10/22 | 1 hr 15min | In-class workday: Check what should I do for the third sprint. Review what we have done from the second sprint |  |
| 10/24 | 3 hrs | Individual workday: Reviewed the existing Django calendar view tests and identified additional functions that needed unit testing. |  |
| 10/27 | 2 hrs | Individual workday: Added unit tests for test_cache_table_exists() to check whether the cache table exists, is missing, or raises a database error. Ran the tests and confirmed they passed. |  |
| 10/29 | 1 hr 15min | In-class workday: Added unit tests for test_safe_cache_get() and test_safe_cache_set(), to verify both cases are working correctly |  |
| 10/30 | 3 hrs | Individual workday: Fixed problems with the Django testing setup, including database settings, file paths, and login errors. |  |
| 10/31 | 4 hrs | Individual workday: Saved my new calendar tests to GitHub. Fixed conflicts with teammates' changes and updated the file paths to match the new project structure. Checked why the GitHub tests failed. | **15 Hrs 45 mins** |

### Bill Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| 10/13 | 1hr 15min | Class Lecture |  |
| 10/15 | 1hr 15min | Workday: Start researching the IOS environment. Discussed with Dr. Gothard about the IOS development and knew that we need a mac to do the development work. |  |
| 10/20 | 1hr 15min | Class Lecture |  |
| 10/22 | 2hr 15min | Workday: Instead of working on IOS environment (because we don't have a mac), we started to look at the Android side. Since we don't have Android device, after discussion with Dr. Gothard, we decided to use an Android emulator (specifically Android Studio) to simulate an Android device. |  |
| 10/24 | 3hrs | Working on setting up the Android emulator, downloading all the required SDKs for Android Studio. Connected the device with Flutter project. Attempted to build the project. Encountering some build issues |  |
| 10/27 | 1hr 15min | Class Lecture |  |
| 10/29 | 3hr 15min | Workday: Working with Nick on setting up the Android emulator. Still running into errors when building the flutter project. Potential issues on Firebase.<br><br>In the evening working on configuration and successfully run the app on the emulator |  |
| 10/31 | 6hrs | Start writing tests for the project. | **19.5 hrs** |

## Individual Reflections

### Aden

**Connect**

This sprint connected strongly to Software Engineering principles about testing and regression testing. I added legacy API tests before making changes so I could document the current behavior and have a baseline. I also used debugging skills from other classes when I traced the Django test issue back to broken migration references after the app-folder refactor.

**Inspect**

I believe I contributed effectively by adding tests, running the Django test suite, troubleshooting shared repository issues, and maintaining the sprint documentation. One thing that surprised me is how quickly tests can become outdated when many people are changing code at the same time. It is important that everyone runs tests before pushing changes and fixes any tests their changes break, because otherwise I may end up spending a large amount of time rewriting tests that were previously working.

**Adapt**

Next sprint, I want to continue running focused tests before and after changes and also run the full Django test suite whenever possible. I also think the team needs to be more consistent about maintaining tests when code changes. I can help by communicating when tests break and making sure issues are identified early instead of being left for someone else later.

### Yutian

**Connect**

This sprint reminded me of what I learned in Modern Software Engineering about the importance of testing and fast feedback. Instead of only focusing on writing code, I learned that testing is important to make sure the application works correctly. I wrote unit tests for the calendar cache functions and checked how they handle different situations, such as missing cache tables and database errors.

I also learned that small changes in a project can cause unexpected problems. For example, when my teammates updated the project structure, I needed to change my import paths and resolve Git conflicts before pushing my work.

**Inspect**

I believe I made good progress during this sprint. I successfully added several unit tests for the calendar cache functions and confirmed that they passed. I also learned more about using Git, including how to resolve conflicts and push changes to GitHub.

**Adapt**

In the next sprint, I want to improve my effectiveness by checking my code more carefully before pushing it to GitHub. I should run both unit tests and formatting checks locally to catch problems earlier.

I also want to communicate more with my teammates when making changes, especially when the project structure is updated. Following the principles from Modern Software Engineering, I will continue making and testing small changes, and also fixing problems one at a time. This will help me avoid unnecessary conflicts and improve the quality of my work.

### Bill

**Connect**

This sprint makes me reflect on Computer Security class, where we need to install a virtual machine on our computer. Both experiences taught me that setting up a virtual environment can be challenging and would take a lot of time. Beyond that, a small configuration problem could lead to unsuccessful builds.

From the textbook, I learned that fast feedback is important. Instead of trying to fix all the problems at once, I focused on fix a small error first before walking my way to the next one. Also, I learned that getting the application to run is just the first step; writing tests is more important for continuous development.

**Inspect**

In terms of effectiveness, I believe that I have made a good progress during this sprint. I successfully set up the Android development environment and launched the Arts & Culture application on the emulator. I also spend time troubleshooting Gradle build errors and Firebase configuration problems. Although these tasks took longer than expected, they helped me better understand the project and prepared me for the future development.

What surprised me is that the time I spent to set up the environment. I originally thought that installing Android Studio and Flutter would be enough to run the application, but there were many dependencies and configuration issues to resolve. This experience taught me that software engineering is not just about writing code, but it's also important to understand the tools and environment.

**Adapt**

In the next sprint, I can improve my effectiveness by focusing more on testing the application and identifying bugs instead of spending too much time on development environment issues. Since I have successfully set up the Android emulator, I can now spend more time understanding the application's features and writing tests.

I should also apply the principles from Modern Software Engineering by making small changes, testing them frequently, and getting feedback early. This could help me identify problems sooner and avoid wasting time.

## Sprint Analysis

**Throughput:**\
2 story points were completed during this sprint. Aden and Yutian each completed their portion of the testing task by adding and running new legacy/regression tests. Progress was also made on several other assigned tasks, but those feature tasks were not fully completed by the end of the sprint.

**Stability:**\
At least one shared regression issue was identified during this sprint. After changes to the project structure, the Django test suite began encountering migration and test-related errors that prevented some tests from running successfully. These issues were investigated and reported so they can be corrected before additional feature work continues.

**Velocity Projection:**\
We estimate that we will complete approximately 3 story points during the next sprint. The team now has stronger development environments, additional legacy tests, and a better understanding of the areas each member is responsible for. This should allow more time to be spent completing the actual calendar visibility functionality during the next sprint.

**Corrections:**\
Based on feedback from the professor, we placed a greater emphasis on legacy/regression testing before modifying existing functionality. During this sprint, team members reviewed existing behavior and added tests before continuing feature changes. This gave us a better baseline for identifying regressions and reinforced the importance of running and maintaining tests as the shared codebase changes.

## Additional Documentation

See [[Additional Documentation]] for detailed planning notes, feature scope, files involved, and the full TODO.