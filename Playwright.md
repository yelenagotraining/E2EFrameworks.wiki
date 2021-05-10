Welcome to the E2EFrameworks wiki!

Playwright
E2E automation framework that contains improvements that other framework are trying to achieve. 

### Test Automation Tools and Principals.. in general
* Support Modern Web Browsers and Platforms
- Chrome
- Edgechrome
- Safari
- Firefox
- etc. 
* Support for Modern Languages and Bindings
* Support for Modern Application Tech Stacks
* Support of extensibility by 3rd parties
* CI/CD support out of the box, Docker or any modern platform integration
* Open source or open source to a certain degree


### Playwright
Node library which provides a high-level API to control Chrome, Firefox, and Webkit with a single API. 

Playwright now supports following language bindings:
JS & TS
Python
C#
Go
Java

What does playwright have?
Auto wait that can span scenarios and pages. 
Intercept which can be used to get performance details. 

![](https://github.com/yelenagotraining/E2EFrameworks/blob/30e3b131fd704d0f461b42bf1c7835c11816f8bf/Playwright.png)

#### Selenium vs Playwright
![](https://raw.githubusercontent.com/yelenagotraining/E2EFrameworks/main/PlaywrightSelenium.PNG)

### System Requirements
* NodeJS

### Playwright installation
* Playwright is easy to install: `npm i -D playwright`

### To start a new project
* Create a new directory
* Open it in visual studio code
* create a new file called package.json
* Add following code:
```
{
    "devDependencies": {
        "playwright": "1.7.0"
    }
}
```
* run following command to install package:
`npm install`
- npm install will download all the necessary packages including drivers needed to interact with the browser
```
Downloading chromium v833159 - 90.1 Mb [====================] 100% 0.0s
chromium v833159 downloaded to C:\Users\YelenaGouralnik\AppData\Local\ms-playwright\chromium-833159
Downloading firefox v1221 - 75.4 Mb [=================   ] 84% 3.6s
```
* Add a file called SimpleTest.js
First line of code is:
`const {chromium} = require('playwright');`
If you control click on 'playwright' you'll see all the imports 

Then we are writing an async block:
```JavaScript
(async() => {

  //inside this block
  const browser = await chromium.launch({
    headless:false
  });
  const page = await browser.newPage();
  await page.goto("https://executeautomation.com");
  await page.screenshot({path: `ea.png`})
  await browser.close();
})();
```

* As you can see there are a lot of awaits in here. Every action is starts with an Await statement which means, by default, we will wait until something happens. 
* Also, you can see the headless is set to false. Which means once we run this test, a browser will open
   * Setting this to true, will leave the browser closed
* To run the test type: 
`node simpletest.js`

### Working with Playwright CLI
* Many automation tools have record and playback, playwright has sort of an R and P tool, which is called Playwright CLI. 
* Details can be found on [https://playwright.dev/docs/cli/](https://playwright.dev/docs/cli/)
* on the command line type `npx playwright codegen wikipedia.org`
   * This will open a recorder which will record all your actions
   * Copy and paste it into a file
> Using record and playback tool will teach you how to use selectors and how to interact with playwrightjs. 















