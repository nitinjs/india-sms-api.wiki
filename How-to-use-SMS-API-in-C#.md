Welcome to the india-sms-api wiki!



    Download Wiki
    New Page
    Edit Page
    Delete Page
    Un-follow (2)
    Subscribe

Before using this API you need to create your free account at
http://www.way2sms.com
or
http://www.160by2.com

Usage:
1. Create object of the class (pass username and password to the constructor)
2. Call the login function
3. Call the SendSms function (pass mobile number and message to be sent)

` OneSixtybyTwo o160 = new OneSixtybyTwo("username", "pass");`
 `o160.Login();`
 `o160.SendSms("10 digit phone", "Test Message");`
 
` Way2Sms oway2 = new Way2Sms("username", "pass");`
 `oway2.Login();`
 `oway2.SendSms("10 digit phone", "Test Message");`
 

