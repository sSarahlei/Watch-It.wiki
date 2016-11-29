
**Introduction Document Goals**

According to the use cases and the user stories we described on the SRS page before, we'll build a guideline scheme for our project.  

This Document will describe the system architecture.
***

**The goal of this design page are:**

1.Preparation for the realization of our software.    
2.Help us to split the tasks of the implementation between team members.  
3. Checking correctness of software design.  
4. Save coding cumbersome  
5. Realizing preparation clearly code  
6. Focus on the developments we should think about in advance, before we start coding.  
7.In this document you will find several diagrams: Deployment diagram, CRC Cards& Class diagram and sequence diagrams.   

***


**Capabilities:**
  
* **Database management for watches in the context of: Search for a watch, order a watch**    
Significant risk: Most of the team has yet to experience Managing DB and we must ensure that the data will be updated, in   order to avoid errors when ordering.To avoid that we will maintain and update the database frequently.  
* **Speed and Performance**  
Significant risk: If the system does not respond quickly and pages upload slowly athe user's experience (UX) can be hurt   and fewer people will want to use the app,which could bring to the collapse of the business.    
We will write a strong and efficient code to avoid this problem.  

* **Web access based on  PaaS provider, for example, Microsoft Azure.**  
Significant risk:  We have not yet had experience writing web-based full stack. Through the prototype we build and the   services provided by the supplier (eg data storage) we'll be able to provide major functionality soon.   
      
* **Authorizations Management**  
Significant Risk: Permissions will not be defined and managed properly.Which will allow buyer/manager access un- permitted areas which can cause great damage.  
To avoid this problem we'll create separate login's for manager and buyers.  

  
* **Registration- log-in**  

The Web app lets user and administrator login.  
The main risk: handing  sensitive information oto people who do not need to have access to it.to solve this we will create   a sign-up as another layer of protection.  


* **Payment via Credit Card**    
  Significant Risk: Security problem. Exposing sensitive data of credit card details. 
To avoid that risk we will use PayPal- a system that support online money transfer in an easy,quick and safe way  

* **Creating Catalog**        
signifacant risk: the details can get messed up, like- the watches price, while its wanted to be without the price when giving it as a gift. to solve this, we will write  a strong functionality that will avoid this problem.   

* **Contacting via email**   
 Significant  risk: because in purchasing a watch sensitive information may leak. the solution to this risk is to use     encryption software (freeware) designed PGP to encrypt content.    
 **Note:** This is a low priority risk we will take care of it only if we have time.    
 


  
***  
**Persistence:**  
  
We will use two forms of data storage:  
MONGO:
We will create a model for the following objects:  
watch-ID,firm,price,updateDate,Details    
message-ID,header,content,sender  
order-ID,date,watch,name,numCard,datecard,sum  
firma-ID,name,percents  
user-ID,name,password  
WEB STORAGE:  
ניצור מודל עבור האובייקטים הבאים:  
shoppping cart-items[]  
Item-IDWatch  


***  





**Non-functional requirments**

* **Accessibility:** Easy and simple to use design for a better user experience.
* **Backup:** Ensure our database safety in case of a data loss event.
* **Compatibility:** Supporting as many browsers from different platforms.
* **Price:** Free of charge, anyone can use it.


***

**System Primary Documentation:**    
**Note**: premissions- 1-Manager ,2-costumer  
      
[Documentation](https://github.com/sSarahlei/Watch-It/blob/master/Documentation.pdf)


***


**UML diagrams:**  

Deployment Diagram: Description of visualize the topology of the hardware and devices of system where the software components are deployed.        
[Deployment Diagram](https://github.com/sSarahlei/Watch-It/blob/master/deployment%20diagram.png)    
    
[Sequence Diagram](https://github.com/sSarahlei/Watch-It/blob/master/statechart.png)    

CRC Cards: show the class responsibilities and other classs connection.    
     
[CRC Cards & Class](https://github.com/sSarahlei/Watch-It/blob/master/UML.pdf)    

**Risk management**  
[Risk managment](https://github.com/sSarahlei/Watch-It/blob/master/RiskManagment.docx) 

 
* [user manual](cc)    


* [survey results](cc)


