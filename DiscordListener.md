Below is an example configuration for the DiscordListener plugin.  Add it to your listeners array to use.

**Example**
```json
"listeners": [
		{
			"name": "DiscordListener",
			"class": "com.glang.watch.discord.DiscordListener",
			"parameters": {
				"maxSleep": "10000",
				"maxEvents": "10",
				"rateLimit": "5",
				"maxLength": "25",
				"lowStock": "30",
				"ttsAlerts": false,
				"customAlert": "@everyone Store has been updated!",
				"alertFlags": "BACK_IN_STOCK,IN_STOCK",
				"endpoint": "https://discordapp.com/api/webhooks/{webhook.id}/{webhook.token}",
				"notifyErrors": false
			}
		}
	]
```

***

* name: Name of the plugin.  **Required**.
* class: Fully qualified class name of the plugin.  **Required**.
* parameters: Only parameters marked Required are required.  **Required**.
parameters.maxSleep: Maximum sleep duration while waiting between Discord WebHook limitations (in milliseconds). **Optional**. _Default 3000_.
* parameters.maxEvents: Maximum number of embeds sent per message.  **Optional**. _Default 10_.
* parameters.rateLimit: Maximum number of messages Discord allows in a given time-frame.  This value should not be changed unless Discord changes their limitations. **Optional**. _Default 5_.
* parameters.maxLength: Maximum character length per line in an embed.  This will not break up whole words, but will add breaks between words if maxLength is exceeded.  **Optional**. _Default 25_.
* parameters.lowStock: Minimum value to highlight products with low stock variants.  Low stock products will be highlighted red.  **Optional**. _Default 30_.
* parameters.ttsAlerts: Boolean value.  If true text to speech will be enabled for the alert message.  This will not work for the mobile version of Discord.  **Optional**. _Default false_.
* parameters.customAlert: Changes the default alert message when an alertFlag is triggered.  **Optional**. _Default "Store has been updated!"_.
* parameters.alertFlags: Determines when an alert is included in the Discord message.  Alert message is sent at the end of a store update.  Valid values include OUT_OF_STOCK, BACK_IN_STOCK, IN_STOCK, REMOVED, STOCK_CHANGE and should be supplied in a comma delimited list.  **Optional**. _Default none_.
* parameters.endpoint: Endpoint for the Discord Webhook.  **Required**.
* parameters.notifyErrors: Send a notification Webhook that some connectivity related issue has occurred.  **Optional**. _Default false_.