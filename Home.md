## Welcome to the fhir-net-web-api wiki!
The set of assemblies (all available on the public NuGet server) provide a framework for implementing FHIR Facades over existing systems with minimal effort.

There are now beta versions of all the below for R4B on nuget (from the feature/r4b branch)

| Package ID | Version | Notes |
| - | - | - |
| brianpos.Fhir.R4.WebApi.Support | 3.8.3, 4.2.1-beta1 | Implementation of Batch request processing and also moving some common extension methods from the Owin/Aspnetcore project|
| brianpos.Fhir.R4.WebApi.AspNetCore | 3.8.3, 4.2.1-beta1 | Remove functions moved into the support package, support operations to take in raw resource and convert to wrap in parameters resource for processing |
| brianpos.Fhir.R4.WebApi.Owin | 3.8.3, 4.2.1-beta1 | OWin FHIR Facade Layer intended for usage in projects that leverage the full framework net462+ |
| brianpos.Fhir.R4.HttpClient | 3.8.3, 4.2.1-beta1 | plug in replacement for the 1.9.0 FhirClient class that uses the HttpClientFactory to resolve issues with running out of sockets in high volume environments - such as high load Azure Function Apps - fhir-net-api v2.x+ does not have this issue |
| brianpos.Fhir.R4.DemoFileSystemFhirServer| 3.8.3, 4.2.1-beta1 | Demonstration only implementation of a Facade using a file system folder for storage - not intended for production usage |
| brianpos.Fhir.R4.DemoSqliteFhirServer | 3.8.3, 4.2.1-beta1 | Demonstration only implementation of a Facade using a sqlite database for storage - not intended for production usage |
| brianpos.Fhir.R4.Custom.Serializers | 3.8.3 | NOT FOR USAGE - KNOWN CRITICAL ISSUES - A POC project to test a fully generated XML Serializer/Parser |
