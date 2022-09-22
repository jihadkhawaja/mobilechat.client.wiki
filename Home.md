# Documentation

## Requirements
- **dotnet 6.0 or above**

## Usage
### Solution (.sln)
- Inside the solution apply this command in the developer console in Visual Studio when you first launch the project or in a terminal inside project **src** folder root.
```
//chat services
builder.Services.AddScoped<IChatAuth, ChatAuthService>();
builder.Services.AddScoped<IChatUser, ChatUserService>();
builder.Services.AddScoped<IChatChannel, ChatChannelService>();
builder.Services.AddScoped<IChatMessage, ChatMessageService>();

//initialize chat service
Initialize("your-hub-connection-url", "your-token");
```