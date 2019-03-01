# Version management

DOs:
- Use exclusively the `.csproj`'s `Version` attribute to manage package, assembly, or any other versions.
- Use `<GenerateAssemblyInfo>true</GenerateAssemblyInfo>`

DON'Ts:
- Don't use `PackageVersion`, `AssemblyVersion`, `AssemblyFileVersion`,`AssemblyInformationalVersion`, `VersionSuffix`, `VersionPrefix` (neither in the `.csproj` nor in the `AssemblyInfo.cs`)
- Don't use `GenerateAssemblyXYZ` attributes in `.csproj` (e.g. `GenerateAssemblyTitleAttribute`)
- Don't put any version or package information into `AssemblyInfo.cs`

To learn more about the purpose of the various attributes, read:
- https://andrewlock.net/version-vs-versionsuffix-vs-packageversion-what-do-they-all-mean/#fileversion

The `Version` attribute gets propagated to all other version numbers (unless overridden). In case you think you need more granular settings for your project, always contact developerscommunity@kentico.com.

## AppVeyor
In Kentico's .NET projects (such as [delivery-sdk-net](https://github.com/Kentico/delivery-sdk-net), [content-management-sdk-net](https://github.com/Kentico/content-management-sdk-net), or [recommender-sdk-net](https://github.com/Kentico/recommender-sdk-net)) we **don't store a version number anywhere in the source files**.

The version of a release is determined by a [tag version](https://help.github.com/en/articles/creating-releases). In general. We use the following piece of a PowerShell code to create a `Directory.build.props` file:
`"<Project><PropertyGroup><Version>$($ENV:APPVEYOR_BUILD_VERSION)</Version></PropertyGroup></Project>" | out-file "Directory.build.props"` to set the version globally during the build time.

## Directory.build.props
This file let's you set shared properties for multiple `.csproj` files. It's automatically being picked up by MSBuild during build. It's a good idea to use this file for attributes such as `<RepositoryUrl>`, `<IncludeSymbols>`, `<SymbolPackageFormat>`, or `<GenerateDocumentationFile>` that you typically want to manage in one place for the whole repository.

If you decide to use this file for version management, make sure you use AppVeyor's [.NET Core `.csproj` file patching](https://www.appveyor.com/docs/build-configuration/#net-core-csproj-files-patching) and add `;**\*.props;` so that AppVeyor can find it.

## AssemblyInfo.cs
In case you'll ever need to manage version numbers in this file, turn on the [AssemblyInfo patching](https://www.appveyor.com/docs/build-configuration/#assemblyinfo-patching) in AppVeyor.

In case you want to get rid of the `AssemblyInfo.cs` completely and the only thing stopping you are the `InternalsVisibleToAttribute`s for tests, then you can [move them to `.csproj` or `.props` file](https://stackoverflow.com/a/49978185/1332034):

```xml
<ItemGroup>
    <AssemblyAttribute Include="System.Runtime.CompilerServices.InternalsVisibleTo">
      <_Parameter1>$(MSBuildProjectName).Test</_Parameter1>
    </AssemblyAttribute>
</ItemGroup>
```


## SourceLink & Symbol publishing
It's mandatory for Kentico's .NET projects to have [SourceLink](https://github.com/dotnet/sourcelink/) enabled. This is the recommended configuration:

```xml
<Project Sdk="Microsoft.NET.Sdk">
 <PropertyGroup>
    <PublishRepositoryUrl>true</PublishRepositoryUrl>
    <EmbedUntrackedSources>true</EmbedUntrackedSources>
    <IncludeSymbols>true</IncludeSymbols>
    <SymbolPackageFormat>snupkg</SymbolPackageFormat>
  </PropertyGroup>
  <ItemGroup>
      <PackageReference Include="Microsoft.SourceLink.GitHub" Version="1.0.0-*" PrivateAssets="All"/>
  </ItemGroup>
</Project>
```

## Documentation generation
Always use `<GenerateDocumentationFile>true</GenerateDocumentationFile>`. Don't use the `<DocumentationFile>` attribute if not necessary.

## Repository & package metadata
The following attributes are required:
```xml
<PropertyGroup>
  <Authors>Kentico Software</Authors>
  <Product>Kentico Cloud</Product>
  <Copyright>© 2019 Kentico Software. All rights reserved.</Copyright>
  <Description>✏️</Description>
  <PackageLicenseExpression>MIT</PackageLicenseExpression>
  <PackageProjectUrl>https://github.com/Kentico/✏️</PackageProjectUrl>
  <PackageIconUrl>https://github.com/Kentico/Home/blob/master/images/logo_nuget.png?raw=true</PackageIconUrl>
  <RepositoryUrl>https://github.com/Kentico/✏️.git</RepositoryUrl>
</PropertyGroup>
```

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/Home/wiki/Kentico's-best-practices-for-.csproj-files?pixel)