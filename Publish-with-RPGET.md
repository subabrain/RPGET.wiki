
### 1. You must include the following extensions for Windows in your Setup (f.e. InnoSetup):

https://www.microsoft.com/de-de/download/details.aspx?id=5555

https://www.microsoft.com/de-de/download/details.aspx?id=30679

https://go.microsoft.com/fwlink/?LinkId=746571


Otherwise its not Possible to execute your encrypted App.


### 2. You need to know, that its possible some Malware Scanner are false/positive alerts

Here for you should try the free Virus Detection Tool "https://www.virustotal.com" - if there are false/positives - please ask the Vendor to get it out of the signature Database...


### 3. At last you should know that it is possible that the SmartScreen is popup in windows 10.

To Prevent this use the signature Tool from Microsoft: 

https://docs.microsoft.com/en-us/windows/win32/win_cert/using-the-windows-app-certification-kit

OR

Make a Self signed cert:

http://woshub.com/how-to-sign-powershell-script-with-a-code-signing-certificate/

http://woshub.com/how-to-create-self-signed-certificate-with-powershell/