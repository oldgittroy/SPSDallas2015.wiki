Modules are imported and exported JavaScript libraries, similar to using in .NET
using System.Data;

Angular loads in distinct modules for each part of the application

`var app = angular.module("MegaMenuApp" ,[`
>  `"MainControllerModule", `
>  `"TestModule", `
>  `"UrlServiceModule", `
>  `"MenuDirectiveModule", `
>  `"ProfileServiceModule", "ProfileControllerModule",`
>  `"SubSiteServiceModule",`
>  `"TaxonomyServiceModule"`
>  `]);`


In what order do modules get loaded?  Loader frameworks such as RequireJS and CommonJS can control the order of loading and dependencies.  Will this replace SharePoint On Demand calls?