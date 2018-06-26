## Battery

Battery property returns [BatteryState](https://github.com/AL3X1/Mi-Band-2-SDK/blob/master/MiBand2SDK/Models/BatteryState.cs) object. 
You can take charge level, total cycles of charging, last charging date, and check is device charging right now.

To get battery status, use this steps:

```C#
// Get all BatteryState 
BatteryState batteryInfo = await band.Battery.GetCurrentBatteryState();

// Get the charge level
int chargeLevel = batteryInfo.ChargeLevel;

// Get the charging status
bool isCharging = batteryInfo.IsCharging;

// Get the last charge date
DateTime lastCharge = batteryInfo.LastCharge;
```

If you need only one property, you can take this value from property getter.
```C#
// Get the charge level
int chargeLevel = await band.Battery.GetBatteryChargeLevel();

// Get the charging status
bool isCharging = await band.Battery.IsDeviceCharging();

// Get the last charge date
DateTime lastCharge = await band.Battery.GetLastChargingDate();
```

## Heart rate

To start simple heart rate measurement:
```C#
int heartRate = await band.HeartRate.GetHeartRateAsync();
```

If you need to work with heart rate in background and catch the measurement events:
First you need to create your background task, then connect to Band from background task and use this sample:

```C#
// Work in progress...
```