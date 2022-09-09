| Package | Version | Notes |
| - | - | - |
| Support | 1.9.1, 3.8.3, 4.1.0-beta1 | Implementation of Batch request processing and also moving some common extension methods from the Owin/Aspnetcore project|
| AspNetCore | 1.9.1, 3.8.3, 4.1.0-beta1 | Remove functions moved into the support package, support operations to take in raw resource and convert to wrap in parameters resource for processing |
| Owin | 1.9.1, 3.8.3, 4.1.0-beta1 | Remove functions moved into the support package, support operations to take in raw resource and convert to wrap in parameters resource for processing |
| DemoFileSystemServer | 1.9.1, 3.8.3, 4.1.0-beta2 | inclusion of POC search indexer (in memory processing) |
| DemoSqliteServer | 1.9.1, 3.8.3, 4.1.0-beta1 | Initial POC of the demonstration Sqlite FHIR Facade, for testing in XAMARIN style projects |

> *Note:* The 3.8.3 and 1.9.X R4 packages are stable and no longer receiving updates, the R4B packages will be on the Firely SDK 4.x+

## Support, AspNetCore and Owin
4.2.1-beta4
* FacadeBuilder now returns IMvcBuilder from the UseFhirController call (thanks @JoeHook)
* Default implementation of processing a batch operationrequest now returns the correct batch or transaction response bundle type
* subsetting via _summary=true the capability statement doesn't hit a null reference exception (if your implementation doesn't include a meta element)
* Create or Update returned in the DemoFileSystem Server correctly depending on the request
* profile validation in the DemoFileSystem via the $validate operation now passes the named profile to the validation call

4.2.1-beta1
* Update to the 4.2.1 Firely R4B package(s)
* Inclusion of helper class in the Support package to perform the Canonical Resource Versioning evaluations
* Remove the Citation/ref-1 workarounds
* Update the upload all examples unit test to download the tgz from the HL7 server (and exclude the known failing examples), and remove the examples.zip file
* Better support for reverse proxies - X-Forwarded-Prefix is now handled and on by default [better support for YARP](https://microsoft.github.io/reverse-proxy/articles/transforms.html)
* update many of the owin/aspnet nuget packages

4.1.0-beta1 (First R4B version)
* Update to the 4.1.0 Firely R4B package(s)
* Added Validation support to the demo FileSystemServer (using core StructureDefinitions, and any that are in the server)
* Workaround for bad ref-1 invariant
* Workaround for the Citation resource half inclusion in the Firely SDK
* aspnetcore FacadeBuilder now uses the new JSON formatter by default (can manually register the old JSON formatter if needed)
* logging from the controllder now writes to any loggers injected via dependency injection
* Update the unit tests
* added net6.0 as one of the output targets
* dropped support for netcore2.2 and netcore3.0

3.8.3 (Last of the R4 packages, moving up to work directly on R4B)
* Update for 3.8.3 SDK
* minor bug fix on formatter to be more tolerant of resources not having the resourceBase set by the facade model provided
* HTML formatter enhanced

3.8.3-beta1
* AspNetCore now supporting dependency injection for the WholeSystemService
* FhirController and FhirExceptionFilter now have support for dependency injected ILogger interface
* Support Unit testing with the WebApplicationFactory as described by Scott Hanselman in his [blog post](https://www.hanselman.com/blog/minimal-apis-in-net-6-but-where-are-the-unit-tests) - net50 and net60
* SimpleHtmlOutputRenderer updated to include navigation links for resource references (and some minor styling updates), and render image attachments inline

3.7.0-beta1
* *Breaking change from 3.6.0* the `Search` method now requires a sortby parameter to be included on the end (breaking change to ensure that implementations either choose to not handle the parameter, or implement it correctly)
* SearchByPost will now pickup the core parameters sort and summary from the body
* Batch searching will now read the summary and sort parameters

### DemoSqliteServer
3.8.3
* Update for 3.8.3 SDK

1.9.1-beta3
* Cancellation Token support

1.9.1-beta2 Minor bug fixes
* Changed the namespace of quite a few classes
* Fixed the DELETE handling (specifically in search results and history results)
* Fixed the ordering of history results

1.9.1-beta1 Initial POC implementation of sqlite storage facade
