### C# example of creating one record and then multiple related ones. 
In this example an Account is created, so is the Primary Contact, an Opportunity and a Task is created on the Opportunity.  All this is done in one call to the API.
````
 dynamic account = new ExpandoObject();
 account.name = "Test Account " + DateTime.Now.ToString();

 dynamic primaryContact = new ExpandoObject();
 primaryContact.firstname = "John";
 primaryContact.lastname = "Smith;";
 account.primarycontactid = primaryContact;

 dynamic opportunity = new ExpandoObject();
 opportunity.name = "OP for " + account.name;
 account.opportunity_customer_accounts = new object[] { opportunity };
 dynamic task = new ExpandoObject();

 task.subject = "Task for opportunity";
 opportunity.Opportunity_Tasks = new object[] { task };

 Guid createdID = await api.Create("accounts", account);
````