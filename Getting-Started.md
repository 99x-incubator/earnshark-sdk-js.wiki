**1.** Node.js Runtime Environment is required. If it is not available download it from, https://nodejs.org/en/ and install it.

**2.** To install the EarnShark package, type the code below in your command prompt
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`npm install earnshark-sdk`

**3.** Require the module in node.js, type the code below,
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var earnsharknpm = require(‘earnshark-sdk’);`

**4.** If you need to switch in between Debug and Live modes, use the following function,
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`earnsharknpm.isTest(true);`

**5.** These are some of the ID's required for the methods 
<br><br>

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var earnsharknpm = require('earnshark-sdk');`

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var key = 'YOUR KEY FROM EarnShark Dashboard';`

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var account_id = 'ACCOUNT_ID';`

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`var product_id = 'PRODUCT_ID'; // integer`

<br><br>
**5.** The Product ID and key can be found by logging in to your EarnShark dashboard and then,
<br><br>&emsp;&emsp;&emsp;&emsp;&emsp;_**i.**_ Go to ‘API Integration’
<br><br>![](https://lh5.googleusercontent.com/X8xpNN0AmHnNVmVQtsgE0VxJGe1Vw4EIS4lpK1oyV9iTnJDE19xO_jsen1ZKUMGysAwUGyiS_r7Ld44=w1440-h794-rw)
<br><br>&emsp;&emsp;&emsp;&emsp;_**ii.**_ Click on ‘Account Endpoint Integration’, and you will find the key and product_id &emsp;&emsp;&emsp;&emsp;available in the URL
<br><br>![](https://lh4.googleusercontent.com/ceNn5fceoypUOLWqmT0xChb0JTD6cH8Xktzl4A6Np91t8v97iGT3N5Gfm4WJhMOHn8cqNeYab_0Sn4o=w1440-h794)
<br><br>
**6.** The License ID and key can be found by logging in to your EarnShark dashboard and then,
<br><br>&emsp;&emsp;&emsp;&emsp;_**i.**_ Go to ‘License Settings’
<br><br>![](https://lh5.googleusercontent.com/JyBDkY628nOF-ajy-gWjp3qKcFmq_W3SS33xIFD6UCOh0Gxvnu3cgTkDBrt7t3glaowGQ3dEy2sERx4=w1440-h794-rw)
<br><br>&emsp;&emsp;&emsp;&emsp;_**ii.**_ Click the link button for the license you need
<br><br>![](https://lh3.googleusercontent.com/2K1Jzp9qQvFIWaVvIuBIucU0DawwY9WDO6j-E0qtzOS4S5zD_GW-wLMCcaW38jLbv5UHx7kAduA94qY=w1440-h794)
<br><br>&emsp;&emsp;&emsp;&emsp;_**iii.**_ You will find the key and id available in the URL
<br><br>![](https://lh3.googleusercontent.com/f8xRqyLv7OSKbVoQOt9z86PaqODQ0YStk0x8Qabt4VRBy9Gux4IdNqBj3dqPKHPxz2PTQyztim83WZc=w1440-h794)
