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

#### Control polymorphic response DTOs
Variant 0(Unknown)
```json
{
    "ControlType":0,
    "Category":1,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 1(IrrigationProgram)
```json
{
    "ControlType":1,
    "IsAutomatic":false,
    "AnyProgramInProgress":false,
    "AnyProgWaiting":false,
    "IsInManualMode":false,
    "Category":1,
    "ReadResult":0,
    "SerialNumber":0
}
```

#### Element polymorphic response DTOs
Variant 0(Unknown)
```json
{
    "ControlType":0,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 1(IrrigationProgram)
```json
{
    "ControlType":1,
    "State":0,
    "StateText":null,
    "IsRunningIconVisible":false,
    "IsWaitIconVisible":false,
    "IsManualIconVisible":false,
    "IsAutomaticIconVisible":false,
    "IsSuspendedIconVisible":false,
    "Progression":null,
    "IsTimeCommandActive":false,
    "IsTimerCommandActive":false,
    "IsTemperatureHumidityActive":false,
    "IsAntiFreezeCommandActive":false,
    "IsWeightCommandActive":false,
    "IsSubstrateSensorCommandActive":false,
    "IsTankFillCommandActive":false,
    "IsRadiationAccumulationCommandActive":false,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 2(IrrigationValve)
```json
{
    "ControlType":2,
    "GeneralState":0,
    "State":null,
    "Progression": {
        "Value":0,
        "MU":null,
        "TextValue":null
    },
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 3(DosingUnit)
```json
{
    "ControlType":3,
    "State":null,
    "IrrigationProgramNumber":0,
    "IsInProgress":false,
    "Progress":null,
    "Flow_liter_per_minute":null,
    "Flow_cubic_meter_per_hour":null,
    "EC":null,
    "ECDosing":null,
    "PH":null,
    "PHDosing":null,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 4(IrrigationLine)
```json
{
    "ControlType":4,
    "State":null,
    "Pump1State":false,
    "Pump2State":false,
    "Pump3State":false,
    "Pump4State":false,
    "DischargeValve":false,
    "TargetPressure":null,
    "RealPressure":null,
    "IsRunning":false,
    "Flow_Liter_per_minute":null,
    "Flow_M3H":null,
    "TodayTime":null,
    "TodayQuantity":null,
    "EC":null,
    "PH":null,
    "Temperature":null,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 5(WeatherStation)
```json
{
    "ControlType":5,
    "CO2":null,
    "Temperature":null,
    "RelativeHumidity":null,
    "DeficitHumidity":null,
    "AbsoluteHumidity":null,
    "GlobalRadiationValue":null,
    "GlobalRadiationCumulation":null,
    "PARRadiationValue":null,
    "PARRadiationCumulation":null,
    "RainPresence":null,
    "RainQuantity":null,
    "WindSpeed":null,
    "WindDirectionName":null,
    "WindDirectionValue":null,
    "IsSnowProtectionActive":null,
    "IsFrostProtectionActive":null,
    "Category":2,"ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 6(ClimateZone)
```json
{
    "ControlType":6,
    "Temperature":null,
    "TemperatureAlarmMinValue":null,
    "TemperatureAlarmMaxValue":null,
    "CalculatedVentilationTemperature":null,
    "CalculatedHeatingTemperature":null,
    "Period":null,
    "CO2":null,
    "RelativeHumidity":null,
    "DeficitHumidity":null,
    "AbsoluteHumidity":null,
    "RelativeHumidityAlarmMinValue":null,
    "RelativeHumidityAlarmMaxValue":null,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 7(Vent)
```json
{
"ControlType":7,
"State":null,
"MinmumPosition":null,
"MaximumPosition":null,
"RealPosition":null,
"CalculatedPosition":null,
"Category":2,
"ElementNumber":0,
"Title":null,
"AnyPriorityNotification":false,
"AnyAlarmNotification":false,"AnyNormalNotification":false,"IsManual":false,"ReadResult":0,"SerialNumber":0}
```
Variant 8(Fan)
```json
{
    "ControlType":8,
    "State":null,
    "IsFanActive":false,
    "FanSpeed":null,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 9(Screen)
```json
{
    "ControlType":9,
    "State":null,
    "MinimumPosition":null,
    "MaximumPosition":null,
    "RealPosition":null,
    "CalculatedPosition":null,
    "IsGapInProgress":false,
    "IsInSnowProtectionMode":false,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 10(Cooling)
```json
{
    "ControlType":10,
    "State":null,
    "FanStep1":false,
    "FanStep2":false,
    "FanStep3":false,
    "IsPumpActive":false,
    "FanCalculatedRequest":null,
    "ShutterRealPosition":null,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```
Variant 11(ClimateBox)
```json
{
    "ControlType":11,
    "Temperature":null,
    "RelativeHumidity":null,
    "DeficitHumidity":null,
    "AbsoluteHumidity":null,
    "CO2":null,
    "Category":2,
    "ElementNumber":0,
    "Title":null,
    "AnyPriorityNotification":false,
    "AnyAlarmNotification":false,
    "AnyNormalNotification":false,
    "IsManual":false,
    "ReadResult":0,
    "SerialNumber":0
}
```

## 2. Historical Data DTOs

