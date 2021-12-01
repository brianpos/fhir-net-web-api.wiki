| Package | Version | Notes |
| - | - | - |
| Support | 1.9.1-beta1, 3.7.0-beta1 | Implementation of Batch request processing and also moving some common extension methods from the Owin/Aspnetcore project|
| AspNetCore | 1.9.1-beta2, 3.7.0-beta1 | Remove functions moved into the support package, support operations to take in raw resource and convert to wrap in parameters resource for processing |
| Owin | 1.9.1-beta4, 3.7.0-beta1 | Remove functions moved into the support package, support operations to take in raw resource and convert to wrap in parameters resource for processing |
| DemoFileSystemServer | 1.9.2-beta1, 3.7.0-beta1 | inclusion of POC search indexer (in memory processing) |
| DemoSqliteServer | 1.9.1-beta3, 3.7.0-beta1 | Initial POC of the demonstration Sqlite FHIR Facade, for testing in XAMARIN style projects |

> *Note:* The 3.6.0-beta1 packages are the same as the 1.9.0/1.9.1 packages except referencing the fhir-net-api 3.6.0 packages.

3.7.0* All these packages now support the fhirnetapi client version 3.7.0

## Support, AspNetCore and Owin
3.7.0-beta1
* *Breaking change from 3.6.0* the `Search` method now requires a sortby parameter to be included on the end (breaking change to ensure that implementations either choose to not handle the parameter, or implement it correctly)
* SearchByPost will now pickup the core parameters sort and summary from the body
* Batch searching will now read the summary and sort parameters

### DemoSqliteServer
1.9.1-beta3
* Cancellation Token support

1.9.1-beta2 Minor bug fixes
* Changed the namespace of quite a few classes
* Fixed the DELETE handling (specifically in search results and history results)
* Fixed the ordering of history results

1.9.1-beta1 Initial POC implementation of sqlite storage facade