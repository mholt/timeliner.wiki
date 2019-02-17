These instructions will help you set up Facebook OAuth2 client credentials so you can use Timeliner with the Facebook Graph API.

The only thing here that's specific to Timeliner is the OAuth redirect URI (which you can change from the default, anyway).

1. Go to [Facebook Developers](https://developers.facebook.com)
2. Create a New App.
3. If you aren't taken to your new app immediately, go to the [App Dashboard](https://developers.facebook.com/apps/) and click on your new app.
4. Under Settings > Basic, you'll find an App ID and an App Secret. These are your Client ID and Client Secret for OAuth; so put them into your Timeliner config file (`timeliner.toml`).
