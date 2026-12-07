---
layout: doc
---
# Under the hood

Evergreen is a self-contained PowerShell module. After installation, it does not need access to any content other than the official vendor sources used to retrieve details for a specified application.

Evergreen uses custom code for most applications to find the latest version and download URL. Some applications use a common source such as GitHub, which provides a releases API, but most require an application-specific API or website.

## Module structure

Evergreen includes the following directory structure:

* `<ModuleBase>/Public` - public functions including `Get-EvergreenApp`, `Find-EvergreenApp` and `Save-EvergreenApp`
* `<ModuleBase>/Apps` - internal per-application functions that contain the logic for retrieving application details. These are often unique for each application
* `<ModuleBase>/Shared` - internal functions used by specific apps to reduce repeated code
* `<ModuleBase>/Manifests` - each application includes a manifest in JSON format that includes application specific details used by the per-application functions. These describe details of the application including URLs used to determine the latest version of the application
* `<ModuleBase>/Private` - internal functions containing reusable code

### Public

The `Public` folder includes all functions exported from Evergreen:

* `ConvertTo-DotNetVersionClass.ps1`
* `Export-EvergreenApp.ps1`
* `Export-EvergreenManifest.ps1`
* `Find-EvergreenApp.ps1`
* `Get-EvergreenApp.ps1`
* `Get-EvergreenAppFromApi.ps1`
* `Get-EvergreenAppFromLibrary.ps1`
* `Get-EvergreenEndpointFromApi.ps1`
* `Get-EvergreenLibrary.ps1`
* `New-EvergreenLibrary.ps1`
* `Save-EvergreenApp.ps1`
* `Start-EvergreenLibraryUpdate.ps1`
* `Test-EvergreenApp.ps1`

### Apps

The `Apps` folder includes application specific functions that do the hard work of determining details for the target application.

For example, `Get-MicrosoftEdge` queries the official Edge versions list hosted at `https://edgeupdates.microsoft.com/api/products`. This lets the function use the same process Edge uses to determine the latest version and installer URL. When you run `Get-EvergreenApp -Name MicrosoftEdge`, `Get-EvergreenApp` calls `Get-MicrosoftEdge` and passes the result to the pipeline.

Most application functions include code unique to that application. Several functions use GitHub or SourceForge to determine application versions and updates, allowing them to share more code.

### Manifests

Each application includes a manifest file in JSON format that includes details that are used by the internal application function when retrieving the application version and download URI. The manifest structure includes three primary properties - `Name` (the vendor and application name), `Source` (a link to an official site), and `Get`, which defines items such as the URL used to find the application updates. The base manifest structure will look similar to the following:

```json
{
    "Name": "Vendor Application name",
    "Source": "https://www.vendorwebsite.com/product",
    "Get": {
        "Update": {
            "Uri": "https://update.vendorwebsite.com/api/product"
        }
    },
    "Download": {
            "Uri": "https://download.vendorwebsite.com/files"
    },
}
```

Each manifest also defines an `Install` property with details about installing the application. Although many applications include this property, it is not intended to provide a definitive installation process.

### Private

The `Private` folder includes reusable code used by many application functions. Several key functions include:

* `Get-GitHubRepoRelease` - returns releases from a target GitHub repository
* `Get-SourceForgeRepoRelease` - returns releases from a target SourceForge repository
* `Invoke-EvergreenRestMethod` - provides logic around `Invoke-RestMethod` to return content from an update API
* `Invoke-EvergreenWebRequest` - provides logic around `Invoke-WebRequest` to return the content from a target URI
