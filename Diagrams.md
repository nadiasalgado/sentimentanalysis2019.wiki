# This page describes the architecture of our software


##  Description of high-level sections:

1. Below is a diagram of the high-level description of the event-based architecture of our software. It describes one actor (the user) whom triggers events. 

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/diagrams/Event-Based.png]]


# Description of viewpoints (4+1 Architecture):

### Development View:

1. Below is a diagram showing our software system different components. Our system has 4 different components. This view focuses on the software modules and subsystems. It is modelled with the component diagram as seen below. 

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/diagrams/ComponentDiagram.png]]

### Logical View:

2. This view contains information about the various parts of the system. It is modelled with the sequence diagram as seen below.
#1
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/diagrams/SummaryProcessDiag.png]]
#2

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/diagrams/SystemProcessDiagram.png]]


### Physical View:

3. Below shows the deployment diagram showing all the devices interacting in the software system. 

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Physical View 1.png|alt=Physical View 1]]

### Process View:

4. This view describes the concurrent processes within the system. It is modelled with the activity diagram as seen below.
[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Process 1.png|alt=Process 1]]

5. This activity diagram shows how a user can interact with the system and the corresponding output.

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Process 2.png|alt=Process 2]]



### Scenarios:

6. Below shows an example the user use case diagram showing the features available to the user. This view describes the functionality of the system as perceived by the outside world.

[[https://github.com/nadiasalgado/sentimentanalysis2019/blob/master/Use Case 1.png|alt=Use Case 1]]





## Viewpoints Description 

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



 