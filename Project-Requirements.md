## Role
### Stories

### User
1. Recommendations 
2. User Experience
3. User Email Confirmation
4. Uniform Request Form
5. Maintenance Request
6. User Interface
7. Security
8. Android APP
9. User View
10. Build basic APP  
11. Duplicated USER-6  
12. Improve User Perspective

### Administrator
1. Uniform Assignment
2. Admin Email Confirmation
3. Reports
4. Upload Documents
5. Admin CRUD Uniforms
6. User View
7. Maintenance API
8. Uniform access to uniforms
9. Seed database
10. Administrator user CRUD
11. Administrator Request Control
  
### Developer
1. Development stack
2. Admin Maintenance API/User API
3. Accounts
4. Database
5. Research Android Studio
6. Instrument model
7. Test User Interface  
8. Modulearize Routes
9. Routes & Messages
10. Validation
11. Testing  

---------------------------------------------------------------------------------------------------
## ID: USE_1

Category: Functional  
Title: Recommendations   
Priority: S  
Estimate: 4 hrs  
  
Story: As a user, I want to get a recommendation based on my size inputs to simplify assignments.  
  
Acceptance Criterion:  
1. Recommend only available uniforms.  
2. Recommendation is exact or close to size.  
  
## ID: USE_2  

Category: Functional  
Title: User Experience  
Priority: M  
Estimate: 16 hrs  
  
Story: As a user, I want to view, browse, and select band uniforms through both the android application and web application, to make use more convenient.  
  
Acceptance Criterion:  
1. Android app should have the same access as web app.  
2. Display UI for app.  
3. Test application interface.  
  
## ID: USE_3  
  
Category: Functional  
Title: User Email Confirmation  
Priority: S  
Estimate: 4 hrs  
  
Story: As a user I want an email to confirm submission of my sizes to know it was sent.  
  
Acceptance Criterion:  
1. Failure message in application.  
2. Gives a warning if sizes given are extreme.  

## ID:  USE_4  
  
Category: Functional  
Title: Uniform Request Form  
Priority: M  
Estimate: 4 hrs  
  
Story: As a user, I want to submit my sizes in a form accessible from both the web application and the android 
application for my convenience.  
  
Acceptance Criterion:  
1. Should check validity of information.  
2. Confirm form submission via email.  
3. Ensures all necessary information is given.  

## ID: USE_5  
  
Category: Functional  
Title: Maintenance Request  
Priority: C  
Estimate: 4 hrs  
  
Story: As a user, I want to submit maintenance requests in a form accessible from both the web application and the android application for my convenience.  
  
Acceptance Criterion:  
1. Should check validity of information.  
2. Confirm form submission via email.  
3. Ensures all necessary information is given.  

## ID: USE_6  
  
Category: Nonfunctional  
Title: User Interface  
Priority: M  
Estimate: 8 hrs  
  
Story: As a user, I want both the web application and the android application to have intuitive user interfaces for my ease of use.  
  
Acceptance Criterion:  
1. Should render correctly.  
2. Gives failure message if page cannot load.  
  
## ID: USE_7  
  
Category: Nonfunctional  
Title: Security  
Priority: S  
Estimate: 1 hr  
  
Story: As a user, I want the application data to be secure, to keep information private.  
  
Acceptance Criterion:  
1. Administrator login is verified.  
2. Email is verified.  

## ID: USE_8  
  
Category: Nonfunctional  
Title: Android APP  
Priority: M  
Estimate: 16 hrs  
  
Story: As a user, I want to access the application from an android device.  As a user, I want to access web-app through smart phones for convenience.
  
Acceptance Criterion:  
1. Select an app on a phone.  
2. A user logs in to a correct account.  
3. Landing page  
4. Application should access database reliably
5. Failure should give an appropriate message
  
## ID: USE_9  
  
Category: Functional  
Title: User View  
Priority: S  
Estimate: 2 hrs  
  
Story: As a user, I want to login to my landing page on a website so I can access my account.  
  
Acceptance Criterion:   
1. Test user credentials at login  
2. Correctly route user to a landing page  
3. Display landing page  
  
## ID: USE_10  
  
Category: Functional  
Title: Build basic APP  
Priority: S  
Estimate: 8 hrs  
  
Story: As a user, I want to open an APP on my phone so I can access the band uniform application remotely.  
  
Acceptance Criterion:  
1. “Hello World!”  
2. Any additional feature  
  
## ID: USE_11  
  
Duplicated USER-6
  
## ID: USER-12  
  
Category: Functional   
Title: Improve User Perspective  
Priority: Must  
Estimate: 8 hrs  
  
Story: As a user, I want to have a better experience so I want to come back and use the application again.  
  
Acceptance Criterion:  
1. Video background on login page  
2. Content Scrolling on data tables  
3. Unique landing page for user  
4. Style rest of application like login page  
  

-------------------------------------------------------------------------------------------------------------------
## ID: ADMIN_1  
  
Category: Functional  
Title: Uniform Assignment  
Priority: M  
Estimate: 4 hrs  
  
Story: As an administrator, I would like to assign a uniform piece, to do some things and stuff.  
  
Acceptance Criterion:  
1.  Successfully stores pairings of members and uniforms.  
2.  Removes taken uniforms from pool.  
  
## ID: ADMIN_2  
  
Category: Functional  
Title: Admin Email Confirmation  
Priority: M  
Estimate: 4 hrs  
  
Story: As an administrator, I want to send users a confirmation with the uniform identifier assigned, so I can improve efficiency.  
  
Acceptance Criterion:   
1. Send failure message if email is invalid.  
2. Notify database of confirmation.  
3. Report unassigned members.  
  
## ID: ADMIN_3   
  
Category: Functional  
Title: Reports  
Priority: S  
Estimate: 4 hrs  
  
Story: As an administrator, I want to review a report of assignments to audit uniform inventory.  
  
Acceptance Criterion:  
1. Reports should give accurate representation of uniform data.  
2. Failure to access database shows appropriate message.  
  
## ID: ADMIN_4  
  
Category: Functional  
Title: Upload Documents  
Priority: C  
Estimate: 8 hrs  
  
Story: As an administrator, I want to import excel spreadsheets that I already have to save time.  
  
Acceptance Criterion:   
1. Checks format and gives appropriate failure message if improper format is given.  
2. Confirms upload report.  
3. ReadMe with constraints.  
  
## ID: ADMIN_5  
  
Category: Functional  
Title: Admin CRUD Uniforms  
Priority: M  
Estimate: 8 hrs  
  
Story: As an administrator, I want to update, create, add, edit, delete uniforms to make the process more efficient.  
  
Acceptance Criterion:  
1. Make sure uniforms can be added/removed from pool.  
2. Flag for damaged uniform can be set.  
3. Be able to attach notes to uniforms.  
4. Be able to reassign pairings after assignment.  
5. Reset all pairings.  
  
## ID: ADMIN_6  
  
Category: Functional  
Title: User View  
Priority: S  
Estimate: 6 hrs  
  
Story: As an admin, I want to populate the landing page so that users have things to do.  
  
Acceptance Criterion:  
1. Determine layout for user landing page  
2. Load modules into the landing page  
3. Test connections to modules  
  
## ID: ADMIN_7  
  
Category: Functional  
Title: Maintenance API  
Priority: M  
Estimate: 8 hrs  
  
Story: As an admin, I want to CRUD maintenance requests so I can handle inventory better.  
  
Acceptance Criterion:  
1. Create request  
2. View all requests  
3. View single request  
4. Edit requests  
5. Delete requests  
6. Validate received information for create and edit  
  
## ID: ADMIN_8  
  
Category: Functional  
Title: Uniform access to uniforms  
Priority: M  
Estimate: 6 hrs  
  
Story: As an admin, I want to pull uniform pieces from the database so I can perform CRUD actions.  
  
Acceptance Criterion:  
1. Output JSON data as a string, file, hash, etc.  
2. Works with APP and website  
  
## ID: ADMIN_9  
  
Category: Functional  
Title: Seed Database  
Priority: S  
Estimate: 6 hrs  
  
Story: As an admin, I want to prefill the database with a default selection of uniforms.  
  
Acceptance Criterion:  
1. Seed hats  
2. Seed jumpsuits  
3. Seed jackets  
4. Seed initial admin  
5. Seed instruments  
  
## ID: ADMIN_10  
  
Category: Functional  
Title: Administrator user CRUD  
Priority: M  
Estimate: 4 hrs  
  
Story: As an admin, I want to CRUD users so I can control who has access to the application.  
  
Acceptance Criterion:  
1. Access controls on web  
2. Successful CRUD actions  
  
