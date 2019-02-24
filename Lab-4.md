### A report for Lab 4

<hr>

<br><br>

## Lab Goal
### Login and Registration Activities. 
* The application must have a sign up and login activities.
### A Main page
* The Page should be Mashup of at least Two Web Services (refer to the web services from the spreadsheet). One of them should be from the list of knowledge/Machine learning/AI services and that you haven’t used in your previous work.
###  Testing
* Write at least 3-unit test cases related to your application

## Approach
### Login/ Register Interface
* Using two ngmodel to bind the data mobile phone and password which are necessary to login
* Two functions login() and pushRegister() are event binding for connecting html to the ts file.
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/1.png?raw=true)
<br>

### Login Function
* It was defined in login.ts, using storage to retrieve the user information from the local storage
* If the get status is ok, then return to a page showing 'success'
* otherwise showing error on the bottom of the simulator.
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_3.png?raw=true) 
<br>

### Dismiss and pushRegister function
* Dismiss will dismiss the window
* pushRegister will navigate the page to the home page with the navigation controller
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_4.png?raw=true)
<br>

### The UI of more page
* Using *ngIf to decide whether the user have logined in or not
* The initialization of Boolean variables Logined and notLogined is defined in the more.ts file
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_5.png?raw=true)
<br>

### Functions in the more.ts
* showmodal() will automatically create a new window under the first level page 'more'
* loaduserpage will decide whether the user enter a valid mobile number and password. 
* If so, the Boolean variables will be converted respectively.
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_6.png?raw=true)
<br>

### Register.html
* Neat layout for the Register page.
* It is literally a by-product from the button of Register
* Those ng model connect those variables from the backend to the frontend
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_7.png?raw=true)
<br>

### Register.ts
* Basically the same as the login.ts page. But one thing is tricky, the registered information cannot be registered again
* Considering the time issue, no testify of enter information was processed in this lab
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_8.png?raw=true)
<br>

### Baseui
* That file was like defining two useful UI control function to handle the waiting of loading process.
* At the deployment stage, you could see for example when you are waiting for logging in, you will see a simple icon which is pre-defined by the ionic component
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_9.png?raw=true)
<br>

![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_10.png?raw=true)

### RESTful / provider
* This is an important file for storing apis and define the calling functions of those methods.
* Observable properties are used
* That is a login api
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_13.png?raw=true)
<br>

* That is a Register api
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_14.png?raw=true)
<br>

* HTTP interface method, IMPORTANT!
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_15.png?raw=true)
<br>

* Error Handling (Extra)
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_16.png?raw=true)
<br>

### Homepage Api
* Google search API and text to Speech API
* Layout of HTML
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_18.png?raw=true)
<br>

* The click event binding in home.ts
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_19.png?raw=true)
<hr>
<br>
<br><br>

## Deployment
* More page for login/register
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_21.png?raw=true)
<br>

* Login page
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_23.png?raw=true)
<br>

* Register Page
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_24.png?raw=true)
<br>

* Showing loading
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_25.png?raw=true)
<br>

* Successfully log in
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_27.png?raw=true)
<br>

* The home page for api testing
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_28.png?raw=true)
<br>

* The result view
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_29.png?raw=true)
<br>

* Karma testing snip
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_30.png?raw=true)
<br>

* More unit-testing
![](https://github.com/a190884810/CS5551/blob/master/L4/screenshot/Snip20190224_33.png?raw=true)
<br><br>

## Evaluating and limitation
* I have to thank my co-worker Sun, Chen and myself for engaging a lot in this class and the project.
* No matter how the grade as the result, I did learn a lot from the process of learning.
* I can remember I paid like more than 20 hours for this assignment, systematically learn the angular and ionic, even it just end up at entrance level.
* Hope we can still move forward and make more progress.
* There are many limitations, and I am not going to illustrate them all. Sorry!

<br>

## Related work
* Github link: https://github.com/a190884810/CS5551/tree/master/L4
* Youtube Link: https://youtu.be/RPeEAFEjG7c
