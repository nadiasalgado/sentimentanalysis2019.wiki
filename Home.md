# Welcome to the sentimentanalysis2019 wiki!

## What is Sentiment Analysis?

Sentiment Analysis is the process of computationally identifying and categorizing a piece of text, especially in order to determine whether the overall sentiment of the text is positive, negative, or neutral. 

## sentimentanalysis2019

Under the name "Dave from IT", SentimentAnalysis2019 is a web-based application designed to perform a sentiment analysis on tweets that contain particular keywords or topics entered by the user, in order to display the general sentiment of that particular topic.

SentimentAnalysis2019 achieves this by retrieving a certain number of tweets containing the topic, performing a sentiment analysis using a lexicon-based approach from Natural Language Processing (NLP) on the tweets retrieved and finally displaying an interactive graph of positively vs negatively vs neutrally opinionated tweets on the topic. SentimentAnalaysis2019 makes use of twitter API's to retrieve real tweets, NLP algorithms in Python and Python libraries to perform the sentiment analysis, HTML for the overall display of the application and results and Jhipster to host the application. 


The SentimentAnalysis2019 application is particularly useful for the marketing and sales departments of institutions as an analysis may be performed on topics, particular to the institutions line of business, in order to view the general consensus of the topic and thus react accordingly.

## Viewpoints

Functional:
Our applications functional elements include the sentiment analysis done on the Tweets fetched from Twitter. We create a Twitter App in order to use Twitters API features. This will allow us to stream real time Tweets from Twitter in order to do the sentiment analysis on using a Python library called TextBlob. Once sentiment analysis is done, we use these results to draw graphs. 

Information:
We store information about users registering and logging in to our application in a database, we also store other information such as the tweets fetched from Twitter in an array. The management of our information within the database is done using JHipster automatically, managing the information in the array is also done dynamically. 

Concurrency:
The elements that work at the same time include: When registering and logging in to your account, usernames, passwords and emails are saved automatically into the database back-end. When the user is moved to the home page, we use routing within JHipster to load the home page and show a graph with the sentiment analysis results. The sentiment analysis runs in the background and outputs three percentages which get sent to the graph. The graph ca be interacted with in many ways to provide some functionality. 

Development:
We use JHipster to host our application, this file is very large and contains everything we need in terms of hosting our project online. It included the database configurations as well as the basic login page to a whole lot more features. We also code in python to do the sentiment analysis on the streamed Tweets. We also have included our deployment and component diagrams in our documentation to show our progress in that aspect. 

Operational:
Our system will be operated by the use of the system admins, we will control how the system is run and managed upon runtime and standby. 

## 4+1 Architecture

**Logical View:**
This view contains information about the various parts of the system. It is modelled with the sequence diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/SequenceDiagram.jpg|alt=SequenceDiagram]]

**Process View:**
This view describes the concurrent processes within the system. It is modelled with the activity diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/ActivityDiagram.jpg|alt=ActivityDiagram]]

**Development View:**
This view focuses on the software modules and subsystems. It is modelled with the component diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Component%20Diagram%201.jpg|alt=Component%20Diagram%201]]

**Physical View:**
This view describes the physical deployment of the system. It is modelled with the deployment diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Physical%20View.png|alt=Physical%20View]]

**Use case View:**
This view describes the functionality of the system as perceived by the outside world. It is modelled with the use case diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/UCD%20-%20Sprint%203.jpg|alt=UCD%20-%20Sprint%203]]
 

