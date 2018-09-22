In this lab, you will review and run the different service components of a mythical shopping site. Microservices will handle adding new products and serving up high-scale/high-speed search results as well as product details.  Experiment on your own to implement other services.

The implementation is similar to this diagram:
![Fake App Design](https://github.com/JAgostoni/pghdotnet-containers/blob/master/content/fake-app-design.png)

## Setup
Assuming you have run through the [Local Setup](https://github.com/JAgostoni/pghdotnet-containers/wiki/Local-Setup), start by ensuring you have cloned this repository:

`git clone https://github.com/JAgostoni/pghdotnet-containers.git`

You'll find several projects in folders, this lab starts in the publisher-api folder so open a command prompt / shell to that location as well as your favorite code editor.

## Publisher API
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
   1. Open the Active MQ admin panel, select topics `http://localhost:8161/admin/topics.jsp`
   2. Confirm that a new topic exists called VirtualTopic.product-updates
   3. As this is not a durable topic or queue, without any consumers messages posted will be acknowledged and discarded