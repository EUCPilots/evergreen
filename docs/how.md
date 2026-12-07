---
layout: doc
---
# How Evergreen works

::: tip Note
Application version and download information is only pulled from official vendor sources (vendor web site, vendor maintained application update API, vendor's official repositories on GitHub or SourceForge etc.) and never a third party.
:::

Evergreen returns at least the version number and download URI for applications programmatically. On each run, an Evergreen function should return the latest version and download link.

Evergreen uses several strategies to return the latest version of software:

1. Application update APIs - by using the same approach as the application itself, Evergreen can consistently return the latest version number and download URI - e.g., [Microsoft Edge](https://github.com/eucpilots/evergreen-module/Evergreen/Public/Get-MicrosoftEdge.ps1), [Mozilla Firefox](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-MozillaFirefox.ps1) or [Microsoft OneDrive](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-MicrosoftOneDrive.ps1). [Fiddler](https://www.telerik.com/fiddler) can often be used to find where an application queries for updates
2. Repository APIs - repository hosts including GitHub and SourceForge provide APIs that return application versions and download links - e.g., [Audacity](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-Audacity.ps1), [Notepad++](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-NotepadPlusPlus.ps1), or [WinMerge](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-WinMerge.ps1)
3. Web page queries - often a vendor download pages will include a query that returns JSON when listing versions and download links - this avoids page scraping. Evergreen can mimic this approach to return application download URLs; however, this approach is likely to fail if the vendor changes how their pages work - e.g., [Adobe Acrobat Reader DC](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-AdobeAcrobatReaderDC.ps1)
4. Static URLs - some vendors provide static or evergreen URLs to their application installers. These URLs often provide additional information in the URL that can be used to determine the application version and can be resolved to the actual target URL - e.g., [Microsoft FSLogix Apps](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-MicrosoftFSLogixApps.ps1) or [Zoom](https://github.com/eucpilots/evergreen-module/Evergreen/Apps/Get-Zoom.ps1)

## What Evergreen Does Not Do

::: info **Evergreen does not scrape HTML**
Scraping web pages to parse text and determine version strings and download URLs can fail when page text changes or the page becomes outdated. Evergreen uses regular expressions for some application properties, especially version numbers, but avoids them when a stable API or data source is available.
:::

Pull requests to the Evergreen project that use web page scraping will be closed. For additional applications where the only recourse it to use web page scraping, see the [Nevergreen](https://github.com/DanGough/Nevergreen) project.

::: info **Evergreen does not query non-vendor sources**
The intention is to use the same update mechanisms that an application uses to find an update. Where this is not possible, Evergreen may use data sources (i.e. JSON or XML) used by a vendor's download web page (e.g., `AdobeAcrobatReaderDC`) or another vendor maintained source (e.g., an official GitHub repository).
:::
