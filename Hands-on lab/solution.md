# Solution Architecture

Below is a high-level architecture diagram of the solution you implement in this hands-on lab. Review it carefully so that you understand how the individual components fit together as you build them.

![This solution diagram includes a high-level overview of the architecture implemented within this hands-on lab.](media/architecture-diagram.png "Solution architecture diagram")

> **Note:** The solution provided is only one of many possible, viable approaches.

The solution begins with setting up Azure Catalyst (formerly Azure Migrate) as the central assessment and migration hub for Parts Unlimited's e-commerce website. Parts Unlimited reviews their website and confirms that it is compatible with Azure App Service. As a next step, they create an Azure App Service web app and deploy their application package to it. Following the success of moving the web application, Parts Unlimited uses Azure Database Migration Service to move both the schema and the data of their database to a fully managed Azure SQL Database.

Next, Parts Unlimited sets up a private GitHub repository and pushes their codebase to GitHub. They add a deployment slot to provide a staging environment where new functionality can be tested before it is released to production. For CI/CD, they use GitHub Actions and workflows.

Finally, Parts Unlimited decides to decouple its order processing system and move to an event-driven serverless compute platform. Following a [web-queue-worker architecture](https://learn.microsoft.com/azure/architecture/guide/architecture-styles/web-queue-worker), they build an Azure Function and use an Azure Storage queue to process orders and create invoices asynchronously. When new orders come in, the web front end adds jobs to the queue, and Azure Functions consumes them. The Function App scales independently based on the number of jobs in the queue, helping Parts Unlimited elastically handle a variable number of orders.
