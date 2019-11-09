### List your users

1. Go to your Slack Members page: https://my.slack.com/admin and click the cloud-shaped button at the top to download a CSV of users and their profile info on the Workspace.
2. Open the CSV in a spreadsheet application and in the `email` column, edit for each user to the email address you want to change to.
3. Delete all the columns except for `userid` and `email` so that it looks something like below:
<img src="https://i.imgur.com/t8LkOxK.png" width="371" height="147" />

4. Save this as a CSV to use later.

### Setup Postman

1. Download Postman from [here](https://www.getpostman.com/downloads) if you don't have it already (it's free!).

```
{
    "schemas": [
        "urn:scim:schemas:core:1.0",
        "urn:scim:schemas:extension:enterprise:1.0"
    ],
    "id": "{{userid}}",
    "emails": [
        {
            "value": "{{email}}",
            "primary": true
        },
    ],  
}
```

### Run your bulk email change

dwd