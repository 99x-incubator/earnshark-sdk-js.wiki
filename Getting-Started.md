**1.** Node.js Runtime Environment is required. If it is not available download it from, https://nodejs.org/en/ and install it. (This will also install the Node Package Manager required for step 2)

**2.** To install the EarnShark package, type the code below in your command prompt
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`npm install earnshark-sdk`

**3.** Require the module in node.js, type the code below,
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var earnsharknpm = require(‘earnshark-sdk’);`

**4.** If you need to switch in between Debug and Live modes, use the following function,
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`earnsharknpm.isTest(true);`

**5.** These are some of the ID's required for the methods 
<br><br>

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`js var earnsharknpm = require('earnshark-sdk');`

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var key = 'YOUR KEY FROM EarnShark Dashboard';`

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var account_id = 'ACCOUNT_ID';`

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var product_id = 'PRODUCT_ID'; // integer`

<br><br>
**5.** The Product ID and key can be found by logging in to your EarnShark dashboard and then,
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;_**i.**_ Go to ‘API Integration’
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/1.png)
<br><br>&emsp;&emsp;&emsp;&emsp;_**ii.**_ Click on ‘Account Endpoint Integration’, and you will find the key and product_id &emsp;&emsp;&emsp;&emsp;available in the URL
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/2.jpg)
<br>(The Key goes beyond this screenshot, make sure to copy the whole thing)
<br><br><br>
**6.** The License ID and key can be found by logging in to your EarnShark dashboard and then,
<br><br>&emsp;&emsp;&emsp;&emsp;_**i.**_ Go to ‘License Settings’
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/3.png)
<br><br>&emsp;&emsp;&emsp;&emsp;_**ii.**_ Click the link button for the license you need
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/4.png)
<br><br>&emsp;&emsp;&emsp;&emsp;_**iii.**_ You will find the key and id available in the URL
<br><br>![](https://raw.githubusercontent.com/keshav1002/earnshark-sdk-js/master/SDK%20Images/5.png)
<br>(The Key goes beyond this screenshot, make sure to copy the whole thing)