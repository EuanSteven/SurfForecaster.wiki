
   ### Latitude & Longitude (Required)
   * Go to [Google Maps](https://www.google.com/maps) and find the Beach that you want to get a Forecast for, then Right-Click and copy the Lat & Long from Google Maps and paste it in `main.py`.


<a id="api"></a>   
### API-Key (Required)
   * Go to [StormGlass](https://stormglass.io/) and click "Try for Free", you will need to Sign Up, it will then redirect you to the [Dashboard](https://dashboard.stormglass.io/). It will then provide you with an API-Key, you can then paste that in `main.py`.
   
   ### Email Support (Optional)
   * To add email support, you will need to allow "[Less Secure Apps](https://myaccount.google.com/lesssecureapps)" on the Google Account you are using to send the email. 
  
   **WARNING** - This will make your account more vulnerable to less-secure apps. [Learn More](https://support.google.com/accounts/answer/6010255?p=less-secure-apps&hl=en-GB&visit_id=637672482665758342-55459182&rd=1).
   * To remove email support, either remove the code starting from `mail_content` to `print('Mail Send')`. 
   * `mail_content` - Input the Content of the email you want to send
   * `sender_address` - Input the Email Address of the Google Account above. This will be used to send the email.
   * `sender_pass` - Input the password of the Google Account
   * `receiver_address` - Input the address that you want to send the email to.
   * `message['Subject']` - Input the subject line of the email.

   ### Discord Support (Optional)
   * To add discord support, you will need a Webhook URL. To get one of these, follow [this guide](https://help.dashe.io/en/articles/2521940-how-to-create-a-discord-webhook-url), you will need to then paste the URL where it says `(url='DISCORD-WEBHOOK-URL')`.
   * `content` - Input the content of the Discord Message you want to send.
