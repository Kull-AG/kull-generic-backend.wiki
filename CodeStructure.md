# Code Structure

The Code is structured in Folders which map to C# Namespaces. 

## Builder

The Generic Backend Builder which allows toggling features during initialization of a Program. Also used if you write an Extension.

## Common

Contains Classes used among the project:

- `Entity`: Defines a HTTP Entity which consists of one more Methods.
- `Method`: A HTTP Method (GET/POST/PUT/DELETE/PATCH) for an Entity(such as "dog" or "customer" or whatever). Maps the Stored Procedure/View/Function that is to be executed

## Config

Responsible for parsing the backendconfig.json file and the IConfiguration Section if used.

## Error

Classes for rendering Errors/Exceptions.

## Execution

Code for Database Execution. Creates the concret DbCommand instance for a specific invocation.

## Filter

Built-in Filters & Interfaces used to define custom Filters. 

- `IParameterInterceptor`: Used to change parameters for an opteration
- `IRequestInterceptor`: Used to filter out Requests if certain precondition is met. See also sample in [Test](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend.IntegrationTest/TestRequestInterceptor.cs)

The `RequestLogger` class can be used to log on certain events during request lifetime. You can extend it and add it with the builder:

```C#
services.AddGenericBackend().AddRequestLogger<YourClassExtendingRequestLogger>()
```

The `SystemParameters` Filters are responsible for handling globally valid Parameters such as Identity Parameters or the like. The implementation [is a pretty good example for an IParameterInterceptor](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend/Filter/SystemParameters.cs)

## Middleware

The actual code that handles the execution of a request. For historic reason that class is named `GenericSPMiddleware` though the Generic Backend can now also execute Views and Functions. 