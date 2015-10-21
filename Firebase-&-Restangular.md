### Reading APIs: Firebase & Restangular

#### Firebase REST

- an empty api so you can create any api you want.
- its like creating .json file with stuff that you want.
- replaces the backend.

We'll need somewhere to save our data for this week's application, and we don't have a ready API that can provide the data for us. Looks like we'll have to make our own with Firebase! Start with [the Firebase REST API docs](https://www.firebase.com/docs/rest/) and delve into the supporting documentation as necessary.

 * What **operations** does the Firebase REST API support? -`PUT`
 * Do I need to **authenticate** with Firebase to read or create data? -full control over user authentication by allowing you to authenticate users using secure `JSON Web Tokens` or JWTs. `HTTPS` is required. a successful request is returned with a `200 OK` HTTP status code and the data wrote to the firebase database. `HTTP GET` request to the same endpoint to read the data saved.  
- when a user **authenticates**, two things happen: 1. info about the user is returned in callbacks on the client device. this allows you to customize your app's user experience for that specific user. 2. the value of the `auth` variable in your app's security and firebase rules becomes defined. this variable is `null` for unauthenticated users, but for authenticated users, it is an object containing the user's unique `auth.uid`.
 * What **format** does Firebase expect data to be in? -we can use any firebase data URL as a REST endpoint by appening `.json` to the end of the URL and sending standard HTTPS requests.

#### Restangular

- better than $http

While we could totally use `$http` to interact with our Firebase apps, [the Restangular library](https://github.com/mgonto/restangular) makes interacting with [REST-ful APIs](https://en.wikipedia.org/wiki/Representational_state_transfer) _much_ easier. The whole API for Restangular fits in a single `README`, so start looking over that.

 * How do I configure a REST-ful API like Github?
 * How would I request a list of...
   * ...Repos for the class Org?
   * ...Issues for the class Repo?
   * ...Issues for a specific Milestone?

#### `ngRouter` aka `angular-route`

The simplest library for routing URLs to Controller code and loading templates is `ngRouter`, which comes as the `angular-route` package from Bower. Take some time to review the API for `$routeProvider` and the examples in the official documentation.

 * How do I define...
   * ...a route for my application with `ngRouter`?
   * ...dynamic pieces (params) to routes?
   * ...the template to load for a route?
   * ...the controller to trigger for a route?
 * How do I retrieve...
   * ...the params from a route in a controller?
   * ...the controller for a route in the view?