This data source adds your tweets and media from Twitter to your timeline. The username you specify for this service MUST be your Twitter screen name.

By default, only top-level tweets (not replies) are stored, but storing replies can be enabled with `-twitter-replies`.

By default, retweets are not stored, but they can be enabled with `-twitter-retweets`.

<table>
  <tr>
    <th colspan="2">Twitter</th>
  </tr>
  <tr>
    <td><b>Site</b></td>
    <td><a href="https://www.twitter.com">https://www.twitter.com</a></td>
  </tr>
  <tr>
    <td><b>Listing Mode</b></td>
    <td>✅ Download via API<br>✅ Import from file</td>
  </tr>
  <tr>
    <td><b>Data Source ID</b></td>
    <td><code>twitter</code></td>
  </tr>
  <tr>
    <td><b>Authentication</b></td>
    <td>None</td>
  </tr>
</table>

## Obtaining the data file from Twitter

1. Go to https://twitter.com/settings/your_twitter_data
2. Under "Download your Twitter data", enter your password and click Confirm.
3. Follow the instructions, wait, then download your archive in .zip format.

## Importing your Twitter data

If you haven't done so already, add your Twitter account:

```
$ timeliner add-account twitter/you
```

Then just import the .zip file:

```
$ timeliner import /path/to/twitter-archive.zip twitter/you
```

## Caveats

- The Twitter API is not yet supported. (Contributions welcome!) Even when we do get support, it will only be able to download the last ~3K tweets due to API limitations, so downloading historical data through the import file will still be necessary at first.

- Twitter archives significantly downgrade the quality and resolution of images. TODO: We may be able to try accessing the full image over the network from its URL, if it still exists online, but I'm not sure if they're any higher-res.

----------------

_Note: Timeliner does not duplicate the functionality of Twitter or the official Twitter apps._