# Technologies Used
The technologies used for this app were MongoDB, Express, React, and Node. 

# Technical Challenges
One of the biggest challenges we faced was the parsing of data from the backend to the frontend, and vice versa. When we decided to send data from the backend up to the front, we sent a payload back that was manipulated in a way where our frontend could key into the respective pieces of data easier. However, we found that when it came to sending data back to the backend, there were complications as our backend required data to be parsed as ObjectID's, rather than just strings and integers. Therefore, our frontend required many loops in order to find the appropriate ID's to send back to the backend.