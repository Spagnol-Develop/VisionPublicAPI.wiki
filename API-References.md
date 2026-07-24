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

### Irrigation program

#### List
```json
{
    "ColumnsUnitOfMeasurements": {
        "StartDateTime": "",
        "EndDateTime": "",
        "Number": "",
        "Name": "",
        "Duration": "",
        "Quantity": "",
        "QuantityPerPlant": "",
        "QuantityPerArea": "",
        "ProgrammedEC": "",
        "CalculatedEC": "",
        "AverageEC": "",
        "ProgrammedPH": "",
        "CalculatedPH": "",
        "AveragePH": "",
        "Fertilizer1": "",
        "Fertilizer2": "",
        "Fertilizer3": "",
        "Fertilizer4": "",
        "Fertilizer5": "",
        "Fertilizer6": "",
        "Fertilizer7": "",
        "Fertilizer8": "",
        "Acid1": "",
        "Acid2": "",
        "DailyRadiationCumulation": "",
    },
    "Data": [
        {
            "StartDateTime":"0001-01-01T00:00:00",
            "EndDateTime":"0001-01-01T00:00:00",
            "Number": 0,
            "Name": "",
            "Duration": 1.0,
            "Quantity": 1.0,
            "QuantityPerPlant": 1.0,
            "QuantityPerArea": 1.0,
            "ProgrammedEC": 1.0,
            "CalculatedEC": 1.0,
            "AverageEC": 1.0,
            "ProgrammedPH": 1.0,
            "CalculatedPH": 1.0,
            "AveragePH": 1.0,
            "Fertilizer1": 1.0,
            "Fertilizer2": 1.0,
            "Fertilizer3": 1.0,
            "Fertilizer4": 1.0,
            "Fertilizer5": 1.0,
            "Fertilizer6": 1.0,
            "Fertilizer7": 1.0,
            "Fertilizer8": 1.0,
            "Acid1": 1.0,
            "Acid2": 1.0,
            "DailyRadiationCumulation":0
        }
    ]
}
```

#### Summary
```json
{
    "ColumnsUnitOfMeasurements": {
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
    "Data": [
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
}
```

### Weather station

#### Summary
```json
{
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
}
```

### Climate zone

#### Summary
```json
{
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
}
```

### Scale station

#### List
```json
{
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
}
```

#### Summary
```json
{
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
}
```

### Irrigation valve

#### List
```json
{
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
    ]
}
```

#### Summary
```json
{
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
}
```