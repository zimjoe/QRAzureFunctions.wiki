# QR Code Generator on Azure Functions
This project started as a simple Azure function to test deployment processes from GitHub Actions and kind took off from there. There are still places in the namespace that refer to AzureFunction and I may go back and refactor that at some point. Since this started as a test, I just jammed all the code in a single project for simplicity's sake.  That said, it seems like Microsoft wants functions to be small instead of big "Clean" multi projects affairs. 

The rest of the project just sort of happened like in the book "If you give a Pig a Pancake". _(Once he had a pancake, he wanted syrup and it keeps going from there)_

The generator lives on my development account on Azure.  You can test it below.  Feel free to make some QR codes until my budget for the month runs out.  
### WiFi Generator
#### GET
```html
https://joesazurefunction.azurewebsites.net/api/WifiQR?wifiname=GuestsAndRandos&passcode=DontStealMyWifi
```
#### POST
```javascript
// post to https://joesazurefunction.azurewebsites.net/api/WifiQR
// body
{
    WifiName: "GuestsAndRandos",
    Passcode: "DontStealMyWifi"
}
```
### Url Generator
#### GET
```html
https://joesazurefunction.azurewebsites.net/api/UrlQR?Url=https://github.com/zimjoe/QRAzureFunctions/wiki
```
#### POST
```javascript
// post to https://joesazurefunction.azurewebsites.net/api/UrlQR
// body
{
    Url: "https://github.com/zimjoe/QRAzureFunctions/wiki"
}
```
### Email Generator
#### GET
```html
http://joesazurefunction.azurewebsites.net/api/MailQr?MailReceiver=joe@zimjoe.com
http://joesazurefunction.azurewebsites.net/api/MailQr?MailReceiver=joe@zimjoe.com&subject=test%20Values&message=Message%20up%20to%202k%20letters&encoding=0
```
#### POST
```javascript
// post to https://joesazurefunction.azurewebsites.net/api/MailQR
// body
{
    MailReceiver:"joe@zimjoe.com",
    Subject:"test Values", // optional
    Message:"Message up to 2k letters", // optional
    Encoding:0 // optional will default to 0
}
```

## QRCoder
https://github.com/codebude/QRCoder

Once I had a function deploying to Azure, I figured a simple implementation of the very good QRCoder library would be useful.  This library makes QR codes really easy to build.

## Fluent Validation
Once I had incoming data, I figured that I had better start validating it.  I really like Fluent Validation as a concept and use it pretty extensively. Many of the Azure Function articles just have inline parameter sniffing and checking. 

I found a great article here https://www.tomfaltesek.com/azure-functions-input-validation/ that had figured out a solid way to de-serialize the post body and run it through validation. The extension method approach seemed like a nice middle ground to remove a lot of boiler plate validation without using a full DI approach like I would in a Web API project. I added a simple addition for grabbing the query-string and validating that as well.

## Testing
I went with xUnit for testing tasks.  Since this service is so simple, the testing really just covers the validation.  I need to add test checking to my build and release job.  I'll update this when I do.

## Code QL
I wanted to put the GitHub code scanning to the test.  It was easy to set up and runs on every pull to the main.

## License
I went with the UnLicense, so take what is helpful from this research project.  I borrowed a lot from a great article, you may want to check if he has a license or not.  (It's on the internet, I assume he is helping y'all out)

