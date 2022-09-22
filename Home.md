# Documentation

## Requirements
- **dotnet 6.0 or above**

## Usage
```
//chat services
builder.Services.AddScoped<IChatAuth, ChatAuthService>();
builder.Services.AddScoped<IChatUser, ChatUserService>();
builder.Services.AddScoped<IChatChannel, ChatChannelService>();
builder.Services.AddScoped<IChatMessage, ChatMessageService>();
```
```
//initialize chat service
Initialize("your-hub-connection-url", "your-token");
```