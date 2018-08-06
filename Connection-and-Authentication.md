# Connection and Authentication with Band
## Connect to Band

```C#
// First initialize MiBand2 object to interact with Band.
MiBand2 band = new MiBand2();
```

First you need find and connect device in Windows 10 manually.
When device was connected, you need connect and pair it with application programmatically.
You need always connect your application to band during application launch.

```C#
// Check if connection was established
if (await band.ConnectAsync())
{
    // Do some stuff...
}
```

## First authentication
```C#
// Trying to connect to band and authenticate first time.
// While authentication process started, you need to touch you band, when you see the message.
if (await band.ConnectAsync() && await band.Identity.AuthenticateAsync())
{
    // Do some stuff...
}
```

## Subsequent use
You don't need make authentication process during the first launch.
You can just check is application already authenticated with band and continue use sdk.

```C#
// Check if already authentified
if (await band.ConnectAsync() && await band.Identity.IsAuthenticated())
{
   // Do some stuff...    
}
```