## Goals / Tasks

| Task | Assigned To | Story Points | Status |
|---|---|---:|---|
| Add default visibility to each Google Calendar | Yutian | 3 | In Progress |
| Add visibility to each Event | Yutian | 2 | In Progress |
| Allow admins to override event visibility | Bill | 4 | Briefly Looked At |
| Filter private events from guests | Aden | 3 | Not Started |
| Verify Flutter event behavior | Bill | 3 | In Progress |
| Add tests | Aden, Yutian, Bill | 2 | In Progress |
## Testing / Coverage 

### Django

**Coverage Report:**
The existing Django Automated test suite was run using Coverage.py.

- 68 tests discovered
- 68 tests passed
- 0 failures
- Overall code coverage: **61%**
- Total statements: 3,631
- Missing statements: 1,398

<img width="314" height="86" alt="image" src="https://github.com/user-attachments/assets/769219f7-50ae-4322-b9ba-ebe966f8ee89" />
<img width="742" height="65" alt="image" src="https://github.com/user-attachments/assets/0fb5f6f8-7333-44dd-899f-b7c7a015b84b" />

**Tests Added:**
No new automated tests were added by our team during this sprint.

**Test Results:**
All 68 existing Django tests completed successfully in 0.644 seconds. The test run completed with no failures or errors. 
## Work Accomplished

### Bill

1. Set up Flutter Development Environment
   - Installed and configured the Flutter SDK and Visual Studio tools.
   - Installed required C++ development components, including MSVC and CMake.
   - Configured VS Code for Flutter development.

2. Troubleshot Flutter Build Issues
   - Investigated CMake compiler detection errors.
   - Resolved a conflict involving D language tools and MSBuild.
   - Fixed a missing C++ ATL dependency.
   - Researched Firebase-related issues in the Windows development environment.

3. Successfully Launched Flutter Application
   - Built and ran the Arts & Culture application in the Windows environment.
   - Identified runtime issues and verified that some platform-specific implementation was missing.

4. Researched Mobile Testing and Deployment
   - Reviewed the project in preparation for iOS development.
   - Investigated how to test an iOS Flutter application from a Windows environment.
   - Identified the development workflow.

### Yutian

1. Set Up Django Development Environment
   - Set up the Django project in WSL Ubuntu.
   - Installed Python packages and created a virtual environment.
   - Configured VS Code for Django development and connected it to WSL.

2. Fixed Django Development Issues
   - Fixed database connection problems.
   - Set up SQLite and ran database migrations.
   - Fixed missing database tables by creating the cache table.
   - Fixed missing images and CSS by updating the local development settings.

3. Successfully Ran and Tested Django Website
   - Successfully launched the Arts & Culture website.
   - Tested the homepage and calendar.
   - Added test events to the database and confirmed that they appeared on the calendar.

4. Worked on Google Calendar Visibility Settings
   - Added public/private settings to Google Calendars.
   - Added the `default_is_public` field.
   - Added visibility settings to individual events.
   - Added the `is_public` field.
   - Updated Google Calendar import behavior so new events use the source calendar's default visibility.
   - Preserved existing event visibility settings during later updates.

### Aden

1. Planned and Organized Sprint Work
   - Reviewed the Django and Flutter codebases to identify the files involved in the calendar visibility feature.
   - Broke the feature into implementation tasks and assigned responsibilities to team members.
   - Organized the Sprint 2 documentation structure and created the team repository and Wiki.

2. Set Up Local Django Development Environment
   - Installed and configured Python 3.12 and Pipenv.
   - Initialized the infrastructure Git submodule.
   - Created local environment configuration files for development.
   - Configured Django to run locally using the test database environment.
   - Applied database migrations and successfully launched the Django development server.

3. Ran Django Testing and Coverage
   - Ran the existing Django automated test suite.
   - Confirmed that all 68 existing tests passed successfully.
   - Generated a Django code coverage report using Coverage.py.
   - Recorded an overall coverage result of 61%.
   - Generated the HTML coverage report for documentation.

4. Maintained Sprint Documentation
   - Collected progress, time logs, and reflections from team members.
   - Structured the Wiki sections for goals/tasks, testing, work accomplished, time logs, reflections, and sprint analysis.
   - Prepared supporting documentation for the team's feature work and sprint submission.
## Individual Time Logs

## Individual Reflections

## Sprint Analysis

## Additional Documentation
- Detailed TODO
- Problem / Feature Notes
- Files Involved