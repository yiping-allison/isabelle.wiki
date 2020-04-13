# Overview

Necessary bot configuration variables can be found in `example.config`. In order for the bot to run, you must fill out the _JSON_ parameters correctly **and** rename the file to `.config`.

## `.config` Structure

The following snippet below shows the main configuration parameters the bot needs to run.

```json
{
	"botKey": "Insert your bot key here",
	"botPrefix": "?",
	"database": {
		"host": "your_postgre_host",
		"port": 5432,
		"user": "username here",
		"password": "pass to access database",
		"name": "database name"
	},
	"adminRole": "your bot commander role ID",
	"listingID": "your listing channelID here",
	"botChID": "your bot channelID here",
	"appID": "your application ID here"
}
```

* **botKey** - Discord bot token
* **botPrefix** - Prefix bot will recognize
* **database** - Your PostgreSQL database connection settings
* **adminRole** - ID of role from your discord server that will be able to control Isabelle
* **listingID** - ID of channel where event and trade notices will be posted
* **botChID** - ID of channel where bot will process commands from
* **appID** - ID of channel where reputation applications will be posted in

## Retrieving IDs From Discord

You can get **channel IDs** from discord by enabling developer mode in your discord settings. After developer mode is enabled, you can right click channels and select `copy ID`.

[![Image from Gyazo](https://i.gyazo.com/7600a81299ce7ae5be98e4f22c75135e.png)](https://gyazo.com/7600a81299ce7ae5be98e4f22c75135e)

Likewise, you can retrieve Role IDs by right clicking roles in server role settings.

[![Image from Gyazo](https://i.gyazo.com/4b2e7d879f0e51f2a6c158e3e41e5d71.png)](https://gyazo.com/4b2e7d879f0e51f2a6c158e3e41e5d71)