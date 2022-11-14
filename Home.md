# Documentation

## Requirements
- **dotnet 6.0 or above**

## Usage
```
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
Initialize("your-hub-connection-url", "your-token");
```