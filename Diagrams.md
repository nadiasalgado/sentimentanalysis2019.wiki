# This page describes the architecture of our software


##  Description of high-level sections:

1. Below is a diagram of the high-level description of the event-based architecture of our software. It describes one actor (the user) whom triggers events. 

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Event-Based.png|alt=Event-Based]]

# Description of viewpoints:

### Development View:

1. Below is a diagram showing our software system different components. Our system has 4 different components. This view focuses on the software modules and subsystems. It is modelled with the component diagram as seen below. 

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/DevelopmentDiagram.png|alt=DevelopmentDiagram]]

### Logical View:

2. 

3.


### Physical View:

4. Below shows the deployment diagram showing all the devices interacting in the software system. 

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Physical View 1.png|alt=Physical View 1]]


### Scenarios:

10. Below shows an example the user use case showing the features available to the user.

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Physical View 1.png|alt=Physical View 1]]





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



**Use case View:**
This view describes the functionality of the system as perceived by the outside world. It is modelled with the use case diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/UCD%20-%20Sprint%203.jpg|alt=UCD%20-%20Sprint%203]]
 