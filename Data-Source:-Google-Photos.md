This data source adds your photos, videos, and albums from Google Photos.

<table>
  <tr>
    <th colspan="2">Google Photos</th>
  </tr>
  <tr>
    <td><b>Site</b></td>
    <td><a href="https://photos.google.com">https://photos.google.com</a></td>
  </tr>
  <tr>
    <td><b>Listing Mode</b></td>
    <td>✅ Download via API<br>⬜️ Import from file</td>
  </tr>
  <tr>
    <td><b>Data Source ID</b></td>
    <td><code>google_photos</code></td>
  </tr>
  <tr>
    <td><b>Authentication</b></td>
    <td>OAuth2</td>
  </tr>
  <tr>
    <td><b>OAuth2 Provider ID</b></td>
    <td><code>google</code></td>
  </tr>
  <tr>
    <td><b>OAuth2 App Config</b></td>
    <td>
       <pre><code>[oauth2.providers.google]
client_id = "YOUR_APP_ID"
client_secret = "YOUR_APP_SECRET"
auth_url = "https://accounts.google.com/o/oauth2/auth"
token_url = "https://accounts.google.com/o/oauth2/token"
</code></pre>
     </td>
   </tr>
</table>

## Creating OAuth2 App Credentials

[See instructions here](https://github.com/mholt/timeliner/wiki/OAuth:-Google) for creating a Google Developers project, getting app credentials, and enabling the API.


## Adding your photos and videos

Then, make sure you've added your Google Photos account:

```
$ timeliner add-account google_photos/you@gmail.com
```

Then get all your content:

```
$ timeliner get-all google_photos/you@gmail.com
```

Timeliner will concurrently get all your photos and videos from your feed in reverse-chronological order while iterating all albums and grouping items into them on your timeline.

## Caveats

- [Location data is stripped](https://github.com/mholt/photobak/issues/20). Photos are downloaded with their full EXIF metadata except for latitude and longitude. This is unfortunate. We recommend augmenting your timeline with [Google Location History](https://github.com/mholt/timeliner/wiki/Data-Source:-Google-Location-History) to add location data.

- If photos are changed on Google Photos after being added to your timeline, there is no way to download those changes without a full `-reprocess` flag. Even after a photo is edited in Google Photos, only the current edit  available. No version information is provided.

- Album enrichments are not available.

----------------

_Note: Timeliner does not duplicate the functionality of Google Photos. It is a read-only API client that aggressively caches the photos for quick, accessible rendering on the account owner's computer so that the application can work offline. Timeliner encourages use of the Google Photos platform because it results in a richer projection of the user's data._