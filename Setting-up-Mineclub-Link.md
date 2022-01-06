To setup Mineclub Link you need to run 2 commands inside the folder where the code is contained:  
`npm i` # This is used to download dependencies which allow the code to run.  
`npm run start` # This will create the `settings.js` file which is where you can set your login information and toggle different alerts and stats

The main settings you will need to set are:
- `username`: Change this to your email. (or username if on a legacy account)
- `password`: Account password. (Your password is never shared with me or any other people)
- `authType`: This needs to be either "microsoft" or "mojang" depending on whether you have migrated your account or not.
- `webhookURL`: A url to a webhook in your Discord where you want logs to be sent.  
(A full list of each setting and description can be found in the "[Settings Explained](https://github.com/TheMysterys/Mineclub-Link/wiki/Settings-Explained)" page)

Once you have set the settings you just need to run `npm run start` again and you now have Mineclub Link working on your computer