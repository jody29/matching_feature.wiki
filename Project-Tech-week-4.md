# Deployment
When my application was finally done, I decided to deploy my application on the web. I found 2 deployment platforms: Heroku and Vercel.

### Vercel
Vercel is a platform to deploy and manage your web apps but the front-end part only. Though the steps are very easy. You just need to connect your Github account with Vercel and then choose the repository which has the project you wish to deploy. Once added, it will also keep track of any changes you’ll do in your master branch and will keep re-deploying the app with those changes.

### Heroku
Heroku is a platform that lets developers deploy, manage, scale web apps. It provides its own CLI which lets you use your terminal to track changes or deploy your code directly to Heroku after logging in. They provide a detailed and step by step guide for beginners as soon as you sign up and set up your account.

Due to the fact that Vercel is only for the front-end part only, I decided to use Heroku. After several trial and errors with Heroku, I also tried to use Vercel. After all, Vercel did not work for me and kept on giving me errors. After several attempts I managed to deploy my application on Heroku. 

The main reason why I was not able to deploy my application on Heroku, was because I did not had a ``procfile`` inside my repository. Heroku apps include a Procfile that specifies the commands that are executed by the app on startup. You can use a Procfile to declare a variety of process types, including:
* Your app’s web server
* Multiple types of worker processes
* A singleton process, such as a clock
* Tasks to run before a new release is deployed