Welcome to the DigiBP_Ricotta wiki!

<img src="https://res.cloudinary.com/swissmilk/image/fetch/w_1800,c_fill,g_auto,f_auto,q_auto:eco,ar_9:4/https://api.swissmilk.ch/wp-content/uploads/2019/05/schweizer-milch-unsere-milchprodukte-ricotta-sm-ricotta-2560x1280.jpg" alt="Source: www.swissmilk.ch">

<!--width="500" height="350"-->

It is very nice to see you on our wiki-page. We are delighted to present you our case. 
Before you have a look at our case, please get to know us!
* Joel Engel, [joel.engel@students.fhnw.ch](joel.engel@students.fhnw.ch), [j3ngel](https://github.com/j3ngel)
* Jan Lindegger, [jan.lindegger@students.fhnw.ch](jan.lindegger@students.fhnw.ch); [JRL25](https://github.com/JRL25)
* Florian Jutzi, [florian.jutzi@students.fhnw.ch](florian.jutzi@students.fhnw.ch); [flowwerk](https://github.com/flowwerk)

# The Case
The process we are carrying about is within a start-up. [Solutionary GmbH](https://www.solutionary.rocks/) provides consultancy and outsourcing for HR and enterprise vision & mission statements as well as culture and change management topics. 

# Problem
However, it may sounds cool and look fancy but there are some issues with getting in contact with Solutionary at the moment. And that is where our project takes place in. This is where it all starts [Point of Contact for potential customers](https://www.solutionary.rocks/kontakt/). The waiting time for customer is long, as the backoffice employee only works on low pensum. Therefore, the responsible person may get in contact with the customer lately. To focus on work the responsible are not able to check the mailbox enough therefore, they handed the task over to the backoffice.

# As is process
So far an employee (Backoffice) is checking the general mailbox where the email generated from the contact form is transferred to. The employee afterwards checks the content of the request and forwards the mail to the personal mailbox of the responsible person. There are three main categories which imply who is in charge.
* For recruiting and employer branding it is [Romaine](https://www.linkedin.com/in/romaine-petrus-11a842121/). 
* For vision, mission, change & culture it is [Reto](https://www.linkedin.com/in/retoschindler/).
* For strategy & goals it is [Florian](https://www.linkedin.com/in/florian-jutzi-4149b787/).

# Gap analysis/ Improvements
* time to response
* manually forwarding mail
* free-up working time of backoffice employee
* minimize human task
* create automatic distribution of mails to responsible
* include a human fall-back scenario to ensure no dead-ends for customer

# To be process
As seen in the as-is process, the important task of distributing the incoming e-mails to the right expert is done manually. This can lead to possible time lags, mistakes and bottlenecks. The main aim of the to-be process is to optimize and automatize this important dispatching task. The future process at solutionary will be as follows: 

After the customer submitted the contact form, the input is validated and the request analyzed by the backend system. For each submission, an identification of the appropriate categroy is integrated. As this is a typical text classification problem, the identification and classification of the categories is made with the help of IBM Watson/NLP/NLU. With the help of a decision model, the responsible expert is identified automatically. To finalize the to-be process, an e-mail is generated and sent to the expert. The improvised to-be process, the manual task of the backoffice employee could be executed automatically. This enables free-up working time for the backoffice employee, as mentioned above. 

However, a fallback scenario needs to be implemented within the to-be process. If the system can not identify the category of the customer input, a human task is generated and assigned to the backoffice employee. In this scenario, the category needs to be intedified and referred manually.

## Targeted output
With the to-be process implemented there should be an improve in time-to-response, a faster onboarding of the customer and, a better customer experience.

#Contact/ Project Team
Joel Engel, 
