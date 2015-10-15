**How do I make API requests?**  
GET - reads a resource. returns HTTP 200 on success. 400 on failure.

- What is the base URL for all requests?  
`https://openapi.etsy.com/v2/`

`:listing_id` is the unique id of resources and we have to change it for the correct placeholder before making a call  

- Are there any headers or query parameters required?  
Yes. we need query params of the URL or as POST params. The params are `string, int, epoch, float, boolean, user_id_or_name, shop_id_or_name, team_id_or_name`  

- What kind of response should I expect?
the response format's standard structure:
```
{
     "count":integer,
     "results": [
         { result object }
     ],
     "params": { parameters },
     "type":result type
}

```
Where `count` specified the total number of results available for this call. `results` will be and array for results. `params` will be the parameters that were passed in the request. type specified the type of objects in the results array.  

**How does the API handle authentication?**    
Etsy API requires an application key that is provided during app registration. This key identifies your application to the Etsy web service and used to track overall call usage. You need this application key to start the OAuth authentication process.

*query string parameter* starts with a `?`. this says this is the beginning of the parametes. `api_key=jfioajfnoefnjewfe`

- Do I need to authenticate? with user credentials?  
Yes  

- What can I do with an unauthenticated request?  
Find users by name, id and team; circled a specific user, get details about a connection between users  

- How can I authenticate my request? (what methods)  
*Api key.* Also by using **OAuth 1.0** to allow both read and write access to user's private data.  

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

- Group or collection of products: category, treasury, any -listing
 - category: `/categories`

##notes
- when you create a listing, must pass a `category_id`(field param) for that listing
- *query string parameter* starts with a `?`. this says this is the beginning of the parametes. `api_key=ke6zhslim00p3o1qq2se1ejr`
- postman: (URL param key : value)- api_key : 2345678, category : Books and Zines/Bookmark, limit : 100
- `&category=..`
- location path needs to match the etsy api path
- **each file represents a request from the api**

##associations
- `/v2/listings/active?includes=Images`
- multiple: `/v2/listings/active?includes=Images,Shop`
- loads only first image: `/v2/listings/active?includes=Images:1:0`
- specify which fields of an association are returned: `/v2/listings/active?includes=Images(url_75x75,hex_code)`