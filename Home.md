Welcome to the cricket-scorer wiki!

This is a local database web server used to note down the runs, balls, wickets and many other statistical information during an ongoing cricket match.

It is very simple to use and all it requires for the user to do is to input some basic information regarding the match venue, date and time, number of overs being played and the toss result. These information are stored in the MySQL server and are used for future searches. Later the user just has to select the batsmen and the bowler and keep updating the runs scored every ball, the strike change of the batsmen, over completion, end of innings, end of match conditions are taken care automatically.

A new user can create his own account and keep track of all the scoring he has done using that account by logging into his account and searching for the required match information in the search box.

XAMPP is the software that is used for this project. To run this application,

1. Install XAMPP server
2. Copy all the .html, .php files and Images folder into C:\xampp\htdocs\scorer
3. In XAMPP control, start Apache web server and MySQL server
4. Open a web browser and type http://localhost:80/scorer in the address bar which should open the home page of the web application.