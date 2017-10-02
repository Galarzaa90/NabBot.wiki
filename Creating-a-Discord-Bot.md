## Creating Application
In order to run your own instance of **Nab Bot**, you need to create a new application. To do so, go to [this](https://discordapp.com/developers/applications/me) page, login when requires and click on create a new application.

In the next screen, you will be asked to fill some fields. Only the App Name field is necessary, although it is recommended to upload an app icon.

Once it has been created, you need to create a **Bot User** and you're done, you have your bot set up and ready to join servers. You will need two things from this page, your **Client ID** and your **Token**.

## Inviting your bot to your server
To invite your new bot to your server, you need to use a authentication URL:  
<https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID_HERE&scope=bot&permissions=519232>  
*Replace CLIENT_ID_HERE with your bot's* **Client ID***.*

Authorize your bot and you will see it in your server now.

## Running your bot
The first time you run ``nabbot.py``, you will be asked for a token, here's where you will use the token given on the create application page.

Congratulations! You have your own bot running!
