# Extension Points

The whole tool is easily extensible by using the integrated Dependency Injection System of Asp.Net Core
Common tasks you can do:

- Write a IParameterInterceptor, as an example see [SystemParameters.cs](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend/Filter/SystemParameters.cs). This allows you to add or remove parameters
- Write a IGenericSPSerializer, as an example see [GenericSPFileSerializer.cs](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend/Serialization/GenericSPFileSerializer.cs). This allows you to make a different result.
- Write a IRequestInterceptor, as an example see [IRequestInterceptor.cs](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend.IntegrationTest/TestRequestInterceptor.cs). This allows you to stop making a db call and return something else in special cases (eg for a permission check).
- Write a IResponseExceptionHandler, see [SqlServerExceptionHandler.cs](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend/Error/SqlServerExceptionHandler.cs). Use this to handle exceptions for the client or for logging

If you write an extension, it's best to do so using an Extension Method to the [GenericBackendBuilder](https://github.com/Kull-AG/kull-generic-backend/blob/master/Kull.GenericBackend/Builder/GenericBackendBuilder.cs). There is a sample Extension in the [Extensions](https://github.com/Kull-AG/kull-generic-backend/tree/master/Extensions) Folder that makes use of an IParameterInterceptor

