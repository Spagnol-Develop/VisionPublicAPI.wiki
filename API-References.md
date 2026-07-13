# Data Transfer Objects (DTOs) Reference

This page provides the schema definitions for the Data Transfer Objects (DTOs) returned by the Spagnol api services. The models are split between Real-Time and Historical data scopes.

---

## 1. Real-Time Data DTOs

### `LiveSnapshot`
* **Mapped REST Endpoint:** `GET /v1/realtime/snapshot`
* **SDK Method:** `IRealTimeService.GetSnapshotAsync`
Returned by `IRealTimeService.GetSnapshotAsync`. Represents the latest market or telemetry state for a specific asset or sensor.

#### Request body
```json
[
    {
        // Serial number of the device to request
        "serialNumber": 0,
        // Value to specify the widget category to request(1: element, 2: control)
        "category": 1,
        // Value to specify the widget type to request (see ControlTypesEnum for valid numbers)
        "controlType": 0,
        // Element identifier, this field is mandatory when category is set to 1
        "elementNumber": 0
    },
    {
        // Serial number of the device to request
        "serialNumber": 0,
        // Value to specify the widget category to request(1: element, 2: control)
        "category": 2,
        // Value to specify the widget type to request (see ControlTypesEnum for valid numbers)
        "controlType": 0,
    }
]
```

```json
{
  
}
```

## 2. Historical Data DTOs

