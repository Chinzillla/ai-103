# Key Deployment Details

After you deploy a model, you need these three key details to work with an application code:

Endpoint URL - The API endpoint where your application sends requests. Microsoft Foundry supports project endpoints for Foundry-specific functionality, and OpenAI v1 endpoints for broad compatibility with OpenAI model APIs

Authentication Key - The secret key or token your application presents to authenticate requests. Alternatively, you can use Microsoft Entra ID authentication and have your application present an authentication token based on is identity. Entra ID authentication is recommended for production scenarios.

Deployment name - The name you specified during deployment, used in the model parameter of API requests to route to your specific deployment.

### Note

The Microsoft Foundry portal provides SDKs and REST API documentation for various programming languages, along with code samples showing request formatting, authentication, and response handling.