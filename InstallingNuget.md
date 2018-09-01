This page describes how to install the RAMvader library by using the NuGet package manager, which is currently the most recommended way to install and use the library in your projects. Installing NuGet packages can be accomplished in a number of different ways.

Each of the following sections will describe a one way of installing the RAMvader library in your project, each with their own advantages and disadvantages. Consider all of the options, and choose whichever option you like most.

# Option #1: Visual Studio Package Manager UI #

To install the package through Visual Studio's Package Manager UI, open up your project in Visual Studio, right click your project's name in Solution Explorer and select **Manage NuGet Packages**, as illustrated in the figure below.

![Open Package Manager UI in Visual Studio.](https://raw.githubusercontent.com/vinicius-ras/ramvader/gh-pages/wiki/InstallingNuget/install-nuget-package-ui-1.png)

The Package Manager UI window will then be opened, as shown in the figure below. In this window, select the **Browse** tab (1) to look for online packages, type the name of this library in the searchbox (2), and search for the library ("RAMvader"). Select the found library from the list (3), and then you will have the option to select the version to be installed, and then click the **Install** button (4).

![Install the library through Package Manager UI in Visual Studio.](https://raw.githubusercontent.com/vinicius-ras/ramvader/gh-pages/wiki/InstallingNuget/install-nuget-package-ui-2.png)




# Option #2: Visual Studio Package Manager Console #

Visual studio also offers a Powershell console which can be used to manage NuGet packages: the **Package Manager Console**. It can be accessed through the **Tools > NuGet Package Manager > Package Manager Console** menu command.

Once the console is open, please ensure that the project you wish to install the library on is currently selected in the combobox on the superior-right corner of the **Package Manager Console** - the project selected in that box is the one whose packages are being managed in the console. The figure below illustrates the **Package Manager Console**.

![Install the library through Package Manager UI in Visual Studio.](https://raw.githubusercontent.com/vinicius-ras/ramvader/gh-pages/wiki/InstallingNuget/install-nuget-package-console.png)

You can then use the `Install-Package RAMvader` command to install the library.





# Option #3: Other CLI Tools #

There are also two other Command Line Interface tools which can be used to install the package: the DotNet CLI and the NuGet CLI. These tools will not be covered in this document, but the procedures and refereces for NuGet package installation through these tools can be found in:

* DotNet CLI: click [here](https://docs.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-using-the-dotnet-cli).
* NuGet CLI: click [here](https://docs.microsoft.com/en-us/nuget/tools/cli-ref-install).
