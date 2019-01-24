# Web Application Architecture & Development - Developer Checklist

## Introduction

A great way to start off is to ask yourself one (very open-ended) question:

**_In the future, will adding/removing/switching ______ be (relatively) easy?_**

This question can be asked again and again at every step of the development process: while you are architecting the application, before you start coding, during the development timeline, deployment to production, and beyond. 

This will hopefully make coding faster, less painful, more fun as your application grows and priorities shift.

## Things to Consider

### **Adding a new service, library or functionality**

*In the future, will it be relative easy to add this new service, or incorporate this new npm package or add this new service to what's already there?*

#### Examples

* Caching to a new layer of the application
    * GraphQL
    * static images
    *user’s order history)
* New backend service
    * Client adapter for sharing and posting Instagram media
* New client
    * Adding Vue for one section of the application
* New payments types for ecommerce
    * Adding Bitcoin and Apple Wallet as options
    * Saving multiple payments on file for a customer
    * Adding payments for new country like UK
* Additional database implementations.
    * New Redis store for quick in-memory look up to handle some of the load
    * Firebase for messaging service’s data persistence
    * Adding a cloud database
* Using a cloud managed service
    * Google PubSub
* Adding AI to analyze and create models of the data.
* Adding observables and RxJS for analytics.
* Adding different permissions for user roles
* Adding a CRM to manage all the customers
* Add financial reporting for your ecommerce
* Add and analyze client and server event analytics
* Add multivariate testing and experiments
* Make site completely SEO friendly
* Make site accessible and easy to code it accessibly
* Add an ORM to the DB
    * Add Sequelize to handle queries AND transactions now
    * Use knex for the bookshelf
* Have an iOS client use backend API
* Add a new testing framework
* Add some new test package
    * memcached mock for a memcached service integration
* Add a new testing functionality
    * Fixtures
    * Fetch-mock library
* Add new database functionality
    * ORM like Sequelize or Knext
    * Database migrations library.
* Adding a new coding language like Go
* Add a CI/CD pipeline
    * Travis
    * Harness
    * Add ready and health checks
* Add a cloud container like Kubernetes
* Add a load balancer and ingress/metrics stuff
    * Kong?
    * statsD
    * Stackdriver
* Add a new server in front of app
    * nginx
* Add logging
    * Winston
    * Collect logs differently per environment
    * Store it in something like Papertrail?
* Add new authentication methods
    * Oauth so people can log in with IG and Google.
* Add ability to email customers
* Add to add .ics file attachment ability
* Add cron functionality
    * Add ability to schedule emails to send
    * Add scheduler so scheduling many cron tasks is easy.
* Add internationalization
    * Going to Asia
    * But also Europe
* Start using Facebook Analytics in addition to a current analytics platform

**Could you add all these things to many different app environments with configurations that were a little different from each other?**

### **Removing an existing service, package or functionality**

*In the future, would removing this service be painful? Are my dependencies managed well so I can remove one without too much issues if it is not maintained anymore?*

#### Examples

* Remove REST API
    * Want to use only GraphQL from now on
* Remove a package or library.
    * Apollo is working great for GraphQL so now I want to remove Relay.
    * Not liking SPAs for SEO so removing React. Going back to some plain HTML/CSS/JS rendered on server for the views
    * Removing Redux because its overkill for my small app. Handling state manually in React components
    * Removing a SQL Database table or engine (no longer being used. Handled in different service)
    * MaterialUI is bloated and laggy, I want to remove it and do the CSS myself.
    * Mocha had added a lot of feature. How hard is it removing Jest and only using Mocha?
    * Babel and Webpack are overkill going back to approved JS browser features. Can I remove them safely?
    * Hate npm want to remove it in favor of yarn which is already installed..

### **Replacing an existing service, package or functionality with a different one**

*In the future, how hard would it be to swap out a service/methodology/library with a different or slicker one?*

#### Examples

* Switch the database management system the app is using.
    * Move from SQL to NoSQL
    * Move from Redis to Firebase
* Use a different implementation of the database management system (DMS)
    * Move from MySQL to PostgreSQL
* Switch to new JS client library
    * React to Vue
    * Angular to React
* Switch cloud platforms
    * AWS to GCP
* Update password strategies
    * Update SHA256 to next version because some quantum computer invented
* Switch Mailer service
    * Mailgun and want to move to sendGrid
* Upgrade an API major version
    * Upgrade to Babel 7


### Edge Cases

Think about unlikely, but possible things that might happen and how your application will handle them.

#### Examples

* User pressed back. Navigates to another tab, logs out, pressed forward again.
* User double clicks the Buy Now button 10 times after 2 seconds.
* 10x more people visit the site in the middle of the night.

Anything that can go wrong will go wrong. You should plan for it.

### Business needs

Think about real-world things that a business, customer or team might ask for. Can you handle changes to those sorts of things easily?

#### Examples

* a variable name must be updated everywhere its used on the frontend.
    * riders now called users
* Want to keep a user logged in for 7 days instead of 24 hours.
* Database getting way to big and needs to be split into 2 new tables.
    * Do we make a new database and get it over with.
    * Just use a new table in same DB.
    * Would a new service wrapping the big DB table make the most sense?
* Yearly marketing campaign has a web service backing it up, and the campaing changes its name from JS Party 2018 to JPParty so name should change in code.
* Business wants to capture user preferences on the iOS app.
    * Easy to add an endpoint?
* Going to Europe and GCRP :(

**TL;DR** *What would happen if every variable had to be removed, added, or renamed? If the data needs to changed in some way, will it be hard or easy?*

This should help you start thinking about composition, duck typing, inheritance, interfaces, etc.

### Expected errors and unexpected issues

*Think about what would happen if an internal or external service went down. How would the application handle it?*

#### Examples

* Some external API the application uses goes down.
* The user goes offline while trying to send a message. part of it was cut off on the server.
    * Do we retry?
    * How many times?
    * When do we start retrying?

### Conclusion

Use something like [GRASP](https://en.wikipedia.org/wiki/GRASP_(object-oriented_design) "General Responsibility Assignment Software Patterns") to decide where a method or functionality for your app should go.

*Whose responsibility is it?*

### Summary

Consider every layer of the application. The 5 layers are listed below. They are the data persistence layer, the business logic, or domain, layer, the application layer and the presentation layer. 

A lot of the time the business logic layer and application layer are together in the application. In MVC, the presenter layer is the represented by the models, connection the business logic layer and UI layer.

#### Data access layer (persistence layer)

Logging, networking, data persistence and other services required to support the business logic layer.

##### Responsibilities

* Logging
* Networking
* Data persistence
* // @todo - More?

#### Business logic layer (BLL, domain layer)

Encoding real-world business rules that determine how data can be created, stored, accessed and changed. Doesn't rely on any particular technology like Sequelize or React. Uses business models that product and dev are both familiar with.

##### Responsibilities

* Handle real-world business rules.
* Technology-insensitive so a company can change but rules are reusable.
* // @todo - More?

#### Application layer (service layer or GRASP controller layer)

This layer will handle the business logic layer talking with the client. It sits closest to the user outside of presentation.

##### Responsibilities

* Communication between UI and BLL.
* // @todo - More?

#### Presentation layer (view layer, DOM layer, UI layer)

Handles the UI, user interactions on the client side mostly (unless its *Isomorphic*)

##### Responsibilities

* User interactions
* API between user and application
* // @todo - More?

**TL;DR**: *Would it be easy to add/remove/modify/swap this part?* The answer should be as close to **YES** for all of them as possible. Create API between your classes and models also between the different layers of the application.

### Additional Resources

#### [12-factor app](https://12factor.net/)

A methodology for building software as a service. There are twelve points on the checklist:

1. **Codebase**
    One codebase tracked in revision control, many deploys.
2. **Dependencies**
    Explicitly declare and isolate dependencies.
3. **Config**
    Store config in the environment
4. **Backing services**
    Treat backing services as attached resources
5. **Build, release, run**
    Strictly separate build and run stages
6. **Processes**
    Execute the app as one or more stateless processes
7. **Port binding**
    Export services via port binding
8. **Concurrency**
    Scale out via the process model
9. **Disposability**
    Maximize robustness with fast startup and graceful shutdown
10. **Dev/prod parity**
    Keep development, staging, and production as similar as possible
11. **Logs**
    Treat logs as event streams
12. **Admin processes**
    Run admin/management tasks as one-off processes
    
#### [Practical Object Oriented Design in Ruby (pdf)](https://github.com/mattswann/wdi_resources/blob/master/ebooks/Ruby/Practical%20Object-Oriented%20Design%20in%20Ruby%20(POODR).pdf)

A great resource for refreshing your knowledge on best practices when writing object-oriented code.

##### Topics

* Designing classes and methods with a **Single Responsibility**
* Managing **Dependencies**
* Creating Flexible **Interfaces**
* Reducing costs with **Duck Typing**
* Acquiring Behavior through **Inheritance*
* Sharing behavior with **modules**
* Combining objects with **composition**
* Designing cost effective **tests**

#### [Functional Reactive website](http://reactivex.io/)

Along with this [Javascript specific resource](https://www.learnrxjs.io/), great place to learn about best practices for writing functional (reactive) code and applications. Functional reactive programming makes it easy to make pure functions, or functions with minimal side effects. If you put in an input it will be the same output no matter the times you run it.

Below in topics are the basic methods to iterate on a collection and that can be combined to create powerful functionality.

##### Contents

**Javascript Functions**

* `map()` - Iterate over an iterable (e.g. array) and provide a function to apply to each item and return a new projection as the output.

* `filter()` - Iterate over an iterable (e.g. array) and run a function and return an output that is a subset of the original. Examines one value in isolation.

* `reduce()` - Iterates over an iterable (e.g. array) and executes a reducer on each member, returning one output value. Can use an object as the return value to project an object from an array, get a sum, etc. Can examine values in a set. (e.g. *What's the smallest value in this array*

* `concat()` - Merges two or more iterables into one array with all indexes.

**Functional Reactive Functions**

* `concatAll()` - Iterates over an iterable of iterables (e.g. an array of arrays) and returns a flat array with all the values combined. Similar to `concat()` but you can chain onto the results with `map()` and `filter()`.

* `concatMap()` - Combines `concatAll()` and `map()`. Iterates over an array of arrays and applies the `map()` function to each item then combines the nested arrays and returns a flat array. The function passed to `concatMap()` will be run on each item in the root array. It **MUST** return an iterable as its output so the flattening works after.

* `zip()` - Merges two arrays into an array of arrays with the first item coming from the array at argument 1 and the second item coming from array at argument 2. Returns an array where length === minOf(array1.length, array2.length)

##### Topics

* Converting arrays to trees (objects)
* Converting arrays to deeper trees
* Observables - Observables:Subscriptions::Events:Handlers - Pushes to observer (like event). Arrays traversal is synchronous and completes. Event traversal is async and never completes. Observable let's it complete. Difference between array and observable is the direction in which the data moves. An observable pushes and an array pulls.