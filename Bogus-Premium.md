<img src="https://raw.githubusercontent.com/bchavez/Bogus/master/Docs/logo_green.png" align='right' />[**Bogus**](https://github.com/bchavez/Bogus) is a great open-source tool for generating realistic-but-fake data for the **.NET** platform.

The open-source world is a wonderful place but it's not without issues. It's common to see open-source projects abandoned for various reasons. It takes a lot of hard work and dedication to keep an open-source project moving forward.

As developers, we want to use high-quality tools to get work done. **Bogus** is one of those high-quality tools. We want a sustainable long-term plan to keep it that way. That's why **Bogus** has a commercial subscription add-on called **Bogus Premium** that offers more datasets, advanced features, and productivity tools to help you get more work done quickly.

And hey, what better way to support your favorite OSS project and get something new and shiny in return? :sunglasses: 

The Premium License
======

With an active **Bogus** **Premium** license, you get access to:

| Feature             | Bogus | Bogus Premium | |
|:-------------------:|:-------------------------------:|:-------------:|-|
| [**`Bogus`**](https://www.nuget.org/packages/Bogus/) | :heavy_check_mark: | :heavy_check_mark: | The always free and open-source fake data generator for **.NET**. |
| **Data Sets** |
| [**`Bogus.Healthcare`**](https://www.nuget.org/packages/Bogus.Healthcare/) | :x: | :heavy_check_mark: | A dataset for the Healthcare industry. Generate fake medical records, injuries, diagnosis, and drug dosages. Especially helpful in HIPAA regulated environments.
| [**`Bogus.Hollywood`**](https://www.nuget.org/packages/Bogus.Hollywood/) | :x: | :heavy_check_mark: | A dataset for the Entertainment industry. Generate movie titles, tag lines, and genres. Data used in this library is sourced from [Kaggle](https://www.kaggle.com/tmdb/tmdb-movie-metadata) and used with permission from [**TMDb**](https://www.themoviedb.org).
| [**`Bogus.Locations`**](https://www.nuget.org/packages/Bogus.Locations/) | :x: | :heavy_check_mark: | A dataset that contains real geographical information for places and things. Create fake GPS points and paths. Helpful for creating geodesic data for location-based aware apps.
| [**`Bogus.Text`**](https://www.nuget.org/packages/Bogus.Text/) | :x: | :heavy_check_mark: | A dataset that contains historical texts in the public domain. Create fake sentences from famous speeches, classic books, and law.
| **Tooling** |
| [**`Bogus.Tools.Analyzer`**](https://www.nuget.org/packages/Bogus.Tools.Analyzer/) | :x: | :heavy_check_mark: | A Roslyn Analyzer and Code Fixer to generate and detect missing `.RuleFor` rules at compile time. [Be sure to check your IDE compatibility here.](#bogustoolsanalzyer-ide-compatibility)

Save time and be more productive! Have your IDE write **Bogus** code for you!

<img src="https://raw.githubusercontent.com/bchavez/Bogus/master/Docs/bogus_premium_tools_analyzer_demo.gif" />

### `Bogus.Tools.Analzyer` (IDE compatibility)

The `Bogus.Tools.Analyzer` requires an IDE that supports Roslyn **C#** analyzers.

**Note:** All **Bogus Premium** ***Data Sets*** work across all operating systems and IDEs wherever [the minimum .NET runtimes][6] are supported. The `Bogus.Tools.Analzyer` is the only **NuGet** package that requires an IDE that supports the Roslyn **C#** analyzer compiler platform.

The table below shows the ***minimum*** IDE requirements for the `Bogus.Tools.Analzyer` **NuGet** package. 

| `Bogus.Tools.Analzyer`          | Windows            | Mac                | Linux              | Notes   |
|:-------------------------------:|:------------------:|:------------------:|:------------------:|---------|
| [JetBrains Rider 2018.3][1]     | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | Install `Bogus.Tools.Analyzer` like any other **NuGet** package. |
| [Visual Studio Code][3]         | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | [See setup notes here.][8] |
| [Visual Studio 2017][2]         | :heavy_check_mark: |                    |                    | Install `Bogus.Tools.Analzyer` like any other **NuGet** package. |
| [Visual Studio 2019][2]         | :heavy_check_mark: |                    |                    | Install `Bogus.Tools.Analzyer` like any other **NuGet** package. |
| [Visual Studio 2022][2]         | :heavy_check_mark: |                    |                    | Install `Bogus.Tools.Analzyer` like any other **NuGet** package. |
| [Visual Studio for Mac 2017 (7.8)][2] |                    | :heavy_check_mark: |                    | Requires `<Analyzer />` in `.csproj` file. [See setup notes here.][7]|
| [LINQPad][4]                    | :x:                |                    |                    |         |

* :bulb: **Pro Tip:** You can use the following the [`Bogus.Premium.Test`][9] project to test your `Bogus.Tools.Analyzer` integration. https://github.com/bchavez/Bogus.Premium.Test

[1]: https://www.jetbrains.com/rider/
[2]: https://visualstudio.microsoft.com/
[3]: https://code.visualstudio.com/
[4]: https://www.linqpad.net/
[5]: https://github.com/OmniSharp/omnisharp-vscode/issues/43
[6]: https://github.com/bchavez/Bogus#download--install
[7]: #analyzer-setup
[8]: #extra-analyzer-setup-for-visual-studio-code
[9]: https://github.com/bchavez/Bogus.Premium.Test

So what are you waiting for? Get a [premium license](https://www.bitarmory.com/bogus) now and help support this really cool project! :smile: Over time, we plan on adding more data sets and tooling.

How to buy
----------
You can purchase a **Bogus Premium** subscription license at the following link:
* **https://www.bitarmory.com/bogus**

Licenses are sold by [**Bit Armory Inc**](https://www.bitarmory.com) ([Brian's](http://github.com/bchavez) small software business). After you enter your payment details and confirm the subscription you will receive an email with a `Bogus.Premium.LicenseKey` file attachment. You use the `Bogus.Premium.LicenseKey` to activate **Bogus Premium** features. Continue reading below on how to activate **Bogus Premium** features with your `Bogus.Premium.LicenseKey` file.


How to activate
---------------

There are two ways to activate **Bogus Premium**:

#### Method 1: LicenseKey File (recommended)
Your `Bogus.Premium.LicenseKey` file is attached to the email you receive. Place the `Bogus.Premium.LicenseKey` file in the your root project folder. By default, the `Bogus.Premium.LicenseKey` can be placed in any parent folder along the path to **`Bogus.dll`**.

For example, given the full path to `C:\Projects\MyApp\bin\Debug\Bogus.dll`, the license file discovery will be sought in:
* `C:\Projects\MyApp\bin\Debug\`
* `C:\Projects\MyApp\bin\`
* `C:\Projects\MyApp\`
* `C:\Projects\`
* `C:\`

In the example above, placing the `Bogus.Premium.LicenseKey` file in ***any folder*** shown above will activate premium features. That's it!

#### Method 2: Static `License` class

Simply set the license key anywhere in your project code where you use **Bogus**:

```
Bogus.Premium.License.LicenseTo = "My Company"
Bogus.Premium.License.LicenseKey = "32fjxNYLQas..."
```

***Note***: This method only works with extended **datasets**. This method of activation will **not work or activate** `Bogus.Tools.Analyzer`. To get `Bogus.Tools.Analzyer` to work you should use the recommended `LicenseKey` file method outlined in **Method 1**. 

## Analyzer Setup
### Analyzer Setup for All IDEs 
Install the `Bogus.Tools.Analyzer` package like you would any other **C#** analyzer. Edit your `.csproj` file with the following code:
```xml
<ItemGroup>
  <PackageReference Include="Bogus.Tools.Analyzer" Version="25.0.4" PrivateAssets="All"/>
</ItemGroup>
```

* :bulb: **Pro Tip:** You can use the following the [`Bogus.Premium.Test`](9) project to test your `Bogus.Tools.Analyzer` integration. https://github.com/bchavez/Bogus.Premium.Test

Be sure to place the `Bogus.Premium.LicenseKey` file anywhere along your project path as outlined in [Method 1](#method-1-licensekey-file-recommended). That's it!

If you are using **Visual Studio for Mac** continue with the following steps below.

### Extra Analyzer Setup for Visual Studio for Mac
If you're using **Visual Studio for Mac**, you'll need to modify your `.csproj` with a little extra kick.
1. Make sure you have a **NuGet** reference to `Bogus.Tools.Analzyer` (ie: `dotnet add package Bogus.Tools.Analyzer`).
2. Restore packages (ie: `dotnet restore`).
3. Open and edit your `.csproj`.
4. Add the following code:
   ```xml
   <ItemGroup>
     <Analyzer Include="$(NugetPackageRoot)/bogus.tools.analyzer/25.0.4/analyzers/dotnet/cs/Bogus.Tools.Analyzer.dll" />
   </ItemGroup>
   ```
5. Replace `25.0.4` with the current version of the analyzer in the snippet above.
6. Open the `Terminal` app on your Mac and verify the path to `Bogus.Tools.Analyzer.dll` exists. For reference, the `$(NugetPackageRoot)` resolves to `/Users/ACCOUNT/.nuget/packages/`.
7. Make sure to place the `Bogus.Premium.LicenseKey` file anywhere along your project path as outlined in [Method 1](#method-1-licensekey-file-recommended) above.
8. Start **Visual Studio for Mac**; open your project and the analyzer should work! 

If you have any issues, feel free to contact [Brian](https://github.com/bchavez) at [bchavez@bitarmory.com](mailto:bchavez@bitarmory.com).

### Extra Analyzer Setup for Visual Studio Code

#### Minimum Requirements
* [**Visual Studio Code**][3] `v1.34` or higher
* [**C# for Visual Studio Code (powered by OmniSharp)**][100] extension `v1.19.1` or higher.
* :warning: **VS Code Linux users only:** [Full **Mono** install][101]  `v5.20.1` or higher. 

[100]:https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp
[101]:https://www.mono-project.com/download/stable/#download-lin

**Visual Studio Code** users need to explicitly enable `Enable Roslyn Analyzers` in **OmniSharp** extension settings page. Please verify you have the [**C# for Visual Studio Code**][100] extension installed with `v1.19.1` or higher. To `Enable Roslyn Analyzers`, please see the instructions below:

<a href="https://raw.githubusercontent.com/wiki/bchavez/Bogus/vscode_settings.png" target="_blank"><img src="./vscode_settings.png" /></a>

1. Select the **Extensions Icon** (`Ctrl+Shift+X`).
2. Select the **Manage / Gear Icon** for `C# for Visual Studio Code` extension.
3. Click **Configure Extension Settings**.
4. Locate and enable `Omnisharp: Enable Roslyn Analyzers`.
5. Save settings and close **Visual Studio Code**.
6. Add the `Bogus.Tools.Analzyer` package to your project.
   * `dotnet add package Bogus.Tools.Analyzer`
7. Place the `Bogus.Premium.LicenseKey` file anywhere along your project path as outlined in [Method 1](#method-1-licensekey-file-recommended).

That's it!

***NOTE:*** If you're using **Visual Studio Code** on **Linux**, read below for an extra configuration step.

:warning: **For Linux Visual Studio Code Users Only** :warning:

If you're running **Visual Studio Code** on **Linux**:

8. You'll need to install a [full version of **Mono** here][101] `v5.20.1` or higher.
    * `apt install mono-devel`

The reason is **VS Code**'s **OmniSharp** plugin for **Linux** ships with an *embedded* version of **Mono** that is not fully complete. When a full version of **Mono** is installed on **Linux**, **OmniSharp** will use the full version installed on the system; not the *embedded* incomplete **Mono** shipped with the extension.


Frequently asked questions
------
### What am I buying?
You are buying the ability to use the premium **NuGet** packages that extend **Bogus** with extra datasets and features. Premium licenses are billed annually/yearly per developer.

### What is the buying process?
Click [**here**](https://www.bitarmory.com/bogus) and enter your information. Instructions to get your license key to activate the premium features will be emailed and are outlined above.

### How many licenses do I need to buy?
A license is required for each developer on the team that uses **Bogus Premium** **NuGet** packages and tools.

If you have a large development team or you don't want to manage per developer licenses and prefer a site license that will cover all developers in a company. Contact [bchavez@bitarmory.com](mailto:bchavez@bitarmory.com) or [keybase.io/bchavez](https://keybase.io/bchavez) for more information.

### How long does a license last for?
Your license lasts for **one** year beginning at the time of purchase. License renewal is necessary to continue using **Bogus**' premium features and datasets. You will be billed annually unless you cancel ahead of time before your renewal date. If you need help canceling your premium license subscription, contact [bchavez@bitarmory.com](mailto:bchavez@bitarmory.com) or [keybase.io/bchavez](https://keybase.io/bchavez). Canceled or revoked licenses are enforced by **NuGet** package updates.

### Can I use my license on a build agent?
As long as you hold an **active** and **paid** license, you can use your existing license on any number of build agents.

<!--
### Can I view the EULA?
Yes, you can view the End User License Agreement.-->

### Additional questions
Contact Brian via [email](mailto:bchavez@bitarmory.com) (bchavez@bitarmory.com) or [keybase.io/bchavez](https://keybase.io/bchavez) with any questions you have about purchasing **Bogus Premium**.