# SDK Integration Guide (`Spagnol.Api.Sdk`)

This page provides a detailed guide on how to install, configure, and utilize the official **`Spagnol.Api.Sdk`** NuGet package to interact with both Real-Time and Historical data services.

---

## 1. Client Initialization & Configuration

To interact with the API, you must first initialize the `SpagnolClient` using a configuration object. The SDK automatically manages base URLs and environment routing internally based on your credentials.

Here is how to set up the configuration and instantiate the client:

```csharp
using Spagnol.Api.Sdk;
using Spagnol.Api.Sdk.Configuration;

// 1. Create the configuration object
var clientConfiguration = new SpagnolApiClientConfiguration("DEMO_API_KEY", true);

// 2. Instantiate the central client
var client = new SpagnolClient(clientConfiguration);
```

## 2. Real time service 

The Real-Time service is optimized for low-latency data fetching. To access these features, request the RealTimeService instance from your initialized client.
Requesting the Service
C#
```csharp
// Retrieve the Real-Time service mapper from the client
RealTimeService realTimeService = client.CreateRealTimeDataService();
```

### Available Methods in IRealTimeService

Every request made through this service counts toward your 200 requests per minute rate limit.

- Task<ResultDTO<List<BaseWidgetDataDTO>>> GetDataAsync(RealTimeDataRequest request)

Fetches the most recent data for the specified widget list.

```json
[
    {
        "serialNumber": 0,
        "category": 1,
        "controlType": 0,
        "elementNumber": 0
    },
    {
        "serialNumber": 0,
        "category": 2,
        "controlType": 0,
    }
]
```
    Returns: LiveSnapshot object list of the requested widgets