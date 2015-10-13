**How do I make API requests?**
- What is the base URL for all requests?
- Are there any headers or query parameters required?
- What kind of response should I expect?

**How does the API handle authentication?**    
Etsy API requires an application key that is provided during app registration. This key identifies your application to the Etsy web service and used to track overall call usage. You need this application key to start the OAuth authentication process.
- Do I need to authenticate? with user credentials?  
Only with connectUsers and unconnectUsers?  

- What can I do with an unauthenticated request?  
Find users by name, id and team; circled a specific user, get details about a connection between users  

- How can I authenticate my request? (what methods)  
By using **OAuth 1.0** to allow both read and write access to user's private data.  

Method: permission scopes  
allows apps to be more specific about the operations they intend to perform against an Etsy member's account and what data can be read with a given set of OAuth credentials.  

1. obtain temporary credentials. an app requests a set of temporary credentials ("request token".) you'll send requests with your *consumer key* (api key) signed with your *shared secret*. if match, will return *temp credentials* (including *OAuth token and token secret*)
   - pass one or more *permission scopes* depending on what aspects of the member's account you'd like to access. ex:
```
listing_w (create and edit a member's listings)
```
2. the app directs the member to a page on Etsy where the temp credentials are approved and linked to the member's account. Click on the "allow access" button. will return verifier token. then return to your app and enter in the verifier token.
3. the app exchanges the temp creds for permanent token credentials ("access token".) These credentials give the app limited access to the member's account using the API.  

`setToken()` will set the final tokens and make the call to the Etsy API. 