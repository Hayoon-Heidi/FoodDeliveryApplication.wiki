<table>
<tr><th colspan="6">Make a category for menu</th></tr>
<tr><th>\</th><th>Support Category</th><th>Refactoring Category</th><th>Item Description</th><th>Identified By</th><th>Hours Estimation</th></tr>
<tr><td>1</td><td>enhancement</td><td>architectural refactoring</td><td>Make a database table for menu category</td><td>Yerin Shin</td><td>1 hour</td></tr>
<tr><td>2</td><td>enhancement</td><td>data refactoring</td><td>Insert some sample entries and CRUD test on h2 console</td><td>Yerin Shin</td><td>0.5 hour</td></tr>
<tr><td>3</td><td></td><td>code refactoring</td><td>Update jsp files to show, add, edit categories</td><td>Yerin Shin</td><td>1 hour</td></tr>
<tr><td>4</td><td></td><td>code refactoring</td><td>Add model class, update DAO, mapper, controller classes</td><td>Yerin Shin</td><td>4 hours</td></tr>
<tr><td>5</td><td>adaptations</td><td></td><td>Integration test</td><td>Hayoon Kim</td><td>1 hour</td></tr>
</table>

<table>
<tr><th colspan="6">Customer Review</th></tr>
<tr><th>\</th><th>Support Category</th><th>Refactoring Category</th><th>Item Description</th><th>Identified By</th><th>Hours Estimation</th></tr>
<tr><td>1</td><td>enhancement</td><td>architectural refactoring, code refactoring</td><td>Add image upload feature to review</td><td>Yerin Shin</td><td>2 hours</td></tr>
<tr><td>2</td><td>enhancement</td><td>data refactoring, code refactoring</td><td>Add time constraint to customer review</td><td>Hayoon Kim</td><td>3 hours</td></tr>
<tr><td>3</td><td>corrections</td><td>code refactoring</td><td>Make review deletable only for customers</td><td>Hayoon Kim</td><td>2 hours</td></tr>
<tr><td>4</td><td>adaptations</td><td></td><td>Integration test for review</td><td>Hayoon Kim</td><td>1 hour</td></tr>
</table>


## Forward Engineering

For the next 1-3 years, it would be better to implement a Carrier section and chat service between users (Customer to Restaurant, and Carrier) 

The Carrier section needs registration and my page to organized incoming and delivering orders. Therefore, we need to create a new database table for carriers just like the customer and restaurant table. The table will store the information about the carrier such as name, contact number, driving method, etc. Moreover, the way of change order status will be different. For now, restaurants have control over the order status. But, the carrier user needs to change the status of delivery (take the order and complete the delivery) which is the carrier has access to change it exclusively. 

The chat service will act as a communication platform in the application. With this feature, users do not need to contact via private phone numbers.   