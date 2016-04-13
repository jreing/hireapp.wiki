**HireApp**:

A short demonstration video: http://hireapp-1279.appspot.com/LogInForBarak/index.html

**List of features:**

**Student Side:**
1. Student user login
V 2. Student manual grade sheet input 
3. Student view messages 
4. Student automatic grade sheet input

**Company Side:**
1. Company user login
2. Company Query for Students
3. Company Send message to student

**Code Documentation:**

methods.py - handle building dynamic webpages according to database. 

messages.py- contain the classes MessageSend, MessageHandler, Conversation and Author, which handle the data structure of the messaging system. 

main.py - contains main classes that handle Login, authentication users, Database management and messaging managment. Here are the different classes in main.py:
CompanyHandler - mostly leads to companies query page.
MainHandler - mostly leads to students registration page to the website.
tokenSignIn- authorize user siging in the web, using his token, which was sent by google authentication mechanism.
ResultsPage- mostly leads to companies query results page.

Moreover, in the main.py the app variable connects between webpages and their classes.

**Libraries:**

studentInputPage - contains html, css and javascript files which represent student registration to the website.

studentInputPageAutoComplete - contains html, css and javascript which handle the courses auto-complete process.

companyQueryFormPage , companyQueryResultsPage - contains html, css and javascript files, handle companies queries.

