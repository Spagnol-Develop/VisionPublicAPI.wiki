# Data Transfer Objects (DTOs) Reference

This page provides the schema definitions for the Data Transfer Objects (DTOs) returned by the Spagnol api services. The models are split between Real-Time and Historical data scopes.

---

## 1. Real-Time Data DTOs

### `Real time`
* **Mapped REST Endpoint:** `POST /v1/realtime/`
* **SDK Method:** `RealTimeService.GetDataAsync`
Returned by `RealTimeService.GetDataAsync`. Represents the latest telemetry state for a specific sensor.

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
#### Element response polymorphism mapping
| controlType | WidgetElementTypesDTO | Notes |
| :--- | :--- | :--- |
| 0 | Unknown | This value can be found in responses when the request controlType does not exist. |
| 1 | IrrigationProgram |  |
| 2 | IrrigationValve |  |
| 3 | DosingUnit |  |
| 4 | IrrigationLine |  |
| 5 | WeatherStation |  |
| 6 | ClimateZone |  |
| 7 | Vent |  |
| 8 | Fan |  |
| 9 | Screen |  |
| 10 | Cooling |  |
| 11 | ClimateBox |  |

#### Control response polymorphism mapping
| controlType | WidgetControlTypesDTO| Notes |
| :--- | :--- | :--- |
| 0 | Unknown | This value can be found in responses when the request controlType does not exist. |
| 1 | IrrigationProgram |  |

The API evaluates the controlType integer and returns a specific object schema.

#### Element polymorphic response DTOs
Variant 0(Unknown)
```json
{
  
}
```

## 2. Historical Data DTOs