## ID: ADMIN_11  
  
Category: Functional  
Title: Administrator Request Control  
Priority: M  
Estimate: 4 hrs 

Story: As an admin, I want to control what user accounts can user application, so there security of application is increased.  
  
Acceptance Criterion:  
1. User can request account
2. Admin can accept or decline account
3. User notification icon on navigation link
4. Sort non authorized users
5. Add switch for user mode parameter 'active' in passport controller
  
-----------------------------------------------------------------------------------------------------------------------
## ID: DEV_1  
  
Category: Nonfunctional  
Title: Development Stack  
Priority: M  
Estimate: 2 hrs  
  
Story: As a developer, I need a development stack to create the applications. Stack will include of Node.js, PostgreSQL, 
Angular, and Android Studio.  
  
Acceptance Criterion:  
1. Create package.  
2. Configure PostgreSQL  
3. ReadMe for installation.  
  
## ID: DEV_2  
  
Category: Nonfunctional  
Title: Admin Maintenance/User API  
Priority: M  
Estimate: 16 hrs  
  
Story: As a developer, I need a RESTful API between the web application and android application.  
  
Acceptance Criterion:  
1. Validate information sent.  
2. Check and deal with SQL injection.   
3. Failure message for validation.  
4. Confirmation that information was received/updated.  
5. Failure message for failed request/response.  
  
## ID: DEV_3  
  
Category: Nonfunctional  
Title: Accounts  
Priority: M  
Estimate: 4 hrs  
  
Story: As a developer, I need user and admin level accounts to determine level of access.  
  
Acceptance Criterion:  
1. Account should have username/password.  
2. Model for user accounts.  
  
## ID: DEV_4  
  
Category: Nonfunctional  
Title: Database  
Priority: S  
Estimate: 8 hrs  
  
Story: As a developer, I want access to a database of uniforms to manipulate.   
  
Acceptance Criterion:  
1. Table for available uniforms.  
2. Table for member/uniform pairing  
3. Table of band members.  
4. Model for uniforms.  
5. Use prepared statements.  
  
## ID: DEV_5  
  
Category: Nonfunctional  
Title: Research Android Studio  
Priority: M  
Estimate: 8 hrs  
  
Story: As a developer, I want to understand how Android Studio works so I can build an APP.  
  
Acceptance Criterion:  
1. Read  
2. Install  
3. Build  
  
## ID: DEV_6  
  
Category: Nonfunctional  
Title: Instrument Model  
Priority: M  
Estimate: 2 hrs  
  
Story: As a developer, I want a clear description of the instrument model so that we can determine what pieces of the uniform are required for each member.  
  
Acceptance Criterion:  
1. Required uniform for instrument  
2. Input validation  
  
## ID: DEV_7  
  
Category: Functional  
Title: Test User Interface  
Priority: Must  
Estimate: 16 hours  
  
Story: As a developer, I want to test the user interface to ensure a positive experience.  
  
Acceptance Criterion  
1. Test UI with no errors on routes  
  
## ID: DEV_8  
  
Category: Functional  
Title: Modulearize Routes  
Priority: Should  
Estimate: 4 hours  
  
Story: As a developer, I want to modularize the routes to improve efficiency and to handle bad requests.  
  
Acceptance Criterion  
1. Routes act as parameters  
  
## ID: DEV_9  
  
Category: Nonfunctional  
Title: Routes & Messages  
Priority: Should  
Estimate: 4 hours  
  
Story: As a developer, I want to improve the routes and messages to make the application more efficient.  
  
Acceptance Criteria:  
1.  Improve routes  
2.  Retain message delivery  
  
## ID: DEV_10  
  
Category: Functional  
Title: Validation  
Priority: Must  
Estimate: 8 hours  
  
Story: As a developer, I want to validate all user input in order to prevent errors and improve security.  
  
Acceptance Criteria:  
1. Login  
2. Signup  
3. Instruments  
4. Maintenance request  
5. Uniforms  
6. Users  

## ID: DEV_11  
  
Category: Functional  
Title: Testing  
Priority: Must  
Estimate: 16 hrs  
  
Story: As a developer, I want to use Unit testing to ensure that the application works correctly.  
  
Acceptance Criteria:  
1. Login/Signup  
2. CRUD Instruments  
3. CRUD Maintenance Requests  
4. CRUD Uniforms  
5. CRUD Users  
