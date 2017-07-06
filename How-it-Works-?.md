_On how to find your Key and product_id, check 'Getting Started' chapter._

***


**Methods Available**

1.	Get Account Information
2.	Get License Information
3.	Get All Licenses Of Product
4.	Add New Subscription 
5.	Get Payment URL 
6.	Get Account Payments 
7.	Renew Subscription 

***
###**1. Get Account Information**
You can retrieve information about a particular account/subscription by using this method.
<br><br>`earnsharknpm.getAccountInformation(product_id,key,account_id).then(function(data){`
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`console.log(data)`
<br>`},function(err){`
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`console.log(err)`
<br>`});`
<br><br>

###  **2. Get License Information**
You can retrieve information on a particular license, by the using this method.
<br><br>`var license_id = 'ID'; // integer`
<br><br>`var license_token = 'YOUR LICENSE TOKEN'`
<br><br>`earnsharknpm.getLicenseInformation(product_id, license_token, license_id).then(function(data) {`
<br>&nbsp;&nbsp;&nbsp;&nbsp; `console.log(data)`
<br>`}, function(err) {`
<br>&nbsp;&nbsp;&nbsp;&nbsp; `console.log(err)`
<br>`});`
<br><br>

###**3. Get All Licenses Of Product**
You can retrieve all the license data for a particular product, using this method.
<br><br>`earnsharknpm.getAllLicensesOfProduct(product_id, key).then(function(data) {`
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`console.log(data)  `  
<br>`}, function(err) {`
    <br>&nbsp;&nbsp;&nbsp;&nbsp;`console.log(err)`
<br>`});`



