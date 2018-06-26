# Short part of examples

Here is part of examples to work with SDK. To explore all features, just try to use ;-)

**To avoid unhandled exceptions, first connect and pair (authenticate) Application with Mi Band 2.**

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

If you need to work with heart rate in background and catch the measurement events, you need to create your background task, then connect to Band from background task. Look at this sample:

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using System.Text;
using System.Threading.Tasks;
using Windows.ApplicationModel.Background;

namespace BackgroundTasks
{
    public sealed class CheckHeartRateInBackgroundTask : IBackgroundTask
    {
        private BackgroundTaskDeferral _defferal;
        private static MiBand2SDK.MiBand2 band = new MiBand2SDK.MiBand2();

        public async void Run(IBackgroundTaskInstance taskInstance)
        {
            _defferal = taskInstance.GetDeferral();

            if (await band.ConnectAsync())
            {
                // You will receive heart rate measurements from the band
                await band.HeartRate.SubscribeToHeartRateNotificationsAsync((sender, args) =>
                {
                    int currentHeartRate = args.CharacteristicValue.ToArray()[1];
                    System.Diagnostics.Debug.WriteLine($"Current heartrate from background task is {currentHeartRate} bpm ");
                });
            }  
        }

        public static async void RegisterAndRunAsync()
        {
            var taskName = typeof(CheckHeartRateInBackgroundTask).Name;
            IBackgroundTaskRegistration checkHeartRateInBackground = BackgroundTaskRegistration.AllTasks.Values.FirstOrDefault(t => t.Name == taskName);

            if (band.IsConnected() && band.Identity.IsAuthenticated())
            {
                if (checkHeartRateInBackground != null)
                    checkHeartRateInBackground.Unregister(true);

                var deviceTrigger = new DeviceUseTrigger();
                var deviceInfo = await band.Identity.GetPairedBand();

                var taskBuilder = new BackgroundTaskBuilder
                {
                    Name = taskName,
                    TaskEntryPoint = typeof(CheckHeartRateInBackgroundTask).ToString(),
                    IsNetworkRequested = false
                };

                taskBuilder.SetTrigger(deviceTrigger);
                BackgroundTaskRegistration task = taskBuilder.Register();

                await deviceTrigger.RequestAsync(deviceInfo.Id);
            }
        }
    }
}
```

Then just run it in some class:
```C#
BackgroundTasks.CheckHeartRateInBackgroundTask.RegisterAndRunAsync();
```

Also, if you need to take only value from last heart rate measurement after background task or method call, you can do this:
```C#
int lastHeartRate = band.HeartRate.LastHeartRate;
```