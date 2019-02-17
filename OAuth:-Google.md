These instructions will help you set up Google OAuth2 client credentials so you can use Timeliner with Google APIs.

The only thing here that's specific to Timeliner is the OAuth redirect URI (which you can change from the default, anyway).

1. While logged into your Google account, go to [Google Developer Console](https://console.developers.google.com) and [Create a New Project](https://console.developers.google.com/projectcreate).
2. After the project has been created, switch to that project.
3. Go to "APIs and Services" then [Credentials](https://console.developers.google.com/apis/credentials).
4. You'll need to [create an OAuth consent screen](https://console.developers.google.com/apis/credentials/consent). You can just fill out the name of the application and hit Save.
5. Then [Create OAuth client credentials](https://console.developers.google.com/apis/credentials/oauthclient). Make a "Web application" and authorize this redirect URI: `http://localhost:8008/oauth2-redirect`
6. Congrats, you now have a Client ID and Client Secret. Put those into your Timeliner config file (`timeliner.toml` is the default name of the file).
7. Be sure to [Enable APIs and Services](https://console.developers.google.com/apis/library) that you'll use. This brings you to the API Library.
8. Enable the API(s) you need. For example, you can enable the [Google Photos API](https://console.developers.google.com/apis/library/photoslibrary.googleapis.com) to integrate with your Google Photos content.