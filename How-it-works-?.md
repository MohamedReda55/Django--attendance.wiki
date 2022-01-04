Welcome to the Django--attendance wiki!


We have used the Django built-in test server as a web server until the project will be 
uploaded to a real server, also we used MySQL server as a database management system 
using python SQL connector library 

When signing with the right credentials the home page contains a start button a QR code is 
generated with a confirmation code, then the professor enters the QR code page through 
the navigation bar in the top so that students can scan it and then it takes them to a submitting 
the page which the student will enter their name and ID and the confirmation code to make 
sure that the student is in the classroom 

As the session is running there is a live table that shows the students name and IDs who 
submitted which can be accessed from the navigation bar, also there is a chart in home 
the page shows how many students attended and the number of absented students 

When the student has submitted, he/she will be directed to a thank you page if he/she tried 
to access the submitting page again he/she will be directed to another page showing that 
they have been sent their submit and to avoid that someone would add another record 

When the professor decided to stop taking attendance by pressing the stop button in the 
home page then a download button will appear which is used to download the data 
collected from the student as a CSV file which the professor can access to see the records 

If the student tries to submit after the professor stops taking the attendance the page won’t 
take their records and redirect them to a page that says that the time is up 

Also, there is a graph page in the navigation bar that shows a line chart that shows how 
many students attended the previous lectures which are recorded in the database 