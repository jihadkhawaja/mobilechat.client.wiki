# Documentation

## Requirements
- **dotnet 6.0 or above**

## Usage
```
using jihadkhawaja.mobilechat.client.Services.Extension;
using jihadkhawaja.mobilechat.client.Interfaces;
using jihadkhawaja.mobilechat.client.Services;
using jihadkhawaja.mobilechat.client;
```
```
//chat services
builder.Services.AddMobileChatServices();
```
```
//initialize chat service
//leave token empty if you don't use authentication
MobileChat.Initialize("your-hub-connection-url", "user-token");
```
```
//connect to the server through SignalR chathub
ConnectionCancellationTokenSource = new();
if (await MobileChat.SignalR.Connect(ConnectionCancellationTokenSource))
{
    //client connected
}
```