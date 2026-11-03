# DataStream REST API Documentation

Welcome to the **Spagnol REST API** wiki. This service provides seamless access to both high-frequency real-time data feeds and comprehensive deep-history archives. Whether you are building live dashboards or training machine learning models our API offers reliable and structured data access.

---

## 1. Architectural Overview & Recommended SDK

The Spagnol API is built on standard REST principles, enforcing secure HTTPS communication and returning standard JSON-encoded responses. 

### 💡 Recommended Integration Method
Instead of manually configuring endpoints and managing base URLs, **it is highly recommended to use our official SDK**. The SDK automatically handles gateway routing, environment abstraction, authentication headers, and transient error retries.

* **SDK Package Name:** `Spagnol.Api.Sdk`
* **Distribution Platform:** Available for download via [NuGet](https://www.nuget.org/)
* **Installation Command:** `dotnet add package Spagnol.Api.Sdk`

### Manual REST Protocol (Alternative)
* **Protocol:** HTTPS only
* **Authentication:** API Key via HTTP Header (`Authorization`)
* **Data Format:** JSON (`application/json`)

---

## 2. API Categories & Rate Limits

To ensure optimal performance and resource allocation across our infrastructure, the API is divided into two distinct functional categories, each governed by its own rate-limiting policy.

### 2.1 Real-Time Data APIs (`realTime`)
These endpoints are optimized for low latency and high throughput, delivering the latest data snapshots with sub-second propagation delays.
* **Rate Limit:** **200 requests per minute** per API key.
* **Use Case:** Live telemetry, operational dashboards, automated trading triggers, and real-time alerts.

### 2.2 Historical Data APIs (`historical`)
These endpoints query massive distributed cold-storage archives, allowing users to pull aggregated or tick-by-tick data.
* **Rate Limit:** **200 requests per day** per API key.
* **Use Case:** Backtesting algorithms, trend analysis, weekly reporting, and academic research.

> ⚠️ **Important Note on Rate Limiting:** Exceeding these thresholds will result in an HTTP `429 Too Many Requests` error. Rate limit headers (e.g., `X-RateLimit-Limit`, `X-RateLimit-Remaining`) are included in every HTTP response to help your application dynamically throttle its request volume.

---

## 3. Endpoints Reference

*Note: Base URLs are omitted for security and environment abstraction. If you are not using the `Spagnol.Api.Sdk` NuGet package, please prepend your environment gateway address provided in your developer console.*

### 3.1 Real-Time Endpoints

#### `POST /real-time`
Retrieves the most recent data point for a specified identifier.

* **Request body:**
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
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": [
        {
            "controlType": 1,
            "isAutomatic": true,
            "anyProgramInProgress": true,
            "anyProgWaiting": true,
            "isInManualMode": true,
            "category": 1,
            "readResult": 0,
            "serialNumber": 1
        },
        {
            "controlType": 1,
            "state": 0,
            "stateText": "StateText_VALUE",
            "isRunningIconVisible": true,
            "isWaitIconVisible": true,
            "isManualIconVisible": true,
            "isAutomaticIconVisible": true,
            "isSuspendedIconVisible": true,
            "progression": {
                "value": 1,
                "mu": "MU_VALUE",
                "textValue": "TextValue_VALUE"
            },
            "isTimeCommandActive": true,
            "isTimerCommandActive": true,
            "isTemperatureHumidityActive": true,
            "isAntiFreezeCommandActive": true,
            "isWeightCommandActive": true,
            "isSubstrateSensorCommandActive": true,
            "isTankFillCommandActive": true,
            "isRadiationAccumulationCommandActive": true,
            "category": 2,
            "elementNumber": 1,
            "title": "Title_VALUE",
            "anyPriorityNotification": true,
            "anyAlarmNotification": true,
            "anyNormalNotification": true,
            "isManual": true,
            "readResult": 0,
            "serialNumber": 1
        }
    ],
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

---

### 3.2 Historical Endpoints

#### `GET /historical/{serialNumber}/irrigation-program/list`
Fetches historical records bounded by a strict time range.

* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "Duration": "m",
            "Quantity": "m³",
            "QuantityPerPlant": "ml/plant",
            "QuantityPerArea": "lt/m²",
            "ProgrammedEC": "mS",
            "CalculatedEC": "mS",
            "AverageEC": "mS",
            "ProgrammedPH": "pH",
            "CalculatedPH": "pH",
            "AveragePH": "pH",
            "Fertilizer1": "lt",
            "Fertilizer2": "lt",
            "Fertilizer3": "lt",
            "Fertilizer4": "lt",
            "Fertilizer5": "lt",
            "Fertilizer6": "lt",
            "Fertilizer7": "lt",
            "Fertilizer8": "lt",
            "Acid1": "lt",
            "Acid2": "lt",
            "DailyRadiationCumulation": "J/cm²"
        },
        "data": [
            {
                "startDateTime": "2000-01-01T00:00:00",
                "endDateTime": "2000-01-01T00:00:01",
                "number": 1,
                "name": "Program name",
                "duration": 0.0,
                "quantity": 0.0,
                "quantityPerPlant": 0,
                "quantityPerArea": 0.0,
                "programmedEC": 0.0,
                "calculatedEC": 0.0,
                "averageEC": 0.0,
                "programmedPH": 0.0,
                "calculatedPH": 0.0,
                "averagePH": 0.0,
                "fertilizer1": 0.0,
                "fertilizer2": 0,
                "fertilizer3": 0.0,
                "fertilizer4": 0.0,
                "fertilizer5": 0,
                "fertilizer6": 0,
                "fertilizer7": 0,
                "fertilizer8": 0,
                "acid1": 0,
                "acid2": 0,
                "dailyRadiationCumulation": 0
            }
        ]
    }
    ```

#### `GET /historical/{serialNumber}/irrigation-program/summary`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "TotalDuration": "m",
            "TotalQuantity": "m³",
            "TotalQuantityPerPlant": "ml/plant",
            "TotalQuantityPerArea": "lt/m²",
            "AverageProgrammedEC": "mS",
            "AverageCalculatedEC": "mS",
            "AverageMeasuredEC": "mS",
            "AverageProgrammedPH": "pH",
            "AverageCalculatedPH": "pH",
            "AverageMeasuredPH": "pH",
            "TotalFertilizer1": "lt",
            "TotalFertilizer2": "lt",
            "TotalFertilizer3": "lt",
            "TotalFertilizer4": "lt",
            "TotalFertilizer5": "lt",
            "TotalFertilizer6": "lt",
            "TotalFertilizer7": "lt",
            "TotalFertilizer8": "lt",
            "TotalAcid1": "lt",
            "TotalAcid2": "lt"
        },
        "data": [
            {
                "date": "2000-01-01T00:00:00",
                "programNumber": 1,
                "programName": "PROGRAM_NAME",
                "irrigatedCounter": 1,
                "totalDuration": 1.0,
                "totalQuantity": 1.0,
                "totalQuantityPerPlant": 1.0,
                "totalQuantityPerArea": 1.0,
                "averageProgrammedEC": 1.0,
                "averageCalculatedEC": 1.0,
                "averageMeasuredEC": 1.0,
                "averageProgrammedPH": 1.0,
                "averageCalculatedPH": 1.0,
                "averageMeasuredPH": 1.0,
                "totalFertilizer1": 1.0,
                "totalFertilizer2": 1.0,
                "totalFertilizer3": 1.0,
                "totalFertilizer4": 1.0,
                "totalFertilizer5": 1.0,
                "totalFertilizer6": 1.0,
                "totalFertilizer7": 1.0,
                "totalFertilizer8": 1.0,
                "totalAcid1": 0,
                "totalAcid2": 0
            }
        ]
    },
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

#### `GET /historical/{serialNumber}/weather-station/summary`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "RainQuantity": "mm",
            "GlobalRadiationComulation": "J/cm²",
            "MinimumTemperature": "°C",
            "MaximumTemperature": "°C",
            "Average24HourTemperature": "°C",
            "AverageDayTemperature": "°C",
            "AverageNightTemperature": "°C",
            "MinimumRelativeHumidity": "%",
            "MaximumRelativeHumidity": "%",
            "Average24HourRelativeHumidity": "%",
            "AverageDayRelativeHumidity": "%",
            "AverageNightRelativeHumidity": "%",
            "PARRadiationCumulation": "mol/m²"
        },
        "data": [
            {
                "date": "2000-01-01T00:00:00",
                "rainQuantity": 1.0,
                "globalRadiationComulation": 1.0,
                "minimumTemperature": 1.0,
                "maximumTemperature": 1.0,
                "average24HourTemperature": 1.0,
                "averageDayTemperature": 1.0,
                "averageNightTemperature": 1.0,
                "minimumRelativeHumidity": 1.0,
                "maximumRelativeHumidity": 1.0,
                "average24HourRelativeHumidity": 1.0,
                "averageDayRelativeHumidity": 1.0,
                "averageNightRelativeHumidity": 1.0,
                "parRadiationCumulation": 1.0
            }
        ]
    },
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

#### `GET /historical/{serialNumber}/climate-zone/summary`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "MaximumTemperature": "°C",
            "MinimumTemperature": "°C",
            "Average24HoursTemperature": "°C",
            "AverageNightTemperature": "°C",
            "AverageDayTemperature": "°C",
            "MaximumRelativeHumidity": "%",
            "MinimumRelativeHumidity": "%",
            "MaximumDeficitHumidity": "g/Kg",
            "MinimumDeficitHumidity": "g/Kg",
            "Average24HoursRelativeHumidity": "%",
            "AverageNightRelativeHumidity": "%",
            "AverageDayRelativeHumidity": "%"
        },
        "data": [
            {
                "date": "2025-01-01T00:00:00",
                "climateZoneNumber": 0,
                "maximumTemperature": 1.0,
                "minimumTemperature": 1.0,
                "average24HoursTemperature": 1.0,
                "averageDayTemperature": 1.0,
                "averageNightTemperature": 1.0,
                "maximumRelativeHumidity": 1.0,
                "minimumRelativeHumidity": 1.0,
                "average24HoursRelativeHumidity": 1.0,
                "averageDayRelativeHumidity": 1.0,
                "averageNightRelativeHumidity": 1.0,
                "maximumDeficitHumidity": 1.0,
                "minimumDeficitHumidity": 1.0,
                "globalRadiationCumulation": null,
                "parRadiationCumulation": null
            }
        ]
    },
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

#### `GET /historical/{serialNumber}/scale-station/list`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "TotalValveOpeningTime": "min",
            "IrrigationQuantity": "ft³",
            "RealDrainage": "%",
            "IrrigationQuantiyPerPlant": "lb",
            "WeightAtValveStartOpening": "lb",
            "WeightAtDrainageStartPhase": "lb"
        },
        "data": [
            {
                "requestDateTime": "2000-01-01T00:00:00",
                "startDateTime": "2000-01-01T00:00:00",
                "scaleStationNumber": 0,
                "totalValveOpeningTime": 1.0,
                "irrigationQuantity": 1.0,
                "realDrainage": 1.0,
                "irrigationQuantiyPerPlant": 1.0,
                "weightAtValveStartOpening": 1.0,
                "weightAtDrainageStartPhase": 1.0
            }
        ]
    },
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

#### `GET /historical/{serialNumber}/scale-station/summary`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "TotalValveOperingTime": "min",
            "TotalIrrigationQuantity": "ft³",
            "TotalIrrigationQuantityPerPlant": "lb"
        },
        "data": [
            {
                "date": "2000-01-01T00:00:00",
                "scaleStationNumber": 1,
                "irrigatedCounter": 1,
                "totalValveOperingTime": 1.0,
                "totalIrrigationQuantity": 1.0,
                "totalIrrigationQuantityPerPlant": 1.0
            }
        ]
    },
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

#### `GET /historical/{serialNumber}/irrigation-valve/list`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "DailyRadiationCumulation": "J/cm²",
            "Duration": "m",
            "Quantity": "ft³",
            "QuantityPerPlant": "fl.oz/plant",
            "QuantityPerArea": "gal/ft²",
            "AverageEC": "mS",
            "AveragePH": "pH"
        },
        "data": [
            {
                "startDateTime": "2025-01-02T00:00:11",
                "endDateTime": "2025-01-02T00:04:12",
                "valveNumber": 32,
                "valveName": "Nursery Rack 3",
                "programNumber": 43,
                "dailyRadiationCumulation": 0,
                "duration": 4.017000198364258,
                "quantity": 0,
                "quantityPerPlant": 0,
                "quantityPerArea": 0,
                "averageEC": 0,
                "averagePH": 0
            }
        ],
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```

#### `GET /historical/{serialNumber}/irrigation-valve/list`
* **Query Parameters:**
    * `serial_number` (int, required): The serial number of the device.
    * `start_date` (string, required): ISO 8601 start date.
    * `end_date` (string, required): ISO 8601 end date.
* **Success Response (200 OK):**
    ```json
    {
    "isValid": true,
    "value": {
        "columnsUnitOfMeasurements": {
            "TotalDuration": "m",
            "TotalQuantity": "ft³",
            "TotalQuantityPerPlant": "fl.oz/plant",
            "TotalQuantityPerArea": "gal/ft²",
            "AverageEC": "mS",
            "AveragePH": "pH"
        },
        "data": [
            {
                "date": "2000-01-01T00:00:00",
                "valve": 1,
                "valveName": "string",
                "irrigatedCounter": 0,
                "totalDuration": 1.0,
                "totalQuantity": 1.0,
                "totalQuantityPerPlant": 1.0,
                "totalQuantityPerArea": 1.0,
                "averageEC": 1.0,
                "averagePH": 1.0
            }
        ]
    },
    "infos": [],
    "warnings": [],
    "errors": []
    }
    ```


---

## 4. Error Handling

The API uses conventional HTTP response codes to indicate the success or failure of an API request.

| Code | Meaning | Description |
| :--- | :--- | :--- |
| `200` | OK | The request was successful. |
| `400` | Bad Request | Missing or invalid query parameters. |
| `401` | Unauthorized | Missing or invalid `Authorization` header. |
| `403` | Forbidden | Missing authorization or active service in requested device. |
| `429` | Too Many Requests | Rate limit exceeded (Check if `realTime` or `historical`). |
| `500` | Internal Error | An issue occurred on our servers. |

### 4.1 Real Time Service Response

The response returned by the real-time service contains the `readResult` field, which indicates the status of the operation. This field can take one of the following 7 values:

* `0`: **OK**
* `1`: **Device not online**
* `2`: **Invalid serial number**
* `3`: **Invalid control number**
* `4`: **Invalid element number**
* `5`: **Supervision service not ready**
* `6`: **API service not ready**

---

## 5. Best Practices & Optimization

1. **Leverage the SDK:** By using `Spagnol.Api.Sdk`, you benefit from built-in client-side caching algorithms that automatically protect your daily historical limit.
2. **Implement Local Caching:** For historical data, aggressively cache responses locally. Since historical data does not change, re-requesting it consumes your daily limit of 200 calls unnecessarily.
3. **Handle 429 Gracefully:** If bypassing the SDK, build exponential backoff logic into your client applications to catch `429` status codes.

---

## 6. License

This API service, along with the `Spagnol.Api.Sdk` NuGet package, is distributed under the **MIT License**. 

You are free to use, copy, modify, and distribute the software in commercial and non-commercial applications, provided that the original copyright notice and permission notice are included in all copies or substantial portions of the software. The service is provided "as is", without warranty of any kind.