In this wiki page you will be able to find each setting, get information on what they do, and what values they accept.

**Table of Contents**
- [settingsFileVersion:](#settingsfileversion)
- [webhookURL:](#webhookurl)
- [authType:](#authtype)
- [username:](#username)
- [password:](#password)
- [version:](#version)
- [logToConsole:](#logtoconsole)
- [tokenAlerts:](#tokenalerts)
	- [active:](#active)
	- [showTotal:](#showtotal)
- [gemAlerts](#gemalerts)
	- [active:](#active-1)
	- [showTotal:](#showtotal-1)
- [marketAlerts:](#marketalerts)
	- [sellAlert:](#sellalert)
	- [outbidAlerts:](#outbidalerts)
		- [active:](#active-2)
		- [ping:](#ping)
		- [pingUserID:](#pinguserid)
- [mentionAlerts:](#mentionalerts)
	- [everyone:](#everyone)
	- [personal:](#personal)
- [dmAlerts:](#dmalerts)
- [stats:](#stats)
	- [goodnights:](#goodnights)

## settingsFileVersion:
This setting is used for managing the Auto Settings Updater.  
**Do not edit this setting**

## webhookURL:
This setting is where you set the URL for the discord webhook.  

## authType:
This setting is used to set what kind of Minecraft account you have.  
Accepted Values: `"microsoft"`, `"mojang"`

## username:
This setting is where you put your username or email (Depending on what kind of account you have).  

## password:
This setting is where you put your password for the account. (Not required if using microsoft `authType`)

## version:
This is where you set what version you want to use. Leave blank for auto select.  
Accepted Values: `"1.17+"`

## logToConsole:
This setting toggles the bot sending alerts in the console.  
Accepted Values: `true`, `false`

## tokenAlerts:
These settings are used to control token alerts.

### active:
This setting is the main toggle for token alerts. If set to false, token alerts will not be sent.  
Accepted Values: `true`, `false`

### showTotal:
This setting toggles whether the session total should be sent in the alert.  
Accepted Values: `true`, `false`

## gemAlerts
These settings are used to control gem alerts.

### active:
This setting is the main toggle for gem alerts. If set to false, gem alerts will not be sent.  
Accepted Values: `true`, `false`

### showTotal:
This setting toggles whether the session total should be sent in the alert.  
Accepted Values: `true`, `false`

## marketAlerts:
These settings are used to control market alerts.  
***These settings are currently not used and are coming in a future update***

### sellAlert:
This setting will toggle whether alerts are sent when you sell an item. If set to false, the alerts will not be sent.  
Accepted Values: `true`, `false`

### outbidAlerts:
These settings are used to control outbid alerts.

#### active: 
This setting is the main toggle for outbid alerts. If set to false, outbid alerts will not be sent.  
Accepted Values: `true`, `false`

#### ping:
This setting will toggle whether the set "`pingUserID`' is pinged when you get outbid.
Accepted Values: `true`, `false`

#### pingUserID:
This setting is where you set your Discord user ID so you can be pinged. (If this is empty, even though ping is set to true, no ping will happen)  
Accepted Values: `"Discord User ID"`

## mentionAlerts:
These settings are used to control mention Alerts.

### everyone:
This toggles whether you will receive @everyone mentions.  
Accepted Values: `true`, `false`

### personal:
This toggles whether you will receive username mentions.  
Accepted Values: `true`, `false`

## dmAlerts:
This toggles whether you will get alerts for being messaged in-game.  
Accepted Values: `true`, `false`

## stats:
These settings control different custom stats that get tracked by the bot while being used.  
***These stats are still tracked even if set to false. You are just toggling whether they get displayed in the exit screen***  
***(This might be changed in future updates)***

### goodnights:
This settings toggles the display of how many times goodnight (or some variation) is said in the chat
Accepted Values: `true`, `false`

*More custom stats will be added in future updates*