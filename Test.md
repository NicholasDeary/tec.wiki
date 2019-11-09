### List your users

1. Go to your Slack Members page: https://my.slack.com/admin and click the cloud-shaped button at the top to download a CSV of users and their profile info on the Workspace.
2. Open the CSV in a spreadsheet application and in the `email` column, edit for each user to the email address you want to change to.
3. Delete all the columns except for `userid` and `email` so that it looks something like below:
<img src="https://i.imgur.com/t8LkOxK.png" width="371" height="147" />

4. Save this as a CSV to use later.

### Setup Postman

1. Download Postman from [here](https://www.getpostman.com/downloads) if you don't have it already (it's free!).
2. Create a new request, give it a name, and add it to a collection:
<img src="https://i.imgur.com/UVdN7nJ.png" width="300" height="180" />

3. Go to the **Headers** tab and enter the following:
<img src="https://i.imgur.com/RHeCHi8.png" width="372" height="115" />

4. You can get your own token from [here](https://api.slack.com/custom-integrations/legacy-tokens) by clicking **Request token** next to you Slack instance. 
5. Set the call type to **PATCH** and use the endpoint: `https://api.slack.com/scim/v1/Users`:
<img src="https://i.imgur.com/C6xhTwo.png" width="369" height="124" />

6. Switch to the **Body** tab and paste in:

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

7. Press **Save** on the top right of the app.

### Run your bulk email change

dwd