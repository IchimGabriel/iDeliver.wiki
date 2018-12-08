A group of companies with large number of drivers are trying to create a system, that will let them efficiently use their delivery personal. The application will give the opportunities to Drivers/ Bikers to choose a delivery from point A to point B, working part-time or full-time with flexible hours. The line of business has grown, leading to an increase in demand, which require additional staff. They now wish to move their data (currently held on spreadsheets on the premise laptop, in each shop) to a shared location on the web.   
As a proof of concept (PoC), we have been asked to create a web application (MVC with Restful API) and a Console application to demonstrate how the data will be served and consumed. 
  
The service needs to maintain the following data for a client:
  
 ### Driver / Shop 
1. Unique identification for Drivers and Shops 
2. Name 
3. Address 
4. Phone Number  
5. Email address  
6. Online / Open 
7. On Delivery 

 ### Order 
1. Time Stamp 
2. Address  
3. Total 
4. Commission 
5. Is Delivered 
  
The application should provide the following operations on request:
  
1. Add a client – Shop / Driver 
2. Choose application user status Online / Offline / Open 
3. Add Orders – Shops only 
4. Find a way to see Orders moving to clients - Shops.  
5. Statistics for Shop - Total Sum for Orders, Number of Orders, Commission to be paid 
6. Drivers can choose orders (Online / Offline).  
7. Change order status to On Delivery (add identification and change status to Order) 
8. Order Delivered 
9. Statistics for Driver – Total Sum for Order delivered, Commission  
 
Expose part of the Web API to be use by/in different applications.