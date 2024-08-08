Since TransSocial is pure HTML, CSS and JavaScript, it's fairly easy to setup.

## Setting Up Firebase
(If you did this step, skip to the next step)
- Go to https://console.firebase.google.com/ (Sign in with your Google account if prompted)
- If you don't have a Firebase project already, click on "Get started with a Firebase project". If you do have a project, click on "Create a project"
- You can name your project anything. Agree to the terms and click Continue.
- You can enable or disable Google Analytics, anything works, then click Continue.
- Once your project is setup, click Continue.
- You'll be greeted by this screen:
![image](https://github.com/user-attachments/assets/23fd6d31-1396-422d-a1ab-1066a570e197)
- Click the "Web" icon on the home screen.
- You can name it anything and optionally enable Firebase hosting, then click "Continue to console"
- Now that you have an app setup - go to the sidebar and click "Build", then "Authentication"<br/>
![image](https://github.com/user-attachments/assets/cdf111c0-c799-4998-9c7e-a38ce7a0c721)
- Click "Get Started", you'll be brought to "Sign-in method". Click on "Email/Password".
- Enable "Email/Password" but leave "Email link (passwordless sign-in)" unchecked. Then, save it.
![image](https://github.com/user-attachments/assets/d5675907-c0d2-4246-9d1e-ab1a8ed0a057)
- Go back to the sidebar, click "Build" then click on "Realtime Database"
- Click on "Create Database". You can choose any location that works for you then click "Next".
- Click on "Start in **test mode**", then Enable.<br/>
![image](https://github.com/user-attachments/assets/e8970078-8b76-4c1f-80bd-ff1428331019)
- Almost done! Click on "Build" again, then find "Storage" and click on it.
- Click "Get started" then "Start in **test mode**"<br/>
![image](https://github.com/user-attachments/assets/b75c70d9-cd20-4536-9455-c58e1dc7291b)
- Choose any location then click "Done"<br/>
We're done setting up Firebase! Now, we just need to setup TransSocial.

## Setting up TransSocial
- Firstly, go to https://github.com/katniny/transsocial (you're already here), then navigate to the main branch.<br/>
![image](https://github.com/user-attachments/assets/10aeb39b-ed33-4dca-a996-d7852651e812)
- On the right, click "Code" then "Download ZIP"<br/>
![image](https://github.com/user-attachments/assets/652beac5-0d2e-4165-8731-16ea024ce85b)
- Once the ZIP is downloaded, go to your file manager and extract it.
- Open it with your code editor (We recommend [VS Code](https://code.visualstudio.com/))
- Navigate to "assets/js/ts_fas_acih.js"
![image](https://github.com/user-attachments/assets/1c204283-2c58-4e44-92d4-cac93fa53a7a)
- We'll need our Firebase config. Go to the Firebase console and go to your project.
- On the top left of the sidebar, click on the Gear icon then "Project Settings"<br/>
![image](https://github.com/user-attachments/assets/d0c3132a-6eed-41f2-ad43-ce85ee4a015c)
- Scroll down and find "SDK setup and configuration". Click the "Config" option.<br/>
![image](https://github.com/user-attachments/assets/d8dc77c3-fac6-4c62-b874-5a6f6384f1c1)
- Once you do that, copy the values of "apiKey", "authDomain", "databaseURL", "projectId", "storageBucket", "messagingSenderId", "appId", and optionally "measurementId" if you enabled it.
- Replace those values in the code <br/>
![image](https://github.com/user-attachments/assets/a9dabbe1-58c0-4b9a-90b7-356097e1e3be)
- If you don't have a live server extension, we recommend getting Live Server for VS Code: https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer (we almost recommend learning how to remove .html from the URL for proper functionality).
- Run your server <br/>
![image](https://github.com/user-attachments/assets/404f9151-6a8d-4bce-9980-2c9591a683f3)
- You're done! Have fun :)
