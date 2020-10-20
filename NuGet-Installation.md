# Ext.NET Classic NuGet Installation

[Ext.NET Classic](https://ext.net/) can be installed into your project using [NuGet](https://www.nuget.org/packages/ext.net.classic), although as outlined below, some manual configuration of your projects **Startup.cs** and **_ViewImports.cshtml** files are required. 

In general, the easiest way to get started is by installing the [Ext.NET Templates](https://ext.net/new-ext-net-7-0-for-asp-net-core/#setup) or [VSIX installer](https://ext.net/download) for Visual Studio (Windows only). All installation options are available on the Ext.NET [website](https://ext.net/download/).

### NuGet

Install Ext.NET Classic NuGet [package](https://www.nuget.org/packages/ext.net.classic) using the NuGet CLI.

```
Install-Package Ext.NET.Classic
```

### dotnet CLI

Install Ext.NET Classic NuGet [package](https://www.nuget.org/packages/ext.net.classic) using the dotnet CLI.

```
dotnet add package Ext.NET.Classic
```

## Project setup

Within your ASP.NET Core web project, a few configuration options must be included. 

After installing the **Ext.NET.Classic** package using NuGet or the `dotnet` CLI, please add the following individual `Ext.Net` related configurations within your projects **Startup.cs** file:

```csharp
// 1. Add the following using statements:
using Ext.Net;
using Ext.Net.Core;
using Westwind.AspNetCore.LiveReload;

namespace Your_Namespace_Here
{
    public class Startup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services)
        {
            // Optional to include LiveReload service
            // See https://github.com/RickStrahl/Westwind.AspnetCore.LiveReload
            services.AddLiveReload();

            // 2. Register Ext.NET services
            services.AddExtNet();
            services.AddExtCharts();
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            // Optional LiveReload
            if (env.IsDevelopment())
            {
                app.UseLiveReload();
            }

            // 3. Use Ext.NET resources
            //    To be added prior to app.UseStaticFiles()
            app.UseExtNetResources(config =>
            {
                if (env.IsDevelopment())
                {
                    config.UseDebug(true);
                }

                config.UseEmbedded();
                config.UseCharts();
                config.UseThemeSpotless();
            });

            // 4. Enable Ext.NET localization [not required]
            //    If included, localization will be handled automatically
            //    based on client browser preferences
            app.UseExtNetLocalization();

            app.UseStaticFiles();
            app.UseRouting();

            // 5. Ext.NET middleware
            //    To be added prior to app.UseEndpoints()
            app.UseExtNet(config =>
            {
                config.Theme = ThemeKind.Spotless;
            });

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers(); // If MVC
                endpoints.MapRazorPages();  // If Razor
            });
        }
    }
}
```

Your projects **_ViewImports.cshtml** file requires the addition of a few items as well. 

```cshtml
@using Ext.Net
@using Ext.Net.Core
@using Ext.Net.HtmlHelpers
@using Ext.Net.HtmlHelpers.Charts

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@removeTagHelper Microsoft.AspNetCore.Mvc.Razor.TagHelpers.UrlResolutionTagHelper, Microsoft.AspNetCore.Mvc.Razor

@addTagHelper Ext.Net.TagHelpers.*, Ext.Net
@addTagHelper Ext.Net.TagHelpers.*, Ext.Net.Core
@addTagHelper Ext.Net.TagHelpers.*, Ext.Net.Charts
```

Once installed, you should now have access to all Ext.NET components, the entire Ext.NET API, and Intellisense.

Try adding a simple `<ext-button>` to a page:

```html
<ext-button text="Click Me!" handler="Ext.toast('Hello, world')" />
```