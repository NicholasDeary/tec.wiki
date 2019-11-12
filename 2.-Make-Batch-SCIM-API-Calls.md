**Note: If you need to set up Postman to use with Slack, you can follow [this guide](https://github.com/NicholasDeary/tec/wiki).**

1. In the **Body** tab, you can add your SCIM API JSON script as usually. The only difference is adding a variable in place of any values you want to bulk change. A Postman variable is set between `{{ }}` symbols, such as `{{userid}}`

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

2. Save you SCIM API call by pressing the **Save** button on the top right of the app. Give it a name to reference later on.

3. You'll need to make a CSV file with a column for each variable with a list of the user values that you want to set in bulk. To help format this, you can go to your Slack Members page: https://my.slack.com/admin and click the cloud-shaped button at the top to download a CSV file of all your Slack users and their profile info.
4. You could then just filter out the columns you don't need, and then add in the values that you want set for these users in the bulk SCIM API calls. 
<img src="https://i.imgur.com/t8LkOxK.png" width="371" height="147" />

5. The important part is to make sure that the variable names in Postman match the headers of each column in your CSV so that Postman knows which values you want to bulk edit.

6. Press the **Runner** button on the top left of the app to begin the bulk SCIM API process:
<img src="https://i.imgur.com/zPTgXKd.png" width="321" height="116" />

