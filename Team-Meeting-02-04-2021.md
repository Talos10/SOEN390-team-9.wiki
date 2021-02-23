# Description
First meeting for sprint 2.  
We gathered to decide on the structure of our database for the products page.  
The colors and raw materials implementation to the database was heavily debated.  
We need to discuss whether to modify/delete models.  

## Rundown

### CSV
To be processed in the front end

### Database
Order finished table (build)  
* Orderid
* Status
* Date
* Price

Relation order finished table
* Order id -- finished good --qty
* Order id -- finished good 2 --qty

Relation order semi-finished table
* Order id -- semi finished --qty

Relation order raw table
* Order id -- raw --qty

Raw materials: to be purchased from seller table
* Id
* Name (spring)
* Qty 
* Price 
* vendor

Semi-finished table:
* Id 
* Name (Carbon Fiber Frame, wheel) 
* Qty
* Price

Semi-finished - raw material relation table:
* Semi-finished id
* Raw material id

Finished table:
* Id
* Name
* Qty
* Price of construction
* Price of selling

Finished - semi-finished relation table:
* Finished_id
* Semi_finished_id

### Distributed Tasks
* Tommy (Finish sprint 1 + Add more wireframes for sprint 2)
* Razvan (Create database according to design)
* Phong (Create routes for models)
* Jason (CSV + then help where ever is needed)
* Cosmin (Frontend product tabs)
* Patrick (Frontend + then help where ever is needed)
* David (Frontend + then help where ever is needed)
* Sebastien (Create routes + then help where ever is needed)