You can set **Kutt** as your default URL shortener in [ShareX](https://getsharex.com/) app.

You need to get your API key from the settings page in Kutt. Replace your API key with `yourapikeyhere` and copy the code:

```json
{
  "Name": "kutt",
  "DestinationType": "URLShortener",
  "RequestURL": "https://kutt.it/api/url/sharex",
  "Headers": {
    "X-API-Key": "yourapikeyhere",
    "Target": "{\"target\":\"$input$\"}"
  },
  "URL": "$json:shortUrl$"
}
```

Now open ShareX app, go to `Destinations > Destination settings...`, open the last option **"Custom Uploaders"**. On this page find import button and select "import from clipboard". (You can also save the file in a .json file and import from file)

Now in destinations menu choose "Custom URL Shortener" as the default shortener.

If you have set up you custom instance of Kutt, please refer to [this issue](https://github.com/thedevs-network/kutt/issues/67) for more information.

Thanks to [@nightah](https://github.com/nightah) for configs.