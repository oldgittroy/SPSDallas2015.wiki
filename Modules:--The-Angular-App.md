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