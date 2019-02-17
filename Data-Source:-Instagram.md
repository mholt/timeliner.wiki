This data source adds your photos and videos from Instagram to your own timeline.

<table>
  <tr>
    <th colspan="2">Instagram</th>
  </tr>
  <tr>
    <td><b>Site</b></td>
    <td><a href="https://www.instagram.com/">https://www.instagram.com/</a></td>
  </tr>
  <tr>
    <td><b>Listing Mode</b></td>
    <td>⬜️ Download via API<br>✅ Import from file</td>
  </tr>
  <tr>
    <td><b>Data Source ID</b></td>
    <td><code>instagram</code></td>
  </tr>
  <tr>
    <td><b>Authentication</b></td>
    <td>None</td>
  </tr>
</table>

## Obtaining the data file from Instagram

1. Log into Instagram on web
2. Go to "Edit Profile"
3. Click "Privacy and Security" in the menu
4. Scroll down to "Data Download" and click "Request Download"
6. Make sure to request your download. Once you are emailed your download link, download the zip file.

You may leave the downloaded zip file alone; no need to extract it.

## Importing Instagram media

If you haven't done so already, add your Instagram account:

```
$ timeliner add-account instagram/your_handle
```

Then just import the zip file:

```
$ timeliner import /path/to/instagram_archive.zip instagram/your_handle
```

## Caveats

- Instagram's API was basically turned off in 2018, and the only Graph API support as of 2019 is very limited and only for business accounts and won't meet Timeliner's needs. So the only way is through importing from an archive.

- Very little information and metadata is available with each item. (At least the integration was simple!)

----------------

_Note: Timeliner does not duplicate or replace the functionality of Instagram._