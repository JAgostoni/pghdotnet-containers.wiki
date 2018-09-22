In this lab, you will review and run the different service components of a mythical shopping site. Microservices will handle adding new products and serving up high-scale/high-speed search results as well as product details.  Experiment on your own to implement other services.

The implementation is similar to this diagram:
![Fake App Design](https://github.com/JAgostoni/pghdotnet-containers/blob/master/content/fake-app-design.png)

## Setup
Assuming you have run through the [Local Setup](https://github.com/JAgostoni/pghdotnet-containers/wiki/Local-Setup), start by ensuring you have cloned this repository:

`git clone https://github.com/JAgostoni/pghdotnet-containers.git`

You'll find several projects in folders, this lab starts in the publisher-api folder so open a command prompt / shell to that location as well as your favorite code editor.

## I. Publisher API
This API simulates what would be needed for a content publisher to add or update products in the product catalog.
1. **Inspect at the Controllers\ProductsController.cs class**
   1. Note that this controller contains only one method. In a future implementation it may contain just a handful.
   2. The POST method would both save the product to the database (not show) as well as post updates to our queue
2. **Inspect the NewProductQueue.cs file**
   1. Notice how the class is looking for configuration information in an Environment variable.  This is how we will inject configuration details later
   2. This client creates a Topic (Virtual Topic to be specific) allowing more than one subscriber to get product updates
3. **Prereq Check**
   1. Make sure Active MQ is [setup and running locally](https://github.com/JAgostoni/pghdotnet-containers/tree/master/amq)
4. **Test the service**
   1. Restore dependencies: `dotnet restore`
   2. Build then run a local instance: `dotnet run`
   3. Using an API test app (like Postman) post the sample product to the API
      1. URL: http://localhost:5000/api/products
      2. Content-Type: application/json
      3. Body: `{ "Slug": "test-product", "Name": "TestProduct", "Description": "Test Description" }`
5. **Verify the results**
   1. Open the Active MQ admin panel, select topics [http://localhost:8161/admin/topics.jsp](http://localhost:8161/admin/topics.jsp)
   2. Confirm that a new topic exists called `VirtualTopic.product-updates`
   3. As this is not a durable topic or queue, without any consumers messages posted will be acknowledged and discarded

## II. Products Receiver
This console application subscribes to the product-updates topic created above and ensure that product exists in a Redis in-memory database. Open your favorite editor and command prompt / shell to the products-receiver folder.

1. **Inspect the Program.cs class**
   1. Similar to the publisher API, this class is looking for configuration information in Environment variables to be injected later.
   2. This code is simpler than it looks: 
      1. It creates a listener against the product-updates topic 
      2. For each message received, it updates that product, using the slug as a key, in Redis
3. **Prereq Check**
   1. Make sure Active MQ is [setup and running locally](https://github.com/JAgostoni/pghdotnet-containers/tree/master/amq)
   2. Make sure the Redis database [service is running](https://github.com/JAgostoni/pghdotnet-containers/tree/master/redis)
4. **Test the receiver**
   1. Restore dependencies: `dotnet restore`
   2. Build then run a local instance: `dotnet run`
   3. Using an API test app (like Postman) post the sample product to the publisher API
      1. Ensure the API is running
      2. URL: http://localhost:5000/api/products
      3. Content-Type: application/json
      4. Body: `{ "Slug": "test-product", "Name": "TestProduct", "Description": "Test Description" }`
5. **Verify the results**
   1. Open the Active MQ admin panel, select queues [http://localhost:8161/admin/queues.jsp](http://localhost:8161/admin/queues.jsp)
   2. Confirm that a new queue exists called `Consumer.product-receiver.VirtualTopic.product-updates`
   3. Now that the queue exists, any future messages published will be brokered to this queue and stored until the products receiver pick it up
   4. Open the redis CLI: `docker exec -it netug-redis redis-cli`
   5. Retrieve the product `get test-product`
   6. You should see the JSON representation of the product returned

## III. Publisher API
This API simulates what might be required to serve high-speed search results and products detail pages. Open your favorite editor and command prompt / shell to the portal-api folder.
1. **Inspect at the Controllers\ProductController.cs class**!
   1. Note that this controller contains only TWO methods. One for searching and one for getting the details.  No updates
   2. As in the previous examples, environment variables are used to inject configuration details.
   3. The Find method does a sub-string search against the Redis key. In a real environment, this would most likely be serviced by a search service or appliance (Azure Search, Elastisearch, Solr, etc.)
   4. The Get method simply returns the JSON content from the Redis database
3. **Prereq Check**
   1. Make sure the Redis database [service is running](https://github.com/JAgostoni/pghdotnet-containers/tree/master/redis)
   2. If you have restarted the Redis container after finishing the previous demos it will be empty. You will need to re-run the previous demo(s) to get sample data
4. **Test the service**
   1. Restore dependencies: `dotnet restore`
   2. Build then run a local instance: `dotnet run`
   3. Using an API test app (like Postman) find the test product
      1. URL: http://localhost:5000/api/product/find/test
      2. One or more JSON objects should be return for any matching products
