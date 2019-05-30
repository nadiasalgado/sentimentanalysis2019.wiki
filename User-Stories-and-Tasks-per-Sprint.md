# This page documents the user stories and corresponding tasks per sprint 

## Sprint 1:

1. As a user I would like to view the sentiment analysis results on a web application so that it can be accessed remotely. (22 Points)
* Launch WebApp with JHipster

2. As a user, I would like to have the option of signing up, logging in and viewing a home screen so that I am able to access application. (25 Points)
* Create a sign up screen
* Create a login screen
* Create a home screen

## Sprint 2:

1. As a user I would like a well organized, user-intuitive application so that I am able to navigate through the application. (25 Points)
* Display Username in top right hand side of the profile page
* Include a user menu on the top left hand corner with user functions
* Design the overall background of the profile
* Use visually appealing fonts for text

2. As a user I would like to be able to login into my profile once I have registered so that I may access to the web application. (13 Points)
* Link login page with the database
* Redirect to user profile after login 

3. As a user I would like to receive real time Tweets about a specific topic. I would like this so that I can see what people are saying about a topic in real time. (10 Points)
* Create a Twitter account
* Make a Twitter App
* Connect to the Twitter API

4. As a user I would like to see a working model of my project in the early stages of implementation. I would like to see a graph to give me a promise that my project will work in the future with real values. (5 Points)
* Add dummy values
* Plot graph based on dummy values
* Add headings to the graph
* Make group understandable and neat

5. As a user I would like to know if the code works on hard-coded tweets early in the project. I would like to see this in order to know the actual sentiment does work as a promise for the future of the project. (6 Points)
* Hard code some Tweets
* Research how to do sentiment analysis
* Do sentiment analysis on hard coded Tweets

6. As a user I would like to have my data stored in a database. I want this feature so that I know I have access to the web app. (10 Points)
* Create a database on SQL or within JHipster
* Make username unique
* Encrypt users password

7. As a user when registering, I would like to input my number and email in order to get e-mails/sms about certain events. I would like this so that I am notified upon new news. (25 Points)
* Research JHiptser implementation
* Add a number
* Add an e-mail
* Add a checkbox to receive e-mails

## Sprint 3:

1. As a user I would like to click on a graph and view a specific tweet or tweets. I would like to do this so that I can get an example of a tweets sentiment. (20 Points)
* Add graph interaction to click on graph and see specific Tweet
* Add more cool functionality to the graph 

2. As a user I would like my web app to fetch real tweets to do sentiment analysis on. I would like this in order to get the sentient about a specific topic. (13 Points)
* Create parameters and add a sort via latests option
* Fetch real Tweets
* Do sentiment analysis on real Tweets

3. As a user I would like to access this web app from anywhere. I would like this feature in order to have freedom os web app use. (30 Points)
* Move WebApp to the cloud
* Research other options

4. As a user I would like to filer the Tweets I received, if I had selected multiple topics, and only filter one topic. I would want to do this so that I can putty focus on one topic. (25 Points)
* To do this, graph should have a time axis

5. As a user I would like to sort the Tweets I received from the web app via latest. I want to do this so that I can view the latest Tweets as to what is currently happening in the present. (25 Points)
* Create a sort filter
* Research if you can do this via Twitter API or within code
* Make the output easy to understand

## Sprint 4:

1. As a user I would like to search for my own topics to get sentiment about. I would like to do this to suit my own preferences. (25 Points)
* Add a custom search to parameter
* Perform a search using the Twitter API and code
* Fetch the searched Tweets
* Perform a sentiment analysis on fetched Tweets
* Output the results

2. As a user I would like to select topics from the most popular topics via a drop down list. I would like to do this so I can see the sentiment on some latest topics. (25 Points)
* Add this filter to the parameter list 
* Make it dynamic to get new topics in real time
* Make graph look good
* Add functionality to click graph and Tweet will come up 

3. As a user I would like to compare two topics sentiment side by side. I would like to do this in order analyze two topics sentiment and compare what the similar people are saying about different topics. (8 Points)
* Make a parameter in 'apply changes' to compare two topics
* Let user insert how many topics they want to compare
* On 'apply changes' do comparison 

4. As a user, I would like to see the graphs of the sentiment analysis done on the Tweets obtained from Twitter, about the different Universities in South Africa and possibly different movements. I want to do this so I can have a visual representation of the different feedbacks of each institution. (35 Points)
* Generate graph
* Add sentiment data to graph 

5. As a user I would like to filter the tweets I received above a certain sentiment level. I would want to do this to in order to view specific tweets of a certain sentiment around a specific topic. (25 Points)
* Research how to do this
* Add a parameter to 'apply changes'
* Do filter when user clicks on 'apply changes'
* Add functionality to view Tweets
