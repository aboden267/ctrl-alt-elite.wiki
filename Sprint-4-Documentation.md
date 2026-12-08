## Goals / Tasks

| Task | Assigned To | Story Points | Status |
|---|---|---:|---|
| Add default visibility to each Google Calendar | Yutian, Aden | B: 3 | Finished |
| Add visibility to each Event | Yutian | B: 2 | Finished |
| Allow admins to override event visibility | Aden | B: 4 | Finished |
| Filter private events from guests | Aden | B: 3 | Finished |
| Verify Flutter event behavior | Bill | B: 3 | In progress |
| Add tests | Aden, Yutian, Bill | A:3 (1 point per person) | In progress |

## Testing / Coverage

### Django

**Coverage Report:**  
The Django automated test suite was run using Coverage.py.

- 180 tests discovered
- 180 tests ran
- 0 failures
- 0 errors
- Overall code coverage: **79%**
- Total statements: 4,570
- Missing statements: 941
<img width="160" height="55" alt="image" src="https://github.com/user-attachments/assets/5a84effc-4749-448b-9508-b8de127c105c" />
<img width="664" height="33" alt="image" src="https://github.com/user-attachments/assets/059b0634-973b-4405-b8b8-65082c5b94b8" />

**Tests Added:**  
New regression and feature tests were added during Sprint 4.

Aden added tests for:
- Django Admin event visibility controls
- Guest event list filtering
- Guest access to private event detail endpoints
- Authenticated access to private events

Yutian added tests for:
- Public calendar events defaulting to public
- Private calendar events defaulting to private
- Manual visibility changes persisting after later synchronization

**Test Results:**  
The full Django test suite completed successfully with all 180 tests passing and 0 failures or errors.                                                                               

### Flutter

**Test Results:**  
Bill ran the Flutter tests during Sprint 4 and generated updated coverage data.

**Coverage Report:**  
The Flutter test run generated coverage data.

- Line coverage: **38.5%**
- Total lines: 410
- Lines hit: 158
<img width="1908" height="442" alt="image" src="https://github.com/user-attachments/assets/c73e14ae-080d-4903-9512-882d152f4075" />

## Work Accomplished

### Bill

1. Flutter Code Review and Android Testing
   - Reviewed the existing Flutter code to better understand the application's structure and functionality.
   - Went over the Flutter build code with Nick and discussed how the front end should behave.
   - Ran the application on the Android emulator to check its functionality.
   - Reviewed the existing Flutter tests and explored how the application handles event data.

2. Flutter Unit Testing and Debugging
   - Modified test/widget_test.dart to add tests for the event-loading functionality.
   - Updated lib/api/get_events.dart to support mock API services during testing.
   - Added test cases for successful event retrieval, empty event lists, and API failures.
   - Ran Flutter tests and investigated errors related to the missing firebase_options.dart file.
   - Installed FlutterFire CLI and worked on resolving Firebase configuration issues.

3. Sprint Planning and Team Coordination
   - Participated in class lectures and work sessions to review project progress.
   - Discussed the team's progress and current challenges with the instructor.
   - Asked questions about beginning development and testing on the iOS side of the Flutter application.

### Yutian Luo

1. Added Public and Private Event Visibility
   - Reviewed the Event and GoogleCalendar models to understand how events are added and updated.
   - Added an is_public field to the Event model to mark events as public or private.
   - Added a default_is_public field to the GoogleCalendar model to set the default visibility for new events.
   - Set the Main Arts Calendar to public by default and Additional Events to private by default.
   - Updated Django Admin so administrators can change calendar visibility settings.

2. Updated Google Calendar Synchronization
   - Updated the load_event() function so new events get their visibility settings from their Google Calendar.
   - Made sure that changes made by administrators are not overwritten when events are updated.
   - Updated the calendar view to show only public events.

3. Added Unit Tests for Event Visibility
   - Created test_event_visibility.py to test the new feature.
   - Added a test to check that events from public calendars are marked as public.
   - Added a test to check that events from private calendars are marked as private.
   - Added a test to make sure manual visibility changes are kept after synchronization.
   - Ran all three new tests and confirmed they passed.
   - Ran the existing calendar tests and confirmed they all passed.

### Aden

1. Restored and Verified Django Test Environment
   - Installed the native WeasyPrint dependencies required for local testing on Windows.
   - Updated the local PATH so Django could load the required GObject library.
   - Ran the full Django test suite and confirmed all 173 tests passed with 0 failures and 0 errors.

2. Sprint Planning and Coordination
   - Reviewed the Sprint 4 visibility requirements and coordinated task ownership between team members.
   - Updated the TODO section to reflect the current file locations after the project refactor.
   - Created and maintained the Sprint 4 wiki page and documentation.

3. Event Visibility Implementation
   - Reviewed Yutian’s Google Calendar and Event visibility changes and verified the new behavior with the Django test suite.
   - Added the remaining calendar-default configuration so the Main Arts Calendar defaults to public and Additional Events defaults to private.
   - Added administrator controls for changing individual event visibility through Django Admin.

4. Guest Access Filtering
   - Updated the Django API so guest users only receive public events in the event list.
   - Prevented guests from directly accessing private event detail endpoints.
   - Preserved authenticated-user access to private events.

5. Testing and Regression Verification
   - Added tests for Django Admin visibility controls and guest/private event API behavior.
   - Verified tests for public/private calendar defaults, guest filtering, authenticated access, and visibility persistence after later calendar syncs.
   - Ran the full Django regression suite and confirmed all 180 tests passed with no failures or errors.

## Individual Time Logs

### Aden Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| 11/02/26 | 1hr 15min | Class lecture |  |
| 11/05/26 | 1hr 15min | In-class workday: spent the time pulling changes and viewing changes that had occurred since I last pulled. There has been a lot of refactoring recently, so I wanted to understand where everything stood. |  |
| 11/07/2026 | 40 min | Went over the textbook chapter for Quiz 6 |  |
| 11/12/2026 | 1hr 15 min | In-class workday: had a guest lecture and met with the professor. |  |
| 11/13/2026 | 4 hr | Individual workday: restored and verified the Django test environment, updated the TODO section, reviewed Sprint 4 requirements, and coordinated task ownership between team members. |  |
| 11/14/2026 | 7 hr | Individual workday: completed the spiritual reflections assignment and completed steps 3, 4, and 5 of my Work Accomplished section above, in addition to creating the Sprint 4 wiki page. | 15 hours 25 min |

### Yutian Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| Nov 3 | 1 hr 15min | Class lecture. |  |
| Nov 5 | 1 hr 15min | Workday. Start planning what I should do for this sprint. Check what is inside the event model. |  |
| Nov 7 | 3 hr | Individual workday: Reviewed the Django Event model and studied how Google Calendar synchronization, event updates, and event visibility work. |  |
| Nov 10 | 1 hr 15min | Class lecture |  |
| Nov 12 | 1 hr 15min | Added default_is_public to the GoogleCalendar model and updated Django Admin to allow administrators to configure calendar visibility. |  |
| Nov 14 | 7 hr | Individual workday: In the morning, I updated the Event model and load_event() function so newly imported events inherit their source calendar's default visibility. Ensured manual visibility changes are preserved during synchronization. |  |
|  |  | In the afternoon, I used shell to test the new features, such as testing the default_is_public for new implemented events. Then, I created automated tests for public/private event imports and manual visibility changes. Also fixed errors in the model and verified that all tests passed. | 15 hr |

### Bill Time Log

| Date | Time | Activity / Task | Total Time Spent |
|---|---:|---|---:|
| Nov 3 | 1hr 15min | Class lecture |  |
| Nov 5 | 1hr 15min | Work Day: Went over the Flutter build code with Nick and discussed how the front end should behave. |  |
| Nov 6 | 2hr 30min | Spend some time reviewing the Flutter code and tests. Run the Android emulator to see the Application still works well. |  |
| Nov 10 | 1hr 15min | Class lecture |  |
| Nov 12 | 1hr 15min | Work Day: Discussed our progress on this project with the instructor. Asked a couple questions about whether we should start looking at the IOS side of the Flutter code. |  |
| Nov 13 | 3hr | Again reviewed the code for Flutter on Android side. |  |
| Nov 14 | 5hr | Write tests for the Flutter code. Modified widget_test.dart. Make changes to lib/api/get_events.dart | 15.5 hrs |

## Individual Reflections

### Aden

**Connect**

This sprint connected closely to Software Engineering principles involving regression testing and working safely in a shared codebase. Before making changes, I ran the existing Django test suite to establish a clean baseline, then added focused tests before implementing new behavior.

**Inspect**

I think I contributed effectively this sprint by helping coordinate the work, reviewing changes from other team members, updating the sprint documentation, and completing several backend tasks. I also added tests and verified that the full Django test suite still passed after the changes. One thing that stood out to me again was how much time can be lost waiting on shared changes or trying to understand code after a large refactor.

**Adapt**

Next sprint, I want to communicate sooner and start my work earlier instead of waiting until later in the sprint. I also want to check in with teammates earlier when our tasks depend on each other so I know what is finished and what I can take over if necessary.

### Yutian

**Connect**

During this sprint, I worked on adding public and private event visibility to the Arts & Culture application. This feature helps the team better manage which events should be visible to users. I also learned more about how the Django models and admin interface work together.

**Inspect**

I successfully added visibility fields to the Event and GoogleCalendar models. I also created automated tests to make sure new events receive the correct visibility and manual changes are preserved. During development, I encountered issues with database migrations and GitHub push problems (which I often encountered with this issue). I was able to resolve these problems, and all tests passed.

**Adapt**

This sprint taught me the importance of understanding the existing code before making changes. I had to adjust my original approach so event visibility would depend on the source calendar rather than individual Google Calendar settings. In future sprints, I plan to write tests earlier and to check the project configuration before running commands, also try to avoid conflict with others.

### Bill

**Connect**

During this sprint, I applied several software engineering principles we learned in class, especially testing and debugging. I spent time reviewing the Flutter code and writing unit tests to make sure the application works correctly. This connected to what we learned about software testing and the importance of finding problems early. I also worked with Nick to discuss how the front end should behave, which helped us better understand the project requirements.

**Inspect**

I think I contributed to the project by reviewing the Flutter code, testing the application on the Android emulator, and writing new tests. I modified widget_test.dart and lib/api/get_events.dart to test the event-loading functionality. However, I encountered some problems with the Firebase configuration while running the tests. One thing that surprised me was how much time it could take to set up the testing environment before actually running the tests. I realized that I still need to improve my understanding of the project's structure.

**Adapt**

For the next sprint, I want to become more familiar with Flutter testing and fix the issues I encountered during this sprint. I also plan to continue writing tests to improve the reliability of our application. Since our team has discussed working on the iOS version, I want to start researching how to test Flutter applications on iOS. I can also help my teammates by sharing what I learned about Flutter testing and debugging so that we can avoid similar problems and work more efficiently.

## Sprint Analysis

**Throughput:**\
The team completed 9 points this sprint.

**Stability:**\
No known bugs were introduced by our completed changes this sprint. The final Django regression suite passed all 180 tests.

**Velocity Projection:**\
Based on this sprint, we estimate completing around 9 points again next sprint.

**Corrections:**\
Based on Professor’s previous feedback, we focused more heavily on legacy and regression testing before modifying existing functionality. We established a clean test baseline, added focused tests before making changes, and reran the full Django suite afterward.

## Additional Documentation

See [[Additional Documentation]] for detailed planning notes, feature scope, files involved, and the full TODO.