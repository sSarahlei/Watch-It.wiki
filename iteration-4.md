**Iteration Goals**

* completing login  
* uploading images to server.  
* finshing touches and validations in admin side  
* ordering a Watch in costumer side .
* Safe payment- connecting pay-pal  for last  iteration code to the right place.    
* Finshing touches on css etc.  
* creating a filter for watches (sort by category).  

**Iteration Roals**

**chedva** -Ordering a watch on consumer side, finishing update function, iterating between watches.     
**zehava,adina**-Finish login,and create a Filter for watches(by category,by price etc.)      
**tzofia**-  completing the admin side,uploading images to server,dealing with dispalying watch information.
**racheli**-connecting to mlab and inserting real data into the database. (Creating a catalog.)   
**sara**-add to cart,view cart and Payment through pay-pal. Styling the website.       



**Current Tasks**

[Open Issues](https://github.com/sSarahlei/Watch-It/milestone/2)

[Main Task Pannel](https://github.com/sSarahlei/Watch-It/projects/2)  

## Screenshot Before Iteration
![before iteration 3](https://github.com/sSarahlei/Watch-It/blob/master/before_it3.PNG)  

## Screenshot after Iteration  
![ after iteration 4]( https://github.com/sSarahlei/Watch-It/blob/master/screen%20(5).jpg)

***


## Testing  

We will test our code using manual testing. Depending on these tests ,we will change and improve the code. Local tests   only.  
Validation to inserted new data:  
the validation was done using Angular form validation,html required,and some manual testing.  

## Accumulated Completion Points:

completing login -15 points  
   
uploading images to server-16 points    
 finshing touches and validations in admin side -3 points  
 
 ordering a Watch in costumer side -7 points  

 Safe payment- connecting pay-pal - 10 point 
    
Finshing touches on css etc- 2 points  

creating a filter for watches (sort by category) -8 points     
 

Total:60 pts.  


## Mid iteration meeting:

conclusions:  
At this point we have completed theses tasks: finishing touches and validations in admin side  ,ordering a Watch in costumer side ,Safe payment- connecting pay-pal  for last  iteration code to the right place.      

The rest of iteration will focus on:    
completing all the other tasks which include: filtering,login,finishing touches on dispaly css etc.
Our goal is that in the end of this iteration we will fulfill our customer's requirments and complete our project.  


***

## User manual
[User Manual](https://github.com/sSarahlei/Watch-It/wiki/User-Manual)

***

  

# Updated product documentation      
## updated scenes:  
administrator web-site:      
* [main menu](https://github.com/sSarahlei/Watch-It/blob/master/main_admin.png)  
* [managing watches ](https://github.com/sSarahlei/Watch-It/blob/master/admin_watches.png)   
  
shaonBacatalog website:      
* [watches display  ](https://github.com/sSarahlei/Watch-It/blob/master/watch_display.png)  
* [single watch information and display  ](https://github.com/sSarahlei/Watch-It/blob/master/single_watch_Display.png)  
*[ view pay-pal cart/add to pay-pal cart](https://github.com/sSarahlei/Watch-It/blob/master/your_shopping_cart.png)    
* [payment through pay-pal ](https://github.com/sSarahlei/Watch-It/blob/master/pay.png)  
* [reciept   ](https://github.com/sSarahlei/Watch-It/blob/master/reciept.png)   

## Product durability and handling various malfunctions:  
In this project there is a user interface where you can access the database and enter data for a new watch, a new company,   etc. We made sure the key fields  will be mandatory so that no partial information will be submitted, in addition we made   sure the data need to be synced data with other information will come from the database, so we will have less to treat inputs wrong. Eg: when inserting a watch one must enter a name for it.For this field we have imported the companies from database and thus spared unnecessary tests.    

## Data Security    
The project consists of two sites that run a parallelway , each one in with  its own rights, when their meeting point is   the database which is shared by both sites.Both sites require a high level of security.    
**Administrator site**:In this site  information for watches managed .The site also provides user interface for managing   data.Of course information should be protected from unauthorized accesses the system, at presenting the information and manipulating it.  
In This site we prevented the possibility of routing different addresses without proper authorization.  

**ShaonBacatalog- watches shopping site :**  
In This site actually the purchase of watches is actually done, when the customer enters his credit information system/pay-pal account details. Also here  information security is required for  payment information. This security is   provided to us by paypal service keeping the costumer's data in a encrypted form.



 

***
## values of the Team: 
We tried to involve all the team members  in the project,and when  each of the team members felt part of the project she   invested accordingly. 

***
## Development process  
The Length of each iteration  was more or less appropriate to  division of work, of course there were rounds busier than others , the last round was very busy and may have had to be extended.  
The method of accumulating points helped us in setting priorities- what task are more important than others.   
   

***
 

## Reflecting on the project and the course:  
**Key lessons:**  
1. Planning early, breaking tasks and setting time slices are the cornerstones of an  efficient development process-
 when the tasks  were planed thoughtfully  and was based on a single task derived from the previous one- performance was also faster   and more efficient.
      
2. Full coordination with the client optimizes the working process-  when we were working closely with our client, Both us and our client- could understand while working  how the service that the site provides work, what are our limitations and how to deal with them. 
   
3. Teamwork and cooperation is key to the success of the project - when each team member felt belonged  and connected to the project she invested a lot of strength into the tasks assigned to her, leading to more efficient code that works better.
   
4.Flexibility - the software project is something that is very flexible, it is difficult to predict  how long a task will take and how long it takes to resolve a bug, so even if despite the early planning and dividing the time between the most specific tasks , there are changes or unexpected things that disrupt the schedule of the project,so we must  show flexibility and make the kind of rethinking and planning suited to the current conditions.  
One of the things that were not so good in this project  is that we planned to much too the future. Explanation: Number of   times we wrote functions before needing them and  implemented them eventually in a way that  didn't suit us, and when we   needed these functions we had to write the code from scratch, which wasted of time and resources.  

5. Working with customer-in this project we worked closely with the customer so the level of coordination expectations was   high ,when while working we set our priorities at the moment, so we got the best results. In addition, many times only during work we better understood what needed to be done according to the will of the client, and because working with him was close We could fulfill his expectations.   

**Risks and Challenges**  

One of the biggest challenges was dealing correctly with the pressure of time, the project was  large and complex and   needed planning time and setting priorities in order to get to the important stuff in the period of time that was given for them.  
Another challenge was learning new tools and new technologies.We have been working with unfamiliar tools and  we have   gained much knowledge in them. What  helped us was the course lectures , exercise classes as well as many sites who   publish articles on these subjects and sites where solutions to problems we encountered during development.  
Another challenge we faced was with  security problems, the project contains a lot of information and data protection that required protection.Cope with this challenge - explained above (at Data security).   

## summary slide 
[Watch-It summary](https://drive.google.com/open?id=0B4k_15Pd490fV2dqVDZxdV94V28)

       
 











.