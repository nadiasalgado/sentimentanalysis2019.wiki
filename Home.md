Welcome to the sentimentanalysis2019 wiki!

The Sentiment Analysis project is designed to retrieve tweets from Twitter, given certain university parameters and perform a sentiment analysis on each tweet. The web-based application will then visually present theses results in a graph to be viewed, assessed and understood. The project specifically caters for marketing needs of organizations (in this case universities) in that, an organization will be able to view and understand data on a specific parameter and further see the sentiment on the parameter. 

Firstly, our software first authorizes to access Twitter's API's in order to gain access to the tweets. This is done by registering a Twitter account as a standard developer account.

Our software utilizes Python 3.0 to retrieve live tweets from Twitter about specific universities by searching for tweets that include the specified keywords. For example: 'Wits protests', 'UP protests', 'UCT protests' or 'Wits Monday', 'UP Monday', 'UCT Monday,' in order to perform a sentiment analysis on the tweets retrieved about that specific parameters, in order to differentiate the percentage of positive vs negative vs neutral tweets about that parameter.

The software also uses Python and its libraries to perform a sentiment analysis on each individual tweet of the parameters in order to get an average sentiment on each parameter. All the results from this analysis (percentages, averages etc.) will then be extracted for the graphing of results.

The results are then graphed and displayed using HTML in order to view it on the web application remotely, for the final user of the web application. With the use of HTML and JHipster, the final web application will display graphs that are interactive in order for better accuracy and more data on a specific tweet parameter to be retrieved. We make use of JHipster as a platform to host the web application.