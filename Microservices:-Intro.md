# Microservices
This repo contains some simplistic services which comprise isolated components of a mythical e-commerce platform.

## The Monolith
For many years we've built web applications on a three-ish tier architecture (front-end, API-/middle-tier, back-end/storage) and we've done this with great success. If it is working for you, keep it that way.  However, here are some common issues you can run into with The Monolith:
* Deployments impact parts of the application I am not changing
* Your "stack" is relatively inflexible, preventing the use of the best tool/platform
* You cannot independently scale individual parts of your application
* Re-use of services (if you can) leads to hesitance to change
* The following things are more difficult: automation, testing, maintenance, and so on ...

Consider the following:

![The Monolith](https://github.com/JAgostoni/pghdotnet-containers/blob/master/content/monolith.png)

You have a user, that user has a need (for a new USB charger) so you build a website. Of course, you want to do the right thing so you build an API layer to serve up search results and product details. Then, you need a back-end database, normalized of course, to house the product information.

Next, you need a content author to manage the production information so you stand-up an admin site, with some API methods) to manage product data in that database. Then, your user wants to check out so you add pages and APIs and tables and so on.

So what's the problem? Nothing, if you are having a problem.  But...
* What if the needs of the content author changes at a different pace than that of serving up search results?  
* What if use a relational database platform is exactly what the content author needs but is not very good at serving up search results to thousands of users?
* What if a change to the CMS or shopping cart features impact performance of searching or even cause an outage?

Plenty of ways to resolve the issues above but they all boil down to isolation/scale boundaries (or service boundaries or volatility boundaries, etc.).

## The Microservices Way
There are plenty of [articles](https://en.wikipedia.org/wiki/Microservices), books, papers and talks on the benefits of microservices but in a practical sense they are:

* Smaller. But they don't have to be tiny.
* Container fewer (many times 1) responsibilities
* Have a small number of dependencies (again, sometimes just one)
* Communicate _indirectly_ with other services
* Are tested, deployed and scaled automatically
* Resilient. Embrace faults and failures and self-heal.

Consider...

![Microservices](https://github.com/JAgostoni/pghdotnet-containers/blob/master/content/microservices.png)

In the above diagram, boundaries have been drawn around functionally similar parts of the application and storage services are now whole contained within those boundaries and ARE NOT SHARED with other services. This may or may not represent the final number of services but simply indicates how the different services must be isolated from each other.

With such a design, services are now specialized to their need (using Azure Search for searching, Redis for high-speed retrieval of read-only product data, etc.) and can scale according to very specific needs of the users. For example, the relational database managing content for the content authors cannot scale as easily as a Redis database can.  Lastly, note that changes are propagated across the boundaries, in this case, using queues to isolate outages between service layers.
