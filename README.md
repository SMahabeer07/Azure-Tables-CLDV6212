# Azure-Tables-CLDV6212

## Resources:
- [Table storage overview](https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview)
- [Table storage documentation](https://learn.microsoft.com/en-us/azure/storage/tables/)

Now that we have taken a look at Event Hubs and Blob Storage our next steps are going to be queues and table storage. For today's lecture we are going to focus on tables. Thus far you have used SSMS and MySQL workbench for databases/storage. These are SQL or relational databases with a strictly enforced schema that is computationally expensive, is expensive to deploy and maintain as well as difficult to plan and code up especially as the database becomes larger. The remedy you would have been taught for this would have been MongoDB which is a NoSQL database. These databases are cheaper and easier to manage. They are document based (JSON documents) and have object ID's instead of primary and foreign keys which makes maintenance simpler. Adding data, sub documents etc. is also easier incentivizing the use of NoSQL DB's.

If you have structured data that requires strictly enforced relationships choose SQL. If you have unstructured data that does not need strictly enforced relationships use NoSQL as you get a flexible schema that ensures you can work at a faster pace. Think tables with relationships vs documents with hierarchy.

Then you get Azure Tables which is also NoSQL but does not work with hierarchical JSON documents like Mongo. Instead it works with Key Value pairs storing flat entities (rows) with properties (columns). Azure Tables are even cheaper and easy to scale up to cater for terabytes of data while having no relationships, joins or documents. Data is accessed via composite keys meaning Partition Key + Row Key.

Tables offer the simple, schemaless design making it easy to adapt as your database evolves. 

## Points to note:
- Azure Tables look like a SQL table visually, they do not enforce a schema across rows. Row 1 can have 5 columns, and Row 2 can have 20 completely different columns. They are grouped physically by PartitionKey for lightning-fast retrieval, but you cannot perform JOINs between tables.
- Use it for massive amounts of semi-structured or tabular data. Think IoT sensor logs, user session data, or product catalogs where you need fast lookups by a known key, but don't need complex querying. Leave it out if you have deeply nested (hierarchical data) or binary data like images (use blob storage).
- Crucial limitation: Queries are only lightning-fast if you include the PartitionKey and RowKey in your filter. If you query on any other property (e.g., WHERE Timestamp > X or WHERE UserName = 'Jorryn') without specifying the PartitionKey, Azure performs a full table scan across all partitions. This is incredibly slow, throttles your performance, and racks up costs quickly. Always design your PartitionKey based on your most common lookup pattern!

## How to set up Storage:

1. Log in to your Azure portal and find the storage account we created when we did Blob Storage.
   <img width="1862" height="881" alt="image" src="https://github.com/user-attachments/assets/82f12d6f-c2d5-472f-acce-9f0baf0ec8b8" />
   
2. Go to Data Storage and select Tables:
   <img width="1862" height="882" alt="image" src="https://github.com/user-attachments/assets/055cecab-6b57-4dc0-84ee-25e3b0b971d6" />

3. Add a table and give it a name:
   <img width="1865" height="882" alt="image" src="https://github.com/user-attachments/assets/10f1ce4d-a266-4886-898c-7d8faf704e14" />

   <img width="902" height="882" alt="image" src="https://github.com/user-attachments/assets/f9290c03-d166-473c-93ad-32a192903c1e" />

   <img width="1862" height="880" alt="image" src="https://github.com/user-attachments/assets/0ac9aac9-28d1-4519-bf60-d4df7e1c2683" />

4. Next come to your storage browser and select the following:
   <img width="1862" height="886" alt="image" src="https://github.com/user-attachments/assets/cdf60a41-c825-45e7-8b59-e05b20e874f8" />

5. Go to your table and add entity:
   <img width="1865" height="885" alt="image" src="https://github.com/user-attachments/assets/62d226bc-ec9a-42fd-ae19-f7237cd7dfff" />

   <img width="1861" height="885" alt="image" src="https://github.com/user-attachments/assets/0c8a89a0-39d1-4b67-8435-dc5173987dda" />

   <img width="1862" height="886" alt="image" src="https://github.com/user-attachments/assets/87221562-6954-404a-a126-ad67e891caee" />

## Creating a function app

There are two ways to do this. One way is to do it on the portal and the other is to do it on Visual Studio (local development) like we did with Blob Storage. It is preferable to do it locally to conserve your credits for the POE.

## Here are the steps for both:

### Azure Portal
1. In the Azure Portal, create a new Function App resource.

2. Once created, go to the Function App and click Functions → Create.

3. Choose HTTP trigger as the template.

4. Set the Authorization level to Function (or Anonymous for testing).

5. Name your function, e.g., GetProducts.

6. Replace the default code with the query logic (see Step 3 below).

7. Add the Table Storage input binding in the function.json or via the portal's Integration tab.

8. Save and test using the Test/Run feature.

### Local

1. Install the Azure Functions extension in VS Code.

2. Create a new Functions project (Azure Functions: Create New Project).

3. Choose HTTP trigger and select your language (C#, Python, JavaScript, etc.).

   <img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/2c00e5a2-8f48-4e84-8152-0435335a876e" />


5. Add the Azure Tables extension package:

6. C#: dotnet add package Microsoft.Azure.WebJobs.Extensions.Tables

7. Write the function code (see Step 3).

8. Add the Table Storage connection string to local.settings.json. This is where you configure your connection string:
   ````
   {
    "IsEncrypted": false,
    "Values": {
    "AzureWebJobsStorage": "DefaultEndpointsProtocol=https;AccountName=YOUR_STORAGE_ACCOUNT;AccountKey=YOUR_KEY;EndpointSuffix=core.windows.net",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated"
   }
   }
   ````
9. Here is what you are downloading via the NuGet PM:
   ````
   dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Tables
   dotnet add package Azure.Data.Tables
   ````
10. Here is the code:
   ````
   using Azure.Data.Tables;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;
using System.Collections.Generic;
using System.Net;
using System.Text.Json;
using System.Threading.Tasks;

namespace AzureTableFunction
{
    public class GetProducts
    {
        private readonly ILogger _logger;

        public GetProducts(ILoggerFactory loggerFactory)
        {
            _logger = loggerFactory.CreateLogger<GetProducts>();
        }

        [Function("GetProducts")]
        public async Task<HttpResponseData> Run(
            [HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req,
            [TableInput("Products", Connection = "AzureWebJobsStorage")] TableClient tableClient)
        {
            _logger.LogInformation("C# HTTP trigger function processed a request.");

            // 1. Parse query string for optional filter (e.g., ?partition=Electronics)
            var queryParams = System.Web.HttpUtility.ParseQueryString(req.Url.Query);
            string partitionFilter = queryParams.Get("partition");

            // 2. Build the query (use QueryAsync so it can be awaited with await foreach)
            AsyncPageable<TableEntity> queryResults;
            if (!string.IsNullOrEmpty(partitionFilter))
            {
                // Escape single quotes to avoid breaking/injecting the OData filter
                string safeFilter = partitionFilter.Replace("'", "''");
                queryResults = tableClient.QueryAsync<TableEntity>(
                    filter: $"PartitionKey eq '{safeFilter}'"
                );
            }
            else
            {
                queryResults = tableClient.QueryAsync<TableEntity>();
            }

            // 3. Materialize results into a clean list of dictionaries (for JSON)
            var results = new List<Dictionary<string, object>>();
            await foreach (var entity in queryResults)
            {
                var dict = new Dictionary<string, object>
                {
                    ["PartitionKey"] = entity.PartitionKey,
                    ["RowKey"] = entity.RowKey,
                    ["Timestamp"] = entity.Timestamp?.UtcDateTime.ToString("o") // ISO 8601
                };

                // Add all custom properties (skip system properties)
                foreach (var prop in entity.Keys)
                {
                    if (prop != "PartitionKey" && prop != "RowKey" &&
                        prop != "Timestamp" && prop != "odata.etag")
                    {
                        dict[prop] = entity[prop];
                    }
                }

                results.Add(dict);
            }

            // 4. Return as JSON
            var response = req.CreateResponse(HttpStatusCode.OK);
            response.Headers.Add("Content-Type", "application/json; charset=utf-8");
            await response.WriteStringAsync(JsonSerializer.Serialize(results));
            return response;
        }
    }
}
   ````

## Testing with Postman:
- [GET] http://localhost:7071/api/GetProducts

- To get all: http://localhost:7071/api/GetProducts?code={YOUR_FUNCTION_KEY}
- Filtering: http://localhost:7071/api/GetProducts?code={YOUR_FUNCTION_KEY}&partition=Electronics

## Deply to Azure (if you want):
- In VS Code, right-click the project and select Deploy to Function App (or use the Azure CLI).

- Once deployed, go to the Azure Portal → your Function App → GetProducts → Get Function URL.

- Copy that URL (it includes the live function key) and paste it into Postman.

- Append &partition=Electronics to test the filter in the cloud.

## Best practice:
This is good practice for production code

Actually make a class:
````
public class ProductEntity : ITableEntity
{
    public string PartitionKey { get; set; }
    public string RowKey { get; set; }
    public DateTimeOffset? Timestamp { get; set; }
    public ETag ETag { get; set; }
    public string Name { get; set; }
    public double Price { get; set; }
    public bool InStock { get; set; }
}
````

Query like this:
````
var queryResults = tableClient.Query<ProductEntity>(filter: $"PartitionKey eq 'Electronics'");
var results = queryResults.ToList(); // Strongly typed!
````
