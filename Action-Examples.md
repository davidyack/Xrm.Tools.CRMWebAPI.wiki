### Node JS example of qualifying a lead
````
api.Create("leads",{subject:'test lead', firstname:'John', lastname:'Smith'}).then(function(leadID)
{
    console.log('Lead Id is ' + leadID);

    var data = {
            "CreateAccount": true,
            "CreateContact": true,
            "CreateOpportunity": true,
            "Status":3
        };

    api.ExecuteAction('Microsoft.Dynamics.CRM.QualifyLead', 
                data, 'leads' , leadID).then(function(result){
        console.log('lead qualified ' + result);
    },function(error){console.log(error)})
},function(error){console.log(error)}

);

````