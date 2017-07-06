_On how to find your Key and product_id, check 'Getting Started' chapter._

***


# **Methods Available**

1.	Get Account Information
2.	Get License Information
3.	Get All Licenses Of Product
4.	Add New Subscription 
5.	Get Payment URL 
6.	Get Account Payments 
7.	Renew Subscription 

***
### **1. Get Account Information**
You can retrieve information about a particular account/subscription by using this method.
```node
earnsharknpm.getAccountInformation(product_id,key,account_id).then(function(data){
    console.log(data)
},function(err){
    console.log(err)
});
```

###  **2. Get License Information**
You can retrieve information on a particular license, by the using this method.
```node
var license_id = 'ID'; // integer

var license_token = 'YOUR LICENSE TOKEN'

earnsharknpm.getLicenseInformation(product_id, license_token, license_id).then(function(data) {
    console.log(data)
}, function(err) {
    console.log(err)
});
```

### **3. Get All Licenses Of Product**
You can retrieve all the license data for a particular product, using this method.
```node
earnsharknpm.getAllLicensesOfProduct(product_id, key).then(function(data) {
    console.log(data)
}, function(err) {
    console.log(err)
});
```

### **4. Add New Subscription**
You can add a new subscription to a product (creates a new user), using this method.

```node
var body = {
            "account":{
                    "name":"Account Name",
                    "email":"Account@example.com",
                    "accountID":"123456",
                    "start_date":"01/01/2016"
                },
                "license_id":0,
                "enableNotifications" : false,
                "sendInvoiceNow" : true
            }

earnsharknpm.addNewSubscription(product_id, key, body).then(function(data) {
    console.log(data)
}, function(err) {
    console.log(err)
})
```
### **5. Get Payment URL **
You can get the portal URL for a subscription(linked to PayPal), by using this method.
```node
earnsharknpm.getPaymentURL(product_id, key,  data.account_id, data.redirect)
```

### **6. Get Account Payments**
You can get all the payment transactions associated with the account, by using this method. 
```node
earnsharknpm.getAccountPayments(product_id, account_id,key).then(function(data) {
   console.log(data)
}, function(err) {
   console.log(err)
});
````

### **7. Renew Subscription**
Renew/Update a Subscription
```node
earnshark.renewSubscription(product_id,key,subscription_id,new_license_id).then(function(data){
  console.log(data)
},function(err){
  console.log(err)
});
```
_The product ID, key, subscription ID and the new license ID are required. The subscription ID can be retrieved by calling the getAccountInformation method._

![image](https://github.com/kniveditha/earnshark-sdk-js/blob/master/license.PNG)


