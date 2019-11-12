1. Download Postman from [here](https://www.getpostman.com/downloads) if you don't have it already (it's free!).
2. Create a new request, give it a name, and add it to a collection:
<img src="https://i.imgur.com/UVdN7nJ.png" width="300" height="180" />

3. Go to the **Headers** tab and enter the following:
<img src="https://i.imgur.com/RHeCHi8.png" width="372" height="115" />

4. You can get your own token from [here](https://api.slack.com/custom-integrations/legacy-tokens) by clicking **Request token** next to you Slack instance. 
5. Set the call type to **PATCH** and use the endpoint: `https://api.slack.com/scim/v1/Users`:
<img src="https://i.imgur.com/C6xhTwo.png" width="369" height="124" />
