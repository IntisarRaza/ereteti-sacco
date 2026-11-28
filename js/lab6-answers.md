# Lab 6 — my answers

Name: Intisar Hassan Raza
Admission number: 227168

## 1. Why does PHP check the member number again?
Because javascript validation in the browser can be disabled. A user could disable javascript or submit data using another method.Server-side validation ensures that only valid member numbers are accepted.

## 2. What does 'issd' mean in bind_param?
They tell MySQL how to handle each value when executing the prepared statement for instance i is interger refering to the farmer's ID, s is string refering to the delivery date, s is another string refering to the delivery session and d is double refering to the litres delivered.

## 3. Why is Delete a POST form while Edit is a link?
Edit is a link because it opens a apage where the user can view and change delivery details while delete uses a POST form because it performs an action that removes a record from the database.POST is more appropriate for actions that change data while links normally navigate between pages.

## 4. What happens with the SQL injection date?
When someone enters 'OR '1'='1, the prepared statement treats it as ordinary text rather than executable SQL code. Therefore, it does not change the SQL query or return every delivery record, this helps protect the database against SQL injection attacks.