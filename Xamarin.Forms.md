# What Is Xamarin.Forms?

Xamarin.Forms is a feature that comes with Xamarin. It provides a cross-platform UI library that includes everything needed for mobile apps, including a animation APIs, dependency service, messaging center and more.

# Who Xamarin.Forms is for
Xamarin.Forms is for developers with the following goals:
* Share UI layout and design across platforms.
* Share code, test and business logic across platforms.
* Write cross-platform apps in C# with Visual Studio.


# How Xamarin.Forms works
![](https://docs.microsoft.com/en-us/xamarin/get-started/what-is-xamarin-forms-images/xamarin-forms-architecture.png)
Xamarin.Forms provides a consistent API for creating UI elements across platforms. This API can be implemented in either XAML or C# and supports databinding for patterns such as Model-View-ViewModel (MVVM).

At runtime, Xamarin.Forms utilizes platform renderers to convert the cross-platform UI elements into native[1] controls on Android, iOS and UWP. The allows developers to get native look, feel and performance while realizing the benefits of code sharing across platforms.

Xamarin.Forms applications typically consist of a shared .NET Standard library and individual platform projects. The shared library contains the XAML or C# views and any business logic such as services, models or other code. The platform projects contain any platform-specific logic or packages the application requires.

[1] Native means compiled in the phone's language, as opposed to HTML/JavaScript with a wrapper that opens a browser without bars to look like a mobile app. Xamarin binds to the underlying libraries on the phone ("bound" as if compiled together).

# Xamarin.Forms Requirements

_Platform and development system requirements for Xamarin.Forms_

### Target platforms

Xamarin.Forms applications can be written for the following operating systems:

* iOS 9 or higher.
* Android 4.4 (API 19) or higher (more details). However, Android 5.0 (API 21) is recommended as the minimum API. This ensures full compatibility with all the Android support libraries, while still targeting the majority of Android devices.
* Windows 10 Universal Windows Platform.

### Additional platform support

Visit [Xamarin.Forms GitHub](https://github.com/xamarin/Xamarin.Forms/wiki/Platform-Support) for information regarding the status of the following platforms:
* Samsung Tizen
* macOS
* GTK#
* WPF

### Android

You should have the latest Android SDK Tools and Android API platform installed. You can update to the latest versions using the [Android SDK Manager](https://docs.microsoft.com/en-us/xamarin/android/get-started/installation/android-sdk).

Additionally the target/compile version for Android projects **must** be seet to _Use latest installed platform_. However the minimum version can be set to API 19 so you can continue to support devices that use Android 4.4 and newer. These values are set in the **Project Options**

## Development system requirements

Xamarin.Forms apps can be developed on macOS and Windows. However, Windows and Visual Studio are required to produce Windows versions of the app.

## Mac System requirements

You can use Visual Studio for Mac to develop Xamarin.Forms apps on macOS High Sierra (10.13) or newer. To develop iOS apps, we recommend having at least the iOS 10 SDK and Xcode 9 installed. 

## Windows system requirements

Xamarin.Forms apps for iOS and Android can be built on any Windows installation that supports Xamarin development. This requires Visual Studio 2017 or newer running on Windows 7 or higher. A networked Mac is required for iOS development.

### Universal Windows Platform (UWP)

Developing Xamarin.Forms apps for UWP requires:
* Windows 10 (latest version recommended, Fall Creators minimum)
* Visual Studio 2019 recommended (Visual Studio 2017 version 15.8 minimum)
* [Windows 10 SDK](https://dev.windows.com/downloads/windows-10-sdk)
* Knowledge of C#.
* (optional) A paired Mac to build the application on iOS

You can [add a Universal Windows Platform (UWP) App](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/platform/windows/installation/index) to an existing Xamarin.Forms solution at any time.


## Deprecated platforms

These platforms are not supported when using Xamarin.Forms 3.0 or newer:\
* _Windows 8.1 / Windows Phone 8.1 WinRT_
* _Windows Phone 8 Silverlight_

# ** NUGET**

An essential tool for any modern development platform is a mechanism through which developers can create, share, and consume useful code. Often such code is bundled into "packages" that contain compiled code (as DLLs) along with other content needed in the projects that consume these packages.

For .NET (including .NET Core), the Microsoft-supported mechanism for sharing code is NuGet, which defines how packages for .NET are created, hosted, and consumed, and provides the tools for each of those roles.
Put simply, a NuGet package is a single ZIP file with the .nupkg extension that contains compiled code (DLLs), other files related to that code, and a descriptive manifest that includes information like the package's version number. Developers with code to share create packages and publish them to a public or private host. Package consumers obtain those packages from suitable hosts, add them to their projects, and then call a package's functionality in their project code. NuGet itself then handles all of the intermediate details.
Because NuGet supports private hosts alongside the public nuget.org host, you can use NuGet packages to share code that's exclusive to an organization or a work group. You can also use NuGet packages as a convenient way to factor your own code for use in nothing but your own projects. In short, a NuGet package is a shareable unit of code, but does not require nor imply any particular means of sharing.

### The flow of packages between creators, hosts, and consumers -
In its role as a public host, NuGet itself maintains the central repository of over 100,000 unique packages at nuget.org. These packages are employed by millions of .NET/.NET Core developers every day. NuGet also enables you to host packages privately in the cloud (such as on Visual Studio Team Services), on a private network, or even on just your local file system. By doing so, those packages are available to only those developers that have access to the host, giving you the ability to make packages available to a specific group of consumers. The options are explained on Hosting your own NuGet feeds. Through configuration options, you can also control exactly which hosts can be accessed by any given computer, thereby ensuring that packages are obtained from specific sources rather than a public repository like nuget.org.
Whatever its nature, a host serves as the point of connection between package creators and package consumers. Creators build useful NuGet packages and publish them to a host. Consumers then search for useful and compatible packages on accessible hosts, downloading and including those packages in their projects. Once installed in a project, the packages' APIs are available to the rest of the project code.

### Package targeting compatibility -
A "compatible" package means that it contains assemblies built for at least one target .NET framework that's compatible with the consuming project's target framework. Developers can create packages that are specific to one framework, as with UWP controls, or they can support a wider range of targets. To maximize a package's compatibility, developers target .NET Standard, which all .NET and .NET Core projects can consume. This is the most efficient means for both creators and consumers, as a single package (usually containing a single assembly) works for all consuming projects.
Package developers who require APIs outside of .NET Standard, on the other hand, create separate assemblies for the different target frameworks they want to support and include all of those assemblies in the same package (which is called "multi-targeting"). When a consumer installs such a package, NuGet extracts only those assemblies that are needed by the project. This minimizes the package's footprint in the final application and/or assemblies produced by that project. A multi-targeting package is, of course, more difficult for its creator to maintain.
Note
Targeting .NET Standard supercedes the previous approach of using various portable class library (PCL) targets. This documentation therefore focuses on creating packages for .NET Standard.

### NuGet tools
In addition to hosting support, NuGet also provides a variety of tools used by both creators and consumers. See Installing NuGet client tools for how to obtain specific tools.
As you can see, the NuGet tools you work with depend greatly on whether you're creating, consuming, or publishing packages, and the platform on which you're working. Package creators are typically also consumers, as they build on top of functionality that exists in other NuGet packages. And those packages, of course, may in turn depend on still others.
For more information, start with the Package creation workflow and Package consumption workflow articles.

### Managing dependencies -
The ability to easily build on the work of others is one of most powerful features of a package management system. Accordingly, much of what NuGet does is managing that dependency tree or "graph" on behalf of a project. Simply said, you need only concern yourself with those packages that you're directly using in a project. If any of those packages themselves consume other packages (which can, in turn, consume still others), NuGet takes care of all those down-level dependencies.

### Tracking references and restoring packages -
Because projects can easily move between developer computers, source control repositories, build servers, and so forth, it's highly impractical to keep the binary assemblies of NuGet packages directly bound to a project. Doing so would make each copy of the project unnecessarily bloated (and thereby waste space in source control repositories). It would also make it very difficult to update package binaries to newer versions as updates would have to be applied across all copies of the project.

NuGet instead maintains a simple reference list of the packages upon which a project depends, including both top-level and down-level dependencies. That is, whenever you install a package from some host into a project, NuGet records the package identifier and version number in the reference list. (Uninstalling a package, of course, removes it from the list.) NuGet then provides a means to restore all referenced packages upon request, as described on Package restore.
With only the reference list, NuGet can then reinstall—that is, restore—all of those packages from public and/or private hosts at any later time. When committing a project to source control, or sharing it in some other way, you include only the reference list and exclude any package binaries (see Packages and source control.)

The computer that receives a project, such as a build server obtaining a copy of the project as part of an automated deployment system, simply asks NuGet to restore dependencies whenever they're needed. Build systems like Visual Studio Team Services provide "NuGet restore" steps for this exact purpose. Similarly, when developers obtain a copy of a project (as when cloning a repository), they can invoke command like nuget restore (NuGet CLI), dotnet restore (dotnet CLI), or Install-Package (Package Manager Console) to obtain all the necessary packages. Visual Studio, for its part, automatically restores packages when building a project (provided that automatic restore is enabled, as described on Package restore).
Clearly, then, NuGet's primary role where developers are concerned is maintaining that reference list on behalf of your project and providing the means to efficiently restore (and update) those referenced packages. This list is maintained in one of two package management formats, as they're called:
•	packages.config: (NuGet 1.0+) An XML file that maintains a flat list of all dependencies in the project, including the dependencies of other installed packages. Installed or restored packages are stored in a packages folder.
•	PackageReference (or "package references in project files") | (NuGet 4.0+) Maintains a list of a project's top-level dependencies directly within the project file, so no separate file is needed. An associated file, obj/project.assets.json, is dynamically generated to manage the overall dependency graph of the packages that a project uses along with all down-level dependencies. PackageReference is always used by .NET Core projects.
Which package management format is employed in any given project depends on the project type, and the available version of NuGet (and/or Visual Studio). To check what format is being used, simply look for packages.config in the project root after installing your first package. If you don't have that file, look in the project file directly for a <PackageReference> element.

When you have a choice, we recommend using PackageReference. packages.config is maintained for legacy purposes and is no longer under active development.
Tip
Various nuget.exe CLI commands, like nuget install, do not automatically add the package to the reference list. The list is updated when installing a package with the Visual Studio Package Manager (UI or Console), and with dotnet.exe CLI.

### What else does NuGet do?
So far you've learned the following characteristics of NuGet:
•	NuGet provides the central nuget.org repository with support for private hosting.
•	NuGet provides the tools developers need for creating, publishing, and consuming packages.
•	Most importantly, NuGet maintains a reference list of packages used in a project and the ability to restore and update those packages from that list.

To make these processes work efficiently, NuGet does some behind-the-scenes optimizations. Most notably, NuGet manages a package cache and a global packages folder to shortcut installation and reinstallation. The cache avoids downloading a package that's already been installed on the machine. The global packages folder allows multiple projects to share the same installed package, thereby reducing NuGet's overall footprint on the computer. The cache and global packages folder are also very helpful when you're frequently restoring a larger number of packages, as on a build server. For more details on these mechanisms, see Managing the global packages and cache folders.
Within an individual project, NuGet manages the overall dependency graph, which again includes resolving multiple references to different versions of the same package. It's quite common that a project takes a dependency on one or more packages that themselves have the same dependencies. Some of the most useful utility packages on nuget.org are employed by many other packages. In the entire dependency graph, then, you could easily have ten different references to different versions of the same package. To avoid bringing multiple versions of that package into the application itself, NuGet sorts out which single version can be used by all consumers. (For more information, see Dependency Resolution.)
Beyond that, NuGet maintains all the specifications related to how packages are structured (including localization and debug symbols) and how they are referenced (including version ranges and pre-release versions.) NuGet also provides various APIs to work with its services programmatically, and provides support for developers who write Visual Studio extensions and project templates.

# SDK

A software development kit (SDK or devkit) is typically a set of software development tools that allows the creation of applications for a certain software package, software framework, hardware platform, computer system, video game console, operating system, or similar development platform.[1][2][3] To enrich applications with advanced functionalities, advertisements,[4] push notifications,[5] and more, most app developers implement specific software development kits. Some SDKs are critical for developing a platform-specific app. For example, the development of an Android app on Java platform requires a Java Development Kit, for iOS apps the iOS SDK, and for Universal Windows Platform the .NET Framework SDK. There are also SDKs that are installed in apps to provide analytics and data about application activity; prominent creators of these types of SDKs include Google,[6] InMobi,[7] and Facebook.[8]

### Details
An SDK can take the form of a simple implementation of one or more application programming interfaces (APIs)[3] in the form of on-device libraries to interface to a particular programming language, or it may be as complex as hardware-specific tools that can communicate with a particular embedded system.[9] Common tools include debugging facilities and other utilities, often presented in an integrated development environment (IDE).[10] SDKs may also include sample code and technical notes or other supporting documentation such as tutorials to help clarify points made by the primary reference material.[11][12]

SDKs often include licenses that make them unsuitable for building software intended to be developed under an incompatible license. For example, a proprietary SDK is generally incompatible with free software development, while a GPL-licensed SDK could be incompatible with proprietary software development, all particularly for legal reasons.[13][14] However, SDKs built under the GNU Lesser General Public License (LGPL) are typically safe for proprietary development.[15]
The average Android mobile app implements 15.6 separate SDKs, with gaming apps implementing on average 17.5 different SDKs.[16] The most popular SDK categories for Android mobile apps are analytics and advertising.[16]

SDKs can be unsafe (because they are implemented within apps, but yet run separate code). Malicious SDKs (with honest intentions or not) can violate users' data privacy, damage app performance, or even cause apps to be banned from Google Play or iTunes.[17] New technologies allow app developers to control and monitor client SDKs in real time.
Providers of SDKs for specific systems or subsystems sometimes substitute a more specific term instead of software. For instance, both Microsoft[18] and Citrix[19] provide a driver development kit (DDK) for developing device drivers.



## Entitlements and provisioning
The Entitlements.plist file is used to specify entitlements and is used to sign the application bundle.

However, some additional provisioning is required to ensure that the app is code signed correctly. The provisioning profile used must contain an App ID that has the required capability enabled. For information on how to do this, refer to the Working with Capabilities guide.

The Entitlements.plist file helps fill in the correct properties for an application using capabilities, but it can't generate a provisioning profile as it is not linked to an Apple developer account. You will still need to generate a provisioning profile using the developer portal to deploy and distribute the application.

## Application delegate
In iOS, the Application Delegate class handles system events; this class lives inside AppDelegate.cs. The AppDelegate class manages the application Window. The Window is a single instance of the UIWindow class that serves as a container for the user interface. By default, an application gets only one Window onto which to load its content, and the Window is attached to a Screen (single UIScreen instance) that provides the bounding rectangle matching the dimensions of the physical device screen.

The AppDelegate is also responsible for subscribing to system updates about important application events such as when the app finishes launching or when memory is low.

The template code for the AppDelegate is presented below:

```C#
using System;
using Foundation;
using UIKit;

namespace Phoneword_iOS
{

    [Register ("AppDelegate")]
    public partial class AppDelegate : UIApplicationDelegate
    {
        public override UIWindow Window {
            get;
            set;
        }

        ...
    }
}
```
Once the application has defined its Window, it can begin loading the user interface.


## iOS Packages 
* The packages directory contains ready-made NuGet packages.

* NuGet Packages are: nuget.org. NuGet is a free and open-source package manager designed for the Microsoft development platform (formerly known as NuPack). Since its introduction in 2010, NuGet has evolved into a larger ecosystem of tools and services. NuGet is distributed as a Visual Studio extension.

* Put simply, a NuGet package is a single ZIP file with the .nupkg extension that contains compiled code (DLLs), other files related to that code, and a descriptive manifest that includes information like the package's version number. Developers with code to share create packages and publish them to a public or private host. Package consumers obtain those packages from suitable hosts, add them to their projects, and then call a package's functionality in their project code. NuGet itself then handles all of the intermediate details.

* Because NuGet supports private hosts alongside the public nuget.org host, you can use NuGet packages to share code that's exclusive to an organization or a work group. You can also use NuGet packages as a convenient way to factor your own code for use in nothing but your own projects. In short, a NuGet package is a shareable unit of code, but does not require nor imply any particular means of sharing.

* NuGet provides the central nuget.org repository with support for private hosting. NuGet provides the tools developers need for creating, publishing, and consuming packages. Most importantly, NuGet maintains a reference list of packages used in a project and the ability to restore and update those packages from that list.

Why use XAML?

XAML stands for eXtensible Application Markup Language (XAML), and it is a language created by Microsoft specifically to create user interface definitions. In this video, we'll discuss the benefits of XAML and compare Xamarin.Forms XAML to other Microsoft platforms.

Xamarin.Forms XAML vs. MS XAML

Xamarin.Forms XAML is based on the Microsoft 2009 XAML specification; however, this only defines the syntax of the language. Just like WPF, Silverlight, UWP, and Windows Workflow - all of which use XAML, the things you declare in the XAML will change. This means that the layout panels and controls are unique to Xamarin.Forms. This video gives a brief history of XAML and then summarizes some differences between the UWP and Xamarin.Forms implementations.

What is the XAML Standard?

In May 2017, Microsoft announced the XAML Standard initiative. This is a standards-based effort to unify the XAML dialects across all the XAML-based technologies including UWP and Xamarin.Forms.

XAML Standard is a specification that defines a common vocabulary which all the platforms will use. This includes a standard set of controls and XAML features which you will be able to leverage across all of the platforms which support the standard. This will allow you to write a XAML version of a UI page and have it be shared across UWP and Xamarin.Forms. For example, you could define a Settings.xaml page, where you have some text, toggle switches and some buttons. You'd only need to design and create one XAML file to describe this UI and it could be used everywhere.

It's important to understand that this is just a specification which the frameworks will conform to; you can continue to use the same UI controls you have always used in both frameworks even after the standard is implemented.

The XAML Standard v1 draft spec is being defined as open source and is expected to be finalized by the end of 2017. Until it is completed and implemented by each platform, you will need to use the specific controls defined by Xamarin.Forms.

Markup extensions

Much of your XAML definition will be known at compile time; we often know where elements should be positioned and what colors and fonts will be used, and we either set literal values onto the properties, or we let the platform make those decisions for us. However, sometimes we want to set a property value to something that cannot be determined at compile time; a value that can only be known when the program is running. In these cases, we need to use an object that can provide a value to XAML at runtime. Microsoft has defined the Markup Extension for that purpose.

Platform-specific values in XAML

You will often need to fine-tune your UI for each platform. The Device.OS property lets you select a unique value for each platform. The OnPlatform class is part of the Xamarin.Forms infrastructure. It lets you specify values to be used on iOS, Android, and Windows; it then automatically selects the correct value at runtime based on the executing platform.

Reusing XAML views

If you ever find yourself copying-pasting XAML, you might want to consider packaging your XAML and the associated code-behind into a unit that you can reuse on other pages or other applications.

Here we will look at a built-in control, the ContentView to achieve this. A ContentView is a reusable XAML block, which can then be included on one or more screens. It is similar to a UserControl in the Windows world, or a Fragment in Android. ContentView works very much like ContentPage – it consists of a XAML markup file which describes the UI fragment you are building, and an associated code behind file where you can interact with that UI. The difference is this isn't a complete page – it's just a part of the page. You can include custom properties and events in the ContentView to allow the consumer of the view to customize the information or receive updates in the form of events.

# Assets
There are several ways that image assets are used inside an iOS app. From simply displaying an image as part of an app's UI to, assigning it to a UI control such as a UIButton or UIImageView, to providing icons and launch screens, Xamarin.iOS makes it easy to add great artwork to an iOS app in the following ways:

* Resolution Independent Images – Use iOS's built-in support for working with images across different device resolutions and types (iPhone, iPad, etc.).
* Asset Catalog Image Sets - Use Asset Catalog Image Sets to manage and group all version of a given image asset required by an app.
* Images in the iOS Designer - Use the iOS Designer to set images for controls.
* Images in Code – Use the UIImage class's methods to load and work with image assets and assign them to UI controls in C# code.
* Application Icon - Define the app icon required by every iOS app. This is the icon that the user will tap from the iOS home screen to launch the app. Additionally, this icon is used by Game Center, if applicable.
* Spotlight Icon - Define the app's Spotlight icon. Whenever the user enters the name of an app in a Spotlight Search, this icon is displayed.
* Settings Icon - Define the app's Settings icon. If the user enters the Settings app on their iOS device, this icon will be displayed at the end of the Settings list for the app.
* Launch Screens - Define the app's Launch Screen. After the user taps the app icon and before the first view appears, a blank screen will be shown. Fortunately, iOS includes support for displaying an image in place of the blank screen by using a Storyboard.
* iTunes Icon - Provide an iTune icon. If using the Ad-Hoc method of delivering an app (either for corporate users or for beta testing on real devices), the developer also needs to include a 512x512 and a 1024x1024 image that will be used to represent the app in iTunes.

* Document Icons - Use an image as an icon for any specific document type that a Xamarin.iOS app supports or creates.

There are several considerations that should be taken into account when creating image assets for an iOS app, as well as several places where those assets will be used. Each of these have an affect on not only how many image assets will be required, but how those assets are created. The following topics cover the types of images assets that will be required, how those assets are included in the application's bundle and how the image assets are consumed to provide the required functionality:

#Android References
Java has by default 4 types of references: strong, soft, weak and phantom.

Strong reference: strong references are the ordinary references in Java. Anytime we create a new object, a strong reference is by default created. For example, when we do:

MyObject object = new MyObject();
A new object MyObject is created, and a strong reference to it is stored in object. Easy so far, are you still with me? Well, now more interesting things are coming. This object is strongly reachable — that means, it can be reached through a chain of strong references. That will prevent the Garbage Collector of picking it up and destroy it, which is what we mostly want. But now, let´s see an example where this can play against us.

WeakReference: a weak reference is a reference not strong enough to keep the object in memory. If we try to determine if the object is strongly referenced and it happened to be through WeakReferences, the object will be garbage-collected.
Note a main difference now: the Activity within the inner class is now referenced as follows:

private WeakReference<MainActivity> mainActivity;
What will happen here? When the Activity stops existing, since it is hold through the means of a WeakReference, it can be collected. Therefore no memory leaks will happen.

SoftReference: think of a SoftReference as a stronger WeakReference. Whereas a WeakReference will be collected immediately, a SoftReference will beg to the GC to stay in memory unless there is no other option. The Garbage Collector algorithms are really thrilling and something you can dive in for hours and hours without getting tired. But basically, they say “I will always reclaim the WeakReference. If the object is a SoftReference, I will decide what to do based on the ecosystem conditions”. This makes a SoftReference very useful for the implementation of a cache: as long as the memory is plenty, we do not have to worry of manually removing objects. If you want to see an example in action, you can check this example of a cache implemented with SoftReference.

PhantomReference: Ah, PhantomReferences! I think I can count on the fingers of one hand how often I saw them used in a production environment. An Object that has only being referenced through a PhantomReference them can be collected whenever the Garbage Collector wants. No further explanations, no “call me back”. This makes it hard to characterise. Why would we like to use such a thing? Are the other ones not problematic enough? Why did I choose to be a programmer? PhantomReference can be used exactly to detect when an object has been removed from memory. Being fully transparent, I recall two occasions when I had to use a PhantomReference in my entire professional career. So do not get stressed if they are hard to understand now.
User interface
There are two techniques to create user interfaces in Xamarin.Forms:

Create the user-interface entirely with C# source code.
Extensible Application Markup Language (XAML), a declarative markup language that is used to describe user interfaces.
The same results can be achieved regardless of which method you use (and both are explained below). For more information about Xamarin.Forms XAML, see XAML Basics.

Images in apps should serve a purpose, since the screen size is small and they are a larger item to load in an app. Making sure that your app is effective with images that they use is a huge part of the design beforehand of the app.

# User interface
There are two techniques to create user interfaces in Xamarin.Forms:

* Create the user-interface entirely with C# source code.
* Extensible Application Markup Language (XAML), a declarative markup language that is used to describe user interfaces.
 The same results can be achieved regardless of which method you use
## Views and layouts
 There are four main control groups used to create the user interface of a Xamarin.Forms application.

* Pages – Xamarin.Forms pages represent cross-platform mobile application screens. 
* Layouts – Xamarin.Forms layouts are containers used to compose views into logical structures. 
* Views – Xamarin.Forms views are the controls displayed on the user interface, such as labels, buttons, and text entry boxes. 
* Cells – Xamarin.Forms cells are specialized elements used for items in a list, and describe how each item in a list should be drawn.
At runtime, each control will be mapped to its native equivalent, which is rendered on the screen.

Controls are hosted inside of a layout. The StackLayout class – a commonly used layout used layout

## DESIGN PRINCIPLES
When designing for user interfaces, these are some general design rules that are recommended to be followed for effective user interface design.

### Aesthetic Integrity
This means that apps should have a relevant design to its function. A banking app should have a professional and clean layout as to imply security and a serious tone. 

### Consistency
A design should utilize the same types of elements throughout the interface. For example, buttons should all have the same shape so that the user knows what buttons look like.

### Direct Manipulation
Utilizing phone features such as rotation or accelerometers directly influences onscreen content. For example, rotating the phone resizes the content.

### Feedback
User interactions should give the user immediate feedback to encourage behavior and keep the user visually informed that something happened after they interacted on the interface. For example, button should tell the user that the button is clicked with an animation or direct effect. 

### Metaphors
Making the user interface look or feel like something that it is not. For example, a book app where you can read ebooks may utilize a page flip animation to simulate actually reading on a book, signifying that the interface can be used like a book.

### User Control
Putting choice in the user's hands when necessary. This keeps the user in control and comfortable when the app is running. For example, when deleting a document, asking the user if they are sure that they want to delete the app keeps the user in control of the app.


## PROPERTIES
## HOW TO USE APP.PROPERTIES
The Application class defines the Properties property as static. It also defines another property  Current, which returns the current, running instance of the Application as static.

Then to get at the Properties and all of the persistence that it provides, all one needs to do is access  App.Current.Properties anywhere in their Xamarin.Forms application to get at the persisted storage.

Essentially App.Current.Properties is a global variable, available everywhere. (Whether you should use it within view models, or deep in your app is an architectural question - which I'll leave up to you!)

* Reading Data
Reading data out of the App.Current.Properties dictionary is the same as reading out of any regular dictionary that you're already used to.

You want to first make sure the key exists in the dictionary - read the value out via the key if it does - then cast the value over to the type it should be.

string fullRecipe;

if (App.Current.Properties.Exists("ScrambledEggsRecipe"))
{
    fullRecipe = App.Current.Properties["ScrambledEggsRecipe"] as string;
}
Pretty straight forward.

* Writing Data
Again, much like reading data, writing data to the App.Current.Properties is the same as writing data to a normal dictionary.

First you'll want to see if the key already exists, if not, use the Add function of the IDictionary.

If the key does exist - then write over the top of the existing item.

```
string fullRecipe = "this is a delicious recipe that has been handed down through my family for years and years";

if (App.Current.Properties.Exists("ScrambledEggsRecipe"))
    App.Current.Properties["ScrambledEggsRecipe"] = fullRecipe;
else
    App.Current.Properties.Add("ScrambledEggsRecipe", fullRecipe);
```

Because the App.Current.Properties is defined as IDictionary<string,object> there is no need to case the fullRecipe variable to any other type.

* Saving Data
It should be noted that adding or updating an entry in the App.Current.Properties dictionary does not automatically persist it to permanent storage.

There are two ways to save data using the App.Current.Properties. The first is the Application object gives a function called SavePropertiesAsync(). This will force everything in the Properties dictionary to be written and is advisable to be called as soon as after something important is written to the dictionary.

The second way the Properties dictionary gets persisted is to let Xamarin.Forms automatically do it. In the OnSleep() function of the Application object - the contents of the Properties object will be persisted out. This means that whenever your app gets backgrounded, the contents of App.Current.Properties will be saved - this is a safety fall-back to make sure everything gets persisted and is there the next time your app is launched.

There are a couple of gotchas that you need to be aware of in order to make the App.Current.Properties persistence work for you - instead of you fighting it.

* Can Only Save Primitives - Or Can It?
Despite the face that App.Current.Properties is defined as IDictionary<string, object> ... it cannot take any object as a value.

It can only save primitive data types. You know, int, string, double ... and while that's all well and fine - and will probably serve most of your needs - especially if all you're using it for is user settings, what happens if you need it to save something a little more complex?

Luckily - there is something that is wonderful at representing an object as a primitive type ... or a  string ... and that is ... JSON!!

And through the wonderful library of JSON.Net - it's super easy to take any object graph, serialize it to JSON, and then persist it in the App.Current.Properties!!

So ... let's say instead of only having a string for a recipe above, we have a full object like the following:
```

public class Recipe 
{
    public string Id { get; set; }
    public string Directions { get; set; }
    public int CookTime { get; set; }
    public int NumberOfServings { get; set; }
}
```

Without JSON, I would be out of luck trying to put that into the App.Current.Properties dictionary. But with it... I can do something like this (assuming JSON.Net has been added as a reference to the project).
```

var recipe = new Recipe {
    Id = Guid.NewGuid().ToString(),
    Directions = "Super secret family recipe",
    CookTime = 5,
    NumberOfServings = 2
};

var recipeJson = JsonConvert.SerializeObject(recipe);

App.Current.Properties.Add(recipe.Id, recipeJson);
And now the App.Current.Properties is able to hold complex objects.
```

Of course, you don't want to replicate a whole database in here ... so you do need to be judicious in your use of this - but it is useful for a very limited needs.

* Watch Out While Debugging!
Another issue that you'll encounter is that while debugging the OnSleep() function will not get called if you hit Stop in the IDE.

This can lead to some frustration as to why some settings are present in App.Current.Properties when you think they should be there - especially if you are not currently in the process of debugging them - but rather working on something else and just expect those to work!

One way around it is to always call App.Current.SaveProperitesAsync() after every write ... or just be aware that hitting Stop in the debugger won't do the save.

Data binding automates this job, and renders the event handlers unnecessary. (The events are still necessary, however, because the data-binding infrastructure uses them.) Data bindings can be implemented either in code or in XAML, but they are much more common in XAML where they help to reduce the size of the code-behind file. By replacing procedural code in event handlers with declarative code or markup, the application is simplified and clarified.

One of the two objects involved in a data binding is almost always an element that derives from View and forms part of the visual interface of a page. The other object is either:
Another View derivative, usually on the same page.
An object in a code file.

In demonstration programs such as those in the DataBindingDemos sample, data bindings between two View derivatives are often shown for purposes of clarity and simplicity. However, the same principles can be applied to data bindings between a View and other objects. When an application is built using the Model-View-ViewModel (MVVM) architecture, the class with underlying data is often called a ViewModel.

Data bindings are explored in the following series of articles:
* Basic Bindings - Learn the difference between the data binding target and source, and see simple data bindings in code and XAML.
* Binding Mode - Discover how the binding mode can control the flow of data between the two objects.
* String Formatting - Use a data binding to format and display objects as strings.

## Data Binding

Data binding links 2 objects by connection of their specific properties.  When using data binding in code, the BindingContext property of each targeted object must be set as the same as the source object it is linking to.  The SetBinding method is then needed to call the target object to bind said object to the source object.  It must be ensured that the target property is bindable meaning it is a derivative of the BindableObjects property.  Xamarin.Forms documentations list the compatible properties that can be bound together.  

You can define data bindings to link properties of two views on the same page. In this case, you set the BindingContext of the target object using the x:Reference markup extension.

Here’s a XAML file that contains a Slider and two Label views, one of which is rotated by the Slider value and another which displays the Slider value:

```C#
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="XamlSamples.SliderBindingsPage"
             Title="Slider Bindings Page">

    <StackLayout>
        <Label Text="ROTATION"
               BindingContext="{x:Reference Name=slider}"
               Rotation="{Binding Path=Value}"
               FontAttributes="Bold"
               FontSize="Large"
               HorizontalOptions="Center"
               VerticalOptions="CenterAndExpand" />

        <Slider x:Name="slider"
                Maximum="360"
                VerticalOptions="CenterAndExpand" />

        <Label BindingContext="{x:Reference slider}"
               Text="{Binding Value, StringFormat='The angle is {0:F0} degrees'}"
               FontAttributes="Bold"
               FontSize="Large"
               HorizontalOptions="Center"
               VerticalOptions="CenterAndExpand" />
    </StackLayout>
</ContentPage>

```


## Invoking Asynchronous Methods
You can also invoke asynchronous methods by using Commands. This can be done by using the async and await keywords when you are specifying the Execute method:

```C#

DownloadCommand = new Command (async () => await DownloadAsync ());

```

Meaning that the DownloadAsync method is a Task and should be awaited:

```C#

async Task DownloadAsync ()
{
    await Task.Run (() => Download ());
}

void Download ()
{
    ...
}
```

##  Mobile development software lifecycle
* Inception: Requires a solid base for an idea.
* Design: the design aspect comes in the form of the UI/UX. Typically picturing how the app will be used is enough of a foundation to develop the UI.
* Development: This is where the bulk of the time will be spent, developing the actual application.
* Stabilization: there should be a generous allotted amount of time dedicated to this stage as there will be refinement.
* Deployment: Deployment may occur before the project has been polished. If it works, it can be deployed and have branches refined and then pushed to the master branch. 
### Stabilization
This period of testing may refer to functional bugs within the project, but is should also be analyzed from a UX standpoint--your app will seldom be used as you had hoped when presented to users for the first time. This is the time to take in feedback to refine usability and UX. There are 4 stages to stabilization that are key to a proper finalized release. 
1. Prototype: During this stage, the app is in the proof-of-concept stage, foundational functionality present, but plenty of bugs. It basically means having one path of success available rather than multiple. 
2. Alpha: Core functionality present. This means that it works how it should IF you don't try to break it. That being said, there will still be plenty of bugs. 
3. Beta: Light testing has been included. Attempts to break it have revealed bugs that are worth fixing sooner than others. 
4. Release Candidate: all functionality is complete and tested. Release it and set it free. 
###Of the 5 steps making up the lifecycle, stabilization is critical as most of the time will be spent between its levels. It is easy to get overwhelmed when you don't break the stages of testing down to manageable portions!

## Entry
In simple terms an Entry is a control that can edit a single line of text and should be used for collecting small discrete piece of information like usernames and passwords (although, it can really be used for anything, conventionally, this usage is recommended!).
The hierarchy of inheritance is Object>BindableObject > Element > NavigableElement > VisualElement > View > InputView > Entry.

A simple demo of creating a new username and password looks like so:

```XAML
View CreateLoginForm ()
{
  var usernameEntry = new Entry {Placeholder = "Username"};
  var passwordEntry = new Entry {
    Placeholder = "Password",
    IsPassword = true
  };
    
  return new StackLayout {
    Children = {
      usernameEntry,
      passwordEntry
    }
  };
}
```  
* Notice that IsPassword property is set to true. This creates an password-like input. 

### Some helpful Fields:
* IsPassword = covered above.
* CursorPosition = a bindable property!
* IsTextPredictionEnabled = true or false to enable. 


In XAML, the Entry tag is like HTML's <input />. _Placeholder_ is an attribute used as what is automatically shown in the input box when the application starts up. The attributes _TextChanged_ and _Completed_ are tied to event handlers with the same name so you can choose what occurs on the user interface when those are triggered. The text entered into an Entry is stored in a Text property which is how the user input can be accessed.

# Data Bindings to MVVM
Model-View-ViewModel: this pattern was designed for XAML.We're familiar with the View (the xaml interface), the model (underlying data), but rather than a controller, we have the ViewModel deals with data-binding between the interface and underlying data. This bindingcontext an instance of the ViewModel.Basically, it's a 2-way road of data binding: the data changes, then the view changes, the view changes, then data is updated. 
* A key take away from this model is the BindingContext. An example of a simple binding is: 

```XAML
<StackLayout BindingContext="{x:Static sys:DateTime.Now}" …>
```
What's happening here, is that we are "associating" the StackLayout for a XAML page with the current time (DateTime.Now). Basically, the stacklayout has access to it, ADDITIONALLY, all the children of a contextBound element will have access to the data that the parent was bound too. Short version of that: everything nested in the stacklayout will can "do stuff" with DateTime.Now, because their outer shell/parent has a contextbinding to it.

This is what it looks like: 
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:sys="clr-namespace:System;assembly=mscorlib"
             x:Class="XamlSamples.OneShotDateTimePage"
             Title="One-Shot DateTime Page">

    <StackLayout BindingContext="{x:Static sys:DateTime.Now}"
                 HorizontalOptions="Center"
                 VerticalOptions="Center">

        <Label Text="{Binding Year, StringFormat='The year is {0}'}" />
        <Label Text="{Binding StringFormat='The month is {0:MMMM}'}" />
        <Label Text="{Binding Day, StringFormat='The day is {0}'}" />
        <Label Text="{Binding StringFormat='The time is {0:T}'}" />

    </StackLayout>
</ContentPage>

```
* Notice in the code how the children, are using their parents contextBinding with {} and the keyword "Binding"!

#### In MainPage.xaml

``` XAML
<Entry Placeholder="Enter text"        
      TextChanged="OnEntryTextChanged"       
      Completed="OnEntryCompleted" />
```

#### In MainPage.xaml.cs
```XAML
void OnEntryTextChanged(object sender, TextChangedEventArgs e) {    
     string oldText = e.OldTextValue;     
     string newText = e.NewTextValue;  
} 

void OnEntryCompleted(object sender, EventArgs e) {     
     string text = ((Entry)sender).Text; 
}
```

## Adding the View Model

Now let's compare this example with an example that must be constantly updated, such as a clock. Instead of setting the BindingContext in XAML to the system  DateTime (which only happens once), we must set it to the ViewModel (which is a C# class separate from the View).

Here's the XAML VIEW:

```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:XamlSamples;assembly=XamlSamples"
             x:Class="XamlSamples.ClockPage"
             Title="Clock Page">

    <Label Text="{Binding DateTime, StringFormat='{0:T}'}"
           FontSize="Large"
           HorizontalOptions="Center"
           VerticalOptions="Center">
        <Label.BindingContext>
            <local:ClockViewModel />
        </Label.BindingContext>
    </Label>
</ContentPage>
```

Note the Label's BindingContext is set to local:ClockViewModel (below), which is part of the local namespace (xmlns:local="clr-namespace:XamlSamples"). Then the DateTime is bound to the Label's Text.

Here's the ViewModel. Note how it updates each second. How does this update get to the View? This ViewModel implements the INotifyPropertyChanged interface. When the Device.StartTimer triggers an update to the this.DateTime property, the class fires a PropertyChanged event. 

Back on the XAML side, the data binding mechanism has a handler attached to this PropertyChanged event. Notified, it updates the binding target (Label Text) with the new time value.


It’s also possible to access individual properties of the DateTime property of the ViewModel by separating the properties with periods:

```XAML

<Label Text="{Binding DateTime.Second, StringFormat='{0}'}" … >
```

VIEW MODEL

```C#
using System;
using System.ComponentModel;
using Xamarin.Forms;

namespace XamlSamples
{
    class ClockViewModel : INotifyPropertyChanged
    {
        DateTime dateTime;

        public event PropertyChangedEventHandler PropertyChanged;

        public ClockViewModel()
        {
            this.DateTime = DateTime.Now;

            Device.StartTimer(TimeSpan.FromSeconds(1), () =>
                {
                    this.DateTime = DateTime.Now;
                    return true;
                });
        }

        public DateTime DateTime
        {
            set
            {
                if (dateTime != value)
                {
                    dateTime = value;

                    if (PropertyChanged != null)
                    {
                        PropertyChanged(this, new PropertyChangedEventArgs("DateTime"));
                    }
                }
            }
            get
            {
                return dateTime;
            }
        }
    }
}
```

## Editor
In MainPage.xaml, use the code below to create an editor
```XAML
 <StackLayout Margin="20,35,20,20">
        <Editor Placeholder="Enter multi-line text here"
                HeightRequest="200" />
    </StackLayout>
```
Placeholder is the translucent text that shows as a hint to the user of what to write there and HeightRequest is how big/tall the box will be. This is like an HTML textarea, you can write multiple lines using the Editor.

The editor componenet has several other attributes. The `AutoSize` attribute determines the behavior for if the editor's size changes. AutoSize is automatically bound to when the text changes, so if the text is too big for the box, the size will automatically change. The `IsSpellCheckEnabled` Attribute determines if spell check should be enabled for the editor. The `IsPredictionEnabled` attribute determines if the editor should offer predictions. Another styling attribute would be the 'maxLength' attribute which you can set to give a max amount of characters in your component field. 

The editor component has several events. The `Completed` event is fired when the user has completed their text entry. The `TextChanged` event fires whenever the text in the editor is changed. The `Focused` and `Unfocused` events fire when the editor gains or loses focus. 


## Indexing a Page

You first have to create an AppLinkEntry that contains the metadata in order to index the page. You also need a deep link to return to the page when the indexed content in search results is selected by the user.

The next step is to register the AppLinkEntry instance to index it for searching.

The following code example demonstrates how to create an AppLinkEntry instance:

```C#
AppLinkEntry GetAppLink(TodoItem item)
{
    var pageType = GetType().ToString();
    var pageLink = new AppLinkEntry
    {
        Title = item.Name,
        Description = item.Notes,
        AppLinkUri = new Uri($"http://{App.AppName}/{pageType}?id={item.ID}", UriKind.RelativeOrAbsolute),
        IsLinkActive = true,
        Thumbnail = ImageSource.FromFile("monkey.png")
    };

    pageLink.KeyValues.Add("contentType", "TodoItemPage");
    pageLink.KeyValues.Add("appName", App.AppName);
    pageLink.KeyValues.Add("companyName", "Xamarin");

    return pageLink;
}
```

The AppLinkEntry instance contains a number of properties whose values are required to index the page and create a deep link. The Title, Description, and Thumbnail properties are used to identify the indexed content when it appears in search results. The IsLinkActive property is set to true to indicate that the indexed content is currently being viewed. The AppLinkUri property is a Uri that contains the information required to return to the current page and display the current TodoItem. The following example shows an example Uri for the sample application:

http://deeplinking/DeepLinking.TodoItemPage?id=2

This Uri contains all the information required to launch the deeplinking app, navigate to the DeepLinking.TodoItemPage, and display the TodoItem that has an ID of 2.

## Interactive MVVM
MVVM is quite often used with two-way data bindings for an interactive view based on an underlying data model.

Here’s a class named ```HslViewModel``` that converts a ```Color``` value into ```Hue```, ```Saturation```, and ```Luminosity``` values, and vice versa:
```C#
using System;
using System.ComponentModel;
using Xamarin.Forms;

namespace XamlSamples
{
    public class HslViewModel : INotifyPropertyChanged
    {
        double hue, saturation, luminosity;
        Color color;

        public event PropertyChangedEventHandler PropertyChanged;

        public double Hue
        {
            set
            {
                if (hue != value)
                {
                    hue = value;
                    OnPropertyChanged("Hue");
                    SetNewColor();
                }
            }
            get
            {
                return hue;
            }
        }

        public double Saturation
        {
            set
            {
                if (saturation != value)
                {
                    saturation = value;
                    OnPropertyChanged("Saturation");
                    SetNewColor();
                }
            }
            get
            {
                return saturation;
            }
        }

        public double Luminosity
        {
            set
            {
                if (luminosity != value)
                {
                    luminosity = value;
                    OnPropertyChanged("Luminosity");
                    SetNewColor();
                }
            }
            get
            {
                return luminosity;
            }
        }

        public Color Color
        {
            set
            {
                if (color != value)
                {
                    color = value;
                    OnPropertyChanged("Color");

                    Hue = value.Hue;
                    Saturation = value.Saturation;
                    Luminosity = value.Luminosity;
                }
            }
            get
            {
                return color;
            }
        }

        void SetNewColor()
        {
            Color = Color.FromHsla(Hue, Saturation, Luminosity);
        }

        protected virtual void OnPropertyChanged(string propertyName)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```
Changes to the ```Hue```, ```Saturation```, and ```Luminosity``` properties cause the ```Color``` property to change, and changes to ```Color``` causes the other three properties to change. This might seem like an infinite loop, except that the class doesn't invoke the ```PropertyChanged``` event unless the property has actually changed. This puts an end to the otherwise uncontrollable feedback loop.

The following XAML file contains a ```BoxView``` whose ```Color``` property is bound to the ```Color``` property of the ViewModel, and three ```Slider``` and three ```Label``` views bound to the ```Hue```, ```Saturation```, and ```Luminosity``` properties:
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:XamlSamples;assembly=XamlSamples"
             x:Class="XamlSamples.HslColorScrollPage"
             Title="HSL Color Scroll Page">
    <ContentPage.BindingContext>
        <local:HslViewModel Color="Aqua" />
    </ContentPage.BindingContext>

    <StackLayout Padding="10, 0">
        <BoxView Color="{Binding Color}"
                 VerticalOptions="FillAndExpand" />

        <Label Text="{Binding Hue, StringFormat='Hue = {0:F2}'}"
               HorizontalOptions="Center" />

        <Slider Value="{Binding Hue, Mode=TwoWay}" />

        <Label Text="{Binding Saturation, StringFormat='Saturation = {0:F2}'}"
               HorizontalOptions="Center" />

        <Slider Value="{Binding Saturation, Mode=TwoWay}" />

        <Label Text="{Binding Luminosity, StringFormat='Luminosity = {0:F2}'}"
               HorizontalOptions="Center" />

        <Slider Value="{Binding Luminosity, Mode=TwoWay}" />
    </StackLayout>
</ContentPage>
```
The binding on each ```Label``` is the default ```OneWay```. It only needs to display the value. But the binding on each ```Slider``` is ```TwoWay```. This allows the ```Slider``` to be initialized from the ViewModel. Notice that the ```Color``` property is set to ```Aqua``` when the ViewModel is instantiated. But a change in the ```Slider``` also needs to set a new value for the property in the ViewModel, which then calculates a new color.

![MVVM using Two-Way Data Bindings](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/data-bindings-to-mvvm-images/hslcolorscroll-large.png#lightbox)

## View-to-View Bindings
There are five binding modes.
* Default
* OneWay—values transferred from source to target
* OneWayToSource—values transferred from target to source
* TwoWay—values go both ways
* OneTime—values got from source to target, but only when the BindingContext changes

### [Why all the modes?]( https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/data-binding-basics#the-binding-mode)

If you have one `<Slider>` and when you adjust it, two `<Label>` elements are altered, target the slider by naming it `(x:Name="slider")` and set the binding context of each label to it (for example, `Rotation="{Binding Path=Value}"` sets the rotation property of one label to the value of the slider).

Problem: while a single view can have bindings on several of its properties—a single view can only have one BindingContext. What, then, can you do if you have multiple sliders affecting a single label? If you tried to set the label's binding context to one of the sliders, you'd be stuck, unable to set up more binding contexts for the other three.

Solution: Set the `<Label>` as the target. Set each `<Slider>`'s binding context to the label, with the value binding to the label’s property (such as rotation) and the `Mode=OneWayToSource`. (The label identifying each slider is bound to that slider, for example: `BindingContext="{x:Reference rotationSlider}"`.)

```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="XamlSamples.SliderTransformsPage"
             Padding="5"
             Title="Slider Transforms Page">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="*" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>

        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>

        <!-- Rotatable Label -->
        <Label x:Name="label"
               Text="ROTATE TEXT"
               HorizontalOptions="Center"
               VerticalOptions="CenterAndExpand" />
        <!-- Slider and identifying Label for Rotation -->
        <Slider x:Name="rotationSlider"
                BindingContext="{x:Reference label}"
                Grid.Row="2" Grid.Column="0"
                Maximum="360"
                Value="{Binding Rotation, Mode=OneWayToSource}" />
        <Label BindingContext="{x:Reference rotationSlider}"
               Text="{Binding Value, StringFormat='Rotation = {0:F0}'}"
               Grid.Row="2" Grid.Column="1"
               VerticalTextAlignment="Center" />

        <!-- Slider and identifying Label for RotationY -->
        <Slider x:Name="rotationYSlider"
                BindingContext="{x:Reference label}"
                Grid.Row="4" Grid.Column="0"
                Maximum="360"
                Value="{Binding RotationY, Mode=OneWayToSource}" />
        <Label BindingContext="{x:Reference rotationYSlider}"
               Text="{Binding Value, StringFormat='RotationY = {0:F0}'}"
               Grid.Row="4" Grid.Column="1"
               VerticalTextAlignment="Center" />

    </Grid>
</ContentPage>
```


## Commanding with ViewModels
The ViewModel should not be directly tied to any one user interface. Therefore, methods to interact with specific buttons should not be used. Instead, these methods should be commands that are triggered via the frontend.

#


# Xamarin.Forms StackLayout Tutorial
In this tutorial, you learn how to:

* Create a Xamarin.Forms [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout) in XAML.
* Specify the orientation of the ```StackLayout```.
* Control child view alignment and expansion within the ```StackLayout```.

You will use Visual Studio 2019, or Visual Studio for Mac, to create a simple application that demonstrates how to align controls within a [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout). The following screenshots show the final application:
![StackLayout containing Label instances, with alignment and expansion set](https://docs.microsoft.com/en-us/xamarin/get-started/tutorials/stacklayout/images/alignment-expansion-large.png#lightbox)

## Create a stacklayout
> NOTE: The below tutorial is for Visual Studio 2019 on Windows.

To complete this tutorial you should have Visual Studio 2019 (latest release), with the **Mobile development with .NET** workload installed. In addition, you will require a paired Mac to build the tutorial application on iOS. For information about installing the Xamarin platform, see [Installing Xamarin](https://docs.microsoft.com/en-us/xamarin/get-started/installation/). For information about connecting Visual Studio 2019 to a Mac build host, see [Pair to Mac for Xamarin.iOS development](https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/windows/connecting-to-mac/).

1. Launch Visual Studio, and create a new blank Xamarin.Forms app named **StackLayoutTutorial**. Ensure that the app uses .NET Standard as the shared code mechanism.

> NOTE: The C# and XAML snippets in this tutorial requires that the solution is named StackLayoutTutorial. Using a different name will result in build errors when you copy code from this tutorial into the solution.

For more information about the .NET Standard library that gets created, see [Anatomy of a Xamarin.Forms application](https://docs.microsoft.com/en-us/xamarin/get-started/first-app/) in the [Xamarin.Forms Quickstart Deep Dive](https://docs.microsoft.com/en-us/xamarin/get-started/first-app/).

2. In Solution Explorer, in the StackLayoutTutorial project, double-click MainPage.xaml to open it. Then, in MainPage.xaml, remove all of the template code and replace it with the following code:
```XAML
<?xml version="1.0" encoding="utf-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="StackLayoutTutorial.MainPage">
    <StackLayout Margin="20,35,20,25">
        <Label Text="The StackLayout has its Margin property set, to control the rendering position of the StackLayout." />
        <Label Text="The Padding property can be set to specify the distance between the StackLayout and its children." />
        <Label Text="The Spacing property can be set to specify the distance between views in the StackLayout." />
    </StackLayout>
</ContentPage>
```
This code declaratively defines the user interface for the page, which consists of three [Label](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.label) instances in a [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout). The [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout) positions its child views (the ```Label``` instances) in a single line, which is oriented vertically by default. In addition, the [Margin](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.view.margin#Xamarin_Forms_View_Margin) property indicates the rendering position of the ```StackLayout``` within the [ContentPage](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.contentpage).

Save the changes to MainPage.xaml.cs by choosing File > Save (or by pressing ⌘ + S), and close the file.

>NOTE: In addition to the [Margin](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.view.margin#Xamarin_Forms_View_Margin) property, [Padding](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.layout.padding#Xamarin_Forms_Layout_Padding) and [Spacing](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout.spacing#Xamarin_Forms_StackLayout_Spacing) properties can also be set on a [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout). The [Padding](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.layout.padding#Xamarin_Forms_Layout_Padding) property value specifies the distance between views in the ```StackLayout```, and the [Spacing](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout.spacing#Xamarin_Forms_StackLayout_Spacing) property value specifies the amount of space between each child element in the ```StackLayout```. For more information, see [Margin and Padding](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/margin-and-padding).

3. In the Visual Studio toolbar, press the **Start** button (the triangular button that resembles a Play button) to launch the application inside your chosen remote iOS simulator or Android emulator:
![StackLayout containing Label instances](https://docs.microsoft.com/en-us/xamarin/get-started/tutorials/stacklayout/images/create-stacklayout-large.png#lightbox)

For more information about the [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout), see [Xamarin.Forms StackLayout](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/stack-layout).

# Create a entry
To complete this tutorial you should have Visual Studio 2019 (latest release), with the Mobile development with .NET workload installed. In addition, you will require a paired Mac to build the tutorial application on iOS. For information about installing the Xamarin platform, see Installing Xamarin. For information about connecting Visual Studio 2019 to a Mac build host, see Pair to Mac for Xamarin.iOS development.

Launch Visual Studio, and create a new blank Xamarin.Forms app named EntryTutorial. Ensure that the app uses .NET Standard as the shared code mechanism.

 Important

The C# and XAML snippets in this tutorial requires that the solution is named EntryTutorial. Using a different name will result in build errors when you copy code from this tutorial into the solution.

For more information about the .NET Standard library that gets created, see Anatomy of a Xamarin.Forms application in the Xamarin.Forms Quickstart Deep Dive.

In Solution Explorer, in the EntryTutorial project, double-click MainPage.xaml to open it. Then, in MainPage.xaml, remove all of the template code and replace it with the following code:

XAML

Copy
<?xml version="1.0" encoding="utf-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="EntryTutorial.MainPage">
    <StackLayout Margin="20,35,20,20">
        <Entry Placeholder="Enter text" />
    </StackLayout>
</ContentPage>
This code declaratively defines the user interface for the page, which consists of an Entry in a StackLayout. The Entry.Placeholder property specifies the placeholder text that's shown when the Entry is first displayed.

In the Visual Studio toolbar, press the Start button (the triangular button that resembles a Play button) to launch the application inside your chosen remote iOS simulator or Android emulator:

![](https://docs.microsoft.com/en-us/xamarin/get-started/tutorials/entry/images/create-entry.png)

### Specify orientation
1. In **MainPage.xaml**, modify the [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout) declaration so it aligns its children horizontally, instead of vertically:
```XAML
<StackLayout Margin="20,35,20,25"
             Orientation="Horizontal">
    <Label Text="The StackLayout has its Margin property set, to control the rendering position of the StackLayout." />
    <Label Text="The Padding property can be set to specify the distance between the StackLayout and its children." />
    <Label Text="The Spacing property can be set to specify the distance between views in the StackLayout." />
</StackLayout>
```

This code sets the [Orientation](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout.orientation#Xamarin_Forms_StackLayout_Orientation) property to [Horizontal.](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stackorientation#Xamarin_Forms_StackOrientation_Horizontal)

2. In the Visual Studio toolbar, press the Start button (the triangular button that resembles a Play button) to launch the application inside your chosen remote iOS simulator or Android emulator:

![StackLayout containing horizontally oriented label instances](https://docs.microsoft.com/en-us/xamarin/get-started/tutorials/stacklayout/images/orientation.png)

Note that the [Label](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.label) instances within the [StackLayout](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout) are now aligned horizontally, instead of vertically.
### Control alignment and expansion
The size and position of child views within a StackLayout depend upon the values of the child views' HeightRequest and WidthRequest properties, and the values of the HorizontalOptions and VerticalOptions properties.

The HorizontalOptions and VerticalOptions properties can be set to fields from the LayoutOptions struct, which encapsulates two layout preferences:

* Alignment – the child view's preferred alignment, which determines its position and size within its parent layout.

* Expansion – indicates if the child view should use extra space, if it's available (used only by a StackLayout).

In MainPage.xaml, modify the StackLayout declaration to set alignment and expansion options for each Label:
```XAML
<StackLayout Margin="20,35,20,25">
    <Label Text="Start"
           HorizontalOptions="Start"
           BackgroundColor="Gray" />
    <Label Text="Center"
           HorizontalOptions="Center"
           BackgroundColor="Gray" />
    <Label Text="End"
           HorizontalOptions="End"
           BackgroundColor="Gray" />
    <Label Text="Fill"
           HorizontalOptions="Fill"
           BackgroundColor="Gray" />
    <Label Text="StartAndExpand"
           VerticalOptions="StartAndExpand"
           BackgroundColor="Gray" />
    <Label Text="CenterAndExpand"
           VerticalOptions="CenterAndExpand"
           BackgroundColor="Gray" />
    <Label Text="EndAndExpand"
           VerticalOptions="EndAndExpand"
           BackgroundColor="Gray" />
    <Label Text="FillAndExpand"
           VerticalOptions="FillAndExpand"
           BackgroundColor="Gray" />
</StackLayout>
```
This code sets alignment preferences on the first four Label instances, and expansion preferences on the final four Label instances. The Start, Center, End, and Fill fields are used to define the alignment of the Label instances within the parent StackLayout. The StartAndExpand, CenterAndExpand, EndAndExpand, and FillAndExpand fields are used to define the alignment preference, and whether the view will occupy more space if available within the parent StackLayout.

In the Visual Studio toolbar, press the Start button (the triangular button that resembles a Play button) to launch the application inside your chosen remote iOS simulator or Android emulator:

A StackLayout only respects the alignment preferences on child views that are in the opposite direction to the StackLayout orientation. Therefore, the Label child views within the vertically oriented StackLayout set their HorizontalOptions properties to one of alignment fields:

* Start, which positions the Label on the left hand side of the StackLayout.
* Center, which centers the Label in the StackLayout.
* End, which positions the Label on the right hand side of the StackLayout.
* Fill, which ensures that the Label fills the width of the StackLayout.

A StackLayout can only expand child views in the direction of its orientation. Therefore, the vertically oriented StackLayout can expand Label child views that set their VerticalOptions properties to one of the expansion fields. This means that, for vertical alignment, each Label occupies the same amount of space within the StackLayout. However, only the final Label, which sets its VerticalOptions property to FillAndExpand has a different size.


## [Responding to user interaction](https://docs.microsoft.com/en-us/xamarin/get-started/quickstarts/deepdive?pivots=macos#responding-to-user-interaction)




**The concept of code-behind:**
A XAML object can fire events. Those events are handled in the code-behind file (C#). For example, clicking the Save button triggers the Clicked event which fires this OnSaveButtonClicked method (which is in the code-behind for the NoteEntryPage class).

```C#
async void OnSaveButtonClicked(object sender, EventArgs e)
{
    var note = (Note)BindingContext;
    note.Date = DateTime.UtcNow;
    await App.Database.SaveNoteAsync(note);
    await Navigation.PopAsync();
}
```

Briefly, this saves the note in the database and navigates back to the previous page.

Note: The code-behind file for a XAML class can access an object defined in XAML using the name assigned to it with the x:Name attribute. The value assigned to this attribute has the same rules as C# variables.

To wire the XAML save button to the OnSaveButtonClicked method (NoteEntryPage class):

```XAML
<Button Text="Save"
        Clicked="OnSaveButtonClicked" />
```


# Xamarin.Forms Examples
## Displaying Images
### Web Images
To display images from the internet, use the image URL. It will be an image tag with at least a Source="".
```XML
<StackLayout Margin="20,35,20,20">
        <Image Source="http://upload.wikimedia.org/wikipedia/commons/thumb/f/fc/Papio_anubis_%28Serengeti%2C_2009%29.jpg/200px-Papio_anubis_%28Serengeti%2C_2009%29.jpg"
               HeightRequest="300" />
    </StackLayout>
```
### Local Images
To display local images, it is set up differently with IOS vs Android but in XAML will just use the name of the photo (it should be the same name in both IOS and Android). Use https://docs.microsoft.com/en-us/xamarin/get-started/tutorials/image/?tutorial-step=3&tabs=vswin to set up where the images are for IOS (step 1-4) and Android (step 5).
```XML
<Image Source="XamarinLogo"
       WidthRequest="{OnPlatform iOS=300, Android=250}"
       HorizontalOptions="Center" />
```
This code sets the Source property to the local file to display. The WidthRequest property is set to 300 device-independent units on iOS, and 250 device-independent units on Android. In addition, the HorizontalOptions property specifies that the image will be horizontally centered.

For PNG images on iOS, the .png extension can be omitted from the filename specified in the Source property. For other image formats, the extension is required.

### Image Path
You can use MVVM on images to display images in one field and change them. This code will require the images to use a counter variable with the names being similar, which could make it hard to read when you have many images. You could also change the C# code to change the prefix as well when displaying the images to prevent this confusion (for this code it will not do this).

### Xaml
```
<Image Source="{Binding ImagePath}" BackgroundColor="{x:Static local:Constants.BackgroundColor}">
            <Image.GestureRecognizers>
                <SwipeGestureRecognizer Direction="Left" Command="{Binding SwipeCommand}" CommandParameter="Left" />
                <SwipeGestureRecognizer Direction="Right" Command="{Binding SwipeCommand}" CommandParameter="Right" />
            </Image.GestureRecognizers>
        </Image>
```

### C#
```
public string ImagePath
        {
            get {return string.Format("image" + i + ".png"); }
        }
```

### Customizing Appearance
```XAML
<Image Source="http://upload.wikimedia.org/wikipedia/commons/thumb/f/fc/Papio_anubis_%28Serengeti%2C_2009%29.jpg/200px-Papio_anubis_%28Serengeti%2C_2009%29.jpg"
       Aspect="Fill"
       HeightRequest="{OnPlatform iOS=300, Android=250}"
       WidthRequest="{OnPlatform iOS=300, Android=250}"
       HorizontalOptions="Center" />
```
This code sets the Aspect property, which defines the scaling mode of the image, to Fill. The Fill member is defined in the Aspect enumeration, and stretches the image to completely fill the view, regardless of whether the image is distorted. For more information about image scaling, see Displaying images in the Images in Xamarin.Forms guide.

Images have other customizable properties. These include:
* `Opacity`: This gets or Sets the Opacity of an Image
* `IsVisible`: Determines if element is visible on screen
* `Rotation`, `RotationX`, `RotationY`: Rotates an image along the Z, X, and Y axis respecively.
* `Scale`: Determines Scale factor for image



##Image Example

```XAML


<?xml version="1.0" encoding="utf-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="ImageTutorial.MainPage">
    <StackLayout Margin="20,35,20,20">
        <Image Source="https://upload.wikimedia.org/wikipedia/commons/thumb/f/fc/Papio_anubis_%28Serengeti%2C_2009%29.jpg/200px-Papio_anubis_%28Serengeti%2C_2009%29.jpg"
               HeightRequest="300" />
    </StackLayout>
</ContentPage>
```

This code declaratively defines the user interface for the page, which consists of an Image in a StackLayout. The Image.Source property specifies the image to display, via a URI. The Image.Source property is of type ImageSource, which enables images to be sourced from files, URIs, or resources. For more information, see Displaying images in the Images in Xamarin.Forms guide.

The HeightRequest property specifies the height of the Image in device-independent units.


## Tap Gestures
To make a user interface element clickable with the tap gesture, create a TapGestureRecognizer instance, handle the Tapped event and add the new gesture recognizer to the GestureRecognizers collection on the user interface element.
```XAML
<Image Source="tapped.jpg">
    <Image.GestureRecognizers>
        <TapGestureRecognizer
                Tapped="OnTapGestureRecognizerTapped"
                NumberOfTapsRequired="2" />
  </Image.GestureRecognizers>
</Image>
```

## Pinch Gestures
To make a user interface element zoomable with the pinch gesture, create a PinchGestureRecognizer instance, handle the PinchUpdated event, and add the new gesture recognizer to the GestureRecognizers collection on the user interface element.
```XAML
<Image Source="waterfront.jpg">
  <Image.GestureRecognizers>
    <PinchGestureRecognizer PinchUpdated="OnPinchUpdated" />
  </Image.GestureRecognizers>
</Image>
```

## Swipe Gestures
A swipe gesture occurs when a finger is moved across the screen in a horizontal or vertical direction, and is often used to initiate navigation through content.  SwipeGestureRecognizer is a function that allows the system to detect when an object is swiped and the direction it moves on a single axis.  The SwipeContainer class is a class that allows content to be contained and frozen for sections of code to to become interactive via Swipe.

This sample demonstrates how to use the SwipeGestureRecognizer class to recognize a swipe gesture.
For more information about this sample, see [Adding a swipe gesture recognizer](https://docs.microsoft.com/xamarin/xamarin-forms/app-fundamentals/gestures/swipe![](https://docs.microsoft.com/en-us/samples/xamarin/xamarin-forms-samples/workingwithgestures-swipegesture/media/01all.png))

Your View can recognize swipes when a SwipeGestureRecognizer is added to it. After that, the direction to swipe (Left, Right, Up, Down) needs to be set and what to do/where to go  after the swiping. Below shows a XAML example.

### SwipGestureRecognizer Example
```XAML
<BoxView Color="Red" ...>
    <BoxView.GestureRecognizers>
        <SwipeGestureRecognizer Direction="Left" Swiped="OnSwiped"/>
    </BoxView.GestureRecognizers>
</BoxView>
```
To make a View recognize a swipe gesture, create a SwipeGestureRecognizer instance, set the Direction property to a SwipeDirection enumeration value (Left, Right, Up, or Down), optionally set the Threshold property, handle the Swiped event, and add the new gesture recognizer to the GestureRecognizers collection on the view.

### Swipe Handler
An event handler for the Swiped event is shown in the following example:
```C#
void OnSwiped(object sender, SwipedEventArgs e) { 
    switch (e.Direction) { 
        case SwipeDirection.Left: 
            // Handle the swipe 
            break; 
        case SwipeDirection.Right: 
            // Handle the swipe 
            break; 
        case SwipeDirection.Up: 
            // Handle the swipe 
            break; 
        case SwipeDirection.Down: 
            // Handle the swipe 
            break; 
    } 
}
```
The SwipedEventArgs can be examined to determine the direction of the swipe, with custom logic responding to the swipe as required. The direction of the swipe can be obtained from the Direction property of the event arguments, which will be set to one of the values of the SwipeDirection enumeration. In addition, the event arguments also have a Parameter property that will be set to the value of the CommandParameter property, if defined.

### Handling multiple swipe directions

The Direction property can be set to multiple SwipeDirection values, so the Swiped event is fired in response to a swipe in more than one direction. However, gestures can only occur on the same axis, meaning you can use code like the following.

```XAML
<SwipeGestureRecognizer Direction="Left,Right" Swiped="OnSwiped"/>
```
But you can't set the direction to be Left and Up. This would require you to use another recognizer like the following.
```XAML
<SwipeGestureRecognizer Direction="Up,Down" Swiped="OnSwiped"/>
```

Alternatively, a [SwipeGestureRecognizer](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.swipegesturerecognizer) for each swipe direction can be created to recognize swipes in every direction:
```XAML
<BoxView Color="Teal" ...>
    <BoxView.GestureRecognizers>
        <SwipeGestureRecognizer Direction="Left" Swiped="OnSwiped"/>
        <SwipeGestureRecognizer Direction="Right" Swiped="OnSwiped"/>
        <SwipeGestureRecognizer Direction="Up" Swiped="OnSwiped"/>
        <SwipeGestureRecognizer Direction="Down" Swiped="OnSwiped"/>
    </BoxView.GestureRecognizers>
</BoxView>
```
Here is the equivalent C# Code:
```C#
var boxView = new BoxView { Color = Color.Teal, ... };
var leftSwipeGesture = new SwipeGestureRecognizer { Direction = SwipeDirection.Left };
leftSwipeGesture.Swiped += OnSwiped;
var rightSwipeGesture = new SwipeGestureRecognizer { Direction = SwipeDirection.Right };
rightSwipeGesture.Swiped += OnSwiped;
var upSwipeGesture = new SwipeGestureRecognizer { Direction = SwipeDirection.Up };
upSwipeGesture.Swiped += OnSwiped;
var downSwipeGesture = new SwipeGestureRecognizer { Direction = SwipeDirection.Down };
downSwipeGesture.Swiped += OnSwiped;

boxView.GestureRecognizers.Add(leftSwipeGesture);
boxView.GestureRecognizers.Add(rightSwipeGesture);
boxView.GestureRecognizers.Add(upSwipeGesture);
boxView.GestureRecognizers.Add(downSwipeGesture);
```

>**Note**: In the above examples, the same event handler responds to the [Swiped](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.swipegesturerecognizer.swiped) event firing. However, each [SwipeGestureRecognizer](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.swipegesturerecognizer) instance can use a different event handler if required.

## Using commands
[Command](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.swipegesturerecognizer.command#Xamarin_Forms_SwipeGestureRecognizer_Command) and  [CommandParameter](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.swipegesturerecognizer.commandparameter#Xamarin_Forms_SwipeGestureRecognizer_CommandParameter) properties are included within he SwipeGestureRecognizer class and usually used in applications that use the MVVM pattern. The Command property defines the ICommand to be invoked when recognizing a swipe gesture. The CommandParameter property defines the object that will be passed to ICommand. The following code example shows the binding process of the Command property to an ICommand that is defined in the view model and whose instance is set as the page BindingContext:

```C#
var boxView = new BoxView { Color = Color.Teal, ... };
var leftSwipeGesture = new SwipeGestureRecognizer { Direction = SwipeDirection.Left, CommandParameter = "Left" };
leftSwipeGesture.SetBinding(SwipeGestureRecognizer.CommandProperty, "SwipeCommand");
boxView.GestureRecognizers.Add(leftSwipeGesture);
```
Or using XAML, code behind .cs, and View Model:

XAML
```XAML
<local:SwipeContainer Swipe="OnSwiped" HorizontalOptions="Center" VerticalOptions="Center and Expand">
<BoxView Color="Teal" WidthRequest="300" HeightRequest="300" />
</local:SwipeContainer>
```

Code behind C#
```C#
InitializeComponent();
BindingContext = new SwipeCommandPageViewModel();
```
ViewModel C#
```C#
public class SwipeCommandPageViewModel : INotifyPropertyChanged
    {
        public ICommand SwipeCommand => new Command<string>(Swipe);

        public string SwipeDirection { get; private set; }

        public SwipeCommandPageViewModel()
        {
            SwipeDirection = "You swiped: ";
        }

        void Swipe(string value)
        {
            SwipeDirection = $"You swiped: {value}";
            OnPropertyChanged("SwipeDirection");
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }

    }
```
SwipeCommandPage Example
```XAML

<?xml version="1.0" encoding="UTF-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms" 
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" 
             x:Class="SwipeGesture.SwipeCommandPage">
    <StackLayout Margin="20">
        <Label Text="Swipe inside the box with a single finger." />
        <BoxView Color="Teal" WidthRequest="300" HeightRequest="300" HorizontalOptions="Center" VerticalOptions="CenterAndExpand">
            <BoxView.GestureRecognizers>
                <!-- Can also set a swipe threshold on each gesture recognizer -->
                <SwipeGestureRecognizer Direction="Left" Command="{Binding SwipeCommand}" CommandParameter="Left" />
                <SwipeGestureRecognizer Direction="Right" Command="{Binding SwipeCommand}" CommandParameter="Right" />
                <SwipeGestureRecognizer Direction="Up" Command="{Binding SwipeCommand}" CommandParameter="Up" />
                <SwipeGestureRecognizer Direction="Down" Command="{Binding SwipeCommand}" CommandParameter="Down" />
            </BoxView.GestureRecognizers>
        </BoxView>
        <Label Text="{Binding SwipeDirection}" />
    </StackLayout>
</ContentPage>

```

### Standard Practices
Swipes are used in specific ways to make the app feel more responsive while remaining intuitive and operating as expected without the user needing guidance. One common example of when to use a swipe is to toggle between screens where corresponding menu items are visible on the top/bottom of the screen. This use is intuitive as it appears to place each screen side-by-side as the menu indicates while maintaining the menu items to toggle between screens as well. This is an important thing to note as we have buttons triggering the same action as the swipe to allow users to choose whichever method is more convenient at that time. If the user is unaware of the swiping feature, their access to the related action will not be limited. Note: gestures should directly relate to the action being executed. If the user swipes left, a menu should not open from the left (the opposite direction of the swipe).

### Swipe Threshold
The SwipeGestureRecognizer class also includes a Threshold property, that can be optionally set to a uint value that represents the minimum swipe distance that must be achieved for a swipe to be recognized, in device-independent units. The default value of this property is 100, meaning that any swipes that are less than 100 device-independent units will be ignored. 

### Properties

The following RadListView properties are related to the cell swiping feature:

   * IsItemSwipeEnabled (bool): Turns on or off the feature. It's default value is False.
   * SwipeThreshold (double): Defines the length (in pixels) of the swipe gesture which is required to trigger the feature. Any shorter swipe will not be respected. Its default value is 0.
    * SwipeOffset (Thickness): Specifies how much the swiped cell will be moved to the side and stick there. It's default value is 100.
   * ItemSwipeContentTemplate (DataTemplate): Defines the content that will be visualized when users swipe a cell.

To enable swipe feature the IsItemSwipeEnabled property of the RadListView should be set to True.

    Please keep in mind that SwipeThreshold should be set to a smaller number than the SwipeOffset - this is required as the SwipeThreshold defines the minimum swipe gesture length that needs to be exceeded in order for the swipe feature to be initialized.

## Swipe Containers 
Whereas a boxview element in XAML can register swipe gestures, we can apply a swipe container to the entire view itself. This can be particularly useful when you want to prevent any user frustration with swipe recognition (guarantees that the swipe will be picked up). 
``` C#
public class SwipeContainer : ContentView
{
    public event EventHandler<SwipedEventArgs> Swipe;

    public SwipeContainer()
    {
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Left));
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Right));
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Up));
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Down));
    }

    SwipeGestureRecognizer GetSwipeGestureRecognizer(SwipeDirection direction)
    {
        var swipe = new SwipeGestureRecognizer { Direction = direction };
        swipe.Swiped += (sender, e) => Swipe?.Invoke(this, e);
        return swipe;
    }
}

```

### Understanding the code: 
* The SwipeContainer above is the class, and if we look at it's constructor, it instantiates SwipeGestureRecognizers for for all of the possible swipe directions. 

* Below the constructor, we see the GetSwipeGestureRecognizer method of type 'SwipeGestureRecognizer', which if you recall, were instantiated with the construction of the class. The method takes in a SwipeDirection-type parameter. 

* To apply it to the appropriate XAML would look like: 
``` XAML

<ContentPage ...>
    <StackLayout>
        <local:SwipeContainer Swipe="OnSwiped" ...>
            <BoxView Color="Teal" ... />
        </local:SwipeContainer>
    </StackLayout>
</ContentPage>

```

* The XAML is a little cleaner than the C# alternative: 
``` C#

public class SwipeContainerPageCS : ContentPage
{
    public SwipeContainerPageCS()
    {
        var boxView = new BoxView { Color = Color.Teal, ... };
        var swipeContainer = new SwipeContainer { Content = boxView, ... };
        swipeContainer.Swipe += (sender, e) =>
        {
          // Handle the swipe
        };

        Content = new StackLayout
        {
            Children = { swipeContainer }
        };
    }
}

```

The Swiped event within the SwipeGestureRecognizer is fired when the BoxView receives a swipe gesture. It is handled by the SwipeContainer class, which fires its own Swipe event. This Swipe event is handled on the page. The direction of the swipe can then be determined by examining the SwipedEventArgs then you can use custom logic to respond to the swipe as required.

Secondary XAML SwipeContainerPage
```XAML

<?xml version="1.0" encoding="UTF-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms" 
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:SwipeGesture" 
             x:Class="SwipeGesture.SwipeContainerPage">
    <StackLayout Margin="20">
        <Label Text="Swipe inside the box with a single finger." />
        <local:SwipeContainer Swipe="OnSwiped" HorizontalOptions="Center" VerticalOptions="CenterAndExpand">
            <BoxView Color="Teal" WidthRequest="300" HeightRequest="300" /> 
        </local:SwipeContainer>
        <Label x:Name="_label" Text="You swiped: "/>
    </StackLayout>
</ContentPage>

```

## GestureRecognizer Class

The base class for all gesture recognizers is the GestureRecognizer class, which implements System.ComponentModel.INotifyPropertyChanged, Xamarin.Forms.IGestureRecognizer

```C#

public class GestureRecognizer : Xamarin.Forms.Element, System.ComponentModel.INotifyPropertyChanged, Xamarin.Forms.IGestureRecognizer
```
Classes derived from GestureRecognizer are Click-, Pan-, Pinch-, Swipe-, and TapGestureRecognizer

[Properties](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.gesturerecognizer?view=xamarin-forms#properties) 
AutomationId, BindingContext, ClassId, Dispatcher, EffectControlProvider, Effects, Id, LogicalChildren, Parent, ParentView, Platform, RealParent, StyleId

[Methods](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.gesturerecognizer?view=xamarin-forms#methods)
ApplyBindings(), ClearValue(BindableProperty), ClearValue(BindablePropertyKey), CoerceValue(BindableProperty), CoerceValue(BindablePropertyKey), Descendants(), EffectIsAttached(String), FindByName(String), GetValue(BindableProperty), GetValues(BindableProperty, BindableProperty), GetValues(BindableProperty,BindableProperty,BindableProperty),
IsSet(BindableProperty), OnBindingContextChanged(), OnChildAdded(Element), OnChildRemoved(Element), OnParentSet(), OnPropertyChanged(String), OnPropertyChanging(String), RemoveBinding(BindableProperty), RemoveDynamicResource(BindableProperty), SetBinding(BindableProperty, BindingBase), SetDynamicResource(BindableProperty, String), SetValue(BindableProperty, Object), SetValue(BindablePropertyKey, Object), SetValueCore(BindableProperty, Object, SetValueFlags), SetValueFromRenderer(BindableProperty, Object), SetValueFromRenderer(BindablePropertyKey, Object), UnapplyBindings()

[Events](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.gesturerecognizer?view=xamarin-forms#events)
BindingContextChanged, ChildAdded, ChildRemoved, DescendantAdded, DescendantRemoved, PlatformSet, PropertyChanged, PropertyChanging

## Pan Gestures
The pan gesture is used for detecting the movement of fingers around the screen and applying that movement to content, and is implemented with the PanGestureRecognizer class. A common scenario for the pan gesture is to horizontally and vertically pan an image, so that all of the image content can be viewed when it's being displayed in a viewport smaller than the image dimensions. This is accomplished by moving the image within the viewport, and is demonstrated in this article.

To make a user interface element moveable with the pan gesture, create a PanGestureRecognizer instance, handle the PanUpdated event, and add the new gesture recognizer to the GestureRecognizers collection on the user interface element. The following code example shows a PanGestureRecognizer attached to an Image element:
C#
```C#

var panGesture = new PanGestureRecognizer();
panGesture.PanUpdated += (s, e) => {
  // Handle the pan
};
image.GestureRecognizers.Add(panGesture);
```

This can also be achieved in XAML, as shown in the following code example:
XAML

<Image Source="MonoMonkey.jpg">
  <Image.GestureRecognizers>
    <PanGestureRecognizer PanUpdated="OnPanUpdated" />
  </Image.GestureRecognizers>
</Image>

The code for the OnPanUpdated event handler is then added to the code-behind file:
C#

void OnPanUpdated (object sender, PanUpdatedEventArgs e)
{
  // Handle the pan
}

# Map Position
The Xamarin.Forms.Maps namespace contains a [Position](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.maps.position?view=xamarin-forms) struct that's typically used when positioning a map and its pins, and a [Distance](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.maps.distance?view=xamarin-forms) struct that can optionally be used when positioning a map.

## Position
The Position struct encapsulates a position stored as latitude and longitude values. This struct defines two read-only properties:

Latitude, of type double, which represents the latitude of the position in decimal degrees.
Longitude, of type double, which represents the longitude of the position in decimal degrees.
Position objects are created with the Position constructor, which requires latitude and longitude arguments specified as double values: Position position = new Position(36.9628066, -122.0194722);

Note! When creating a Position object, the latitude value will be clamped between -90.0 and 90.0, and the longitude value will be clamped between -180.0 and 180.0.

# Pop-ups

For pop up in a Xamarin there are three methods to use on the page class, which are DisplayAlert DisplayActionSheet, and DisplayPromptAsync. 
DisplayAlert functions as a simple message that appears to the user. the code for a simple message alert is; 
```{ await DisplayAlert ("Alert", "You have been alerted", "OK"); }```
 Display alert can either not collect data from the user like the above example, or gather user input, with things such as a yes or no button. 

The DisplayActionSheet allows the implementation of the iOS UIActionsheet, in different platforms other than iOS,
```async void OnActionSheetSimpleClicked (object sender, EventArgs e)
{
  string action = await DisplayActionSheet ("ActionSheet: Send to?", "Cancel", null, "Email", "Twitter", "Facebook");
  Debug.WriteLine ("Action: " + action);
}
```
The DisplayPromptAsync functions as written, it displays a prompt the user interacts with that provides feedback to the system. It passes a title and message as strings. 

```{string result = await DisplayPromptAsync("Question 1", "What's your name?");}```

### Implementing a Navigation Menu
The XamlSamples program that contains all the source code in this series of articles uses a ViewModel for its home page. This ViewModel is a definition of a short class with three properties named Type, Title, and Description that contain the type of each of the sample pages, a title, and a short description. In addition, the ViewModel defines a static property named All that is a collection of all the pages in the program:


```
public class PageDataViewModel
{
    public PageDataViewModel(Type type, string title, string description)
    {
        Type = type;
        Title = title;
        Description = description;
    }

    public Type Type { private set; get; }

    public string Title { private set; get; }

    public string Description { private set; get; }

    static PageDataViewModel()
    {
        All = new List<PageDataViewModel>
        {
            // Part 1. Getting Started with XAML
            new PageDataViewModel(typeof(HelloXamlPage), "Hello, XAML",
                                  "Display a Label with many properties set"),

            new PageDataViewModel(typeof(XamlPlusCodePage), "XAML + Code",
                                  "Interact with a Slider and Button"),

            // Part 2. Essential XAML Syntax
            new PageDataViewModel(typeof(GridDemoPage), "Grid Demo",
                                  "Explore XAML syntax with the Grid"),

            new PageDataViewModel(typeof(AbsoluteDemoPage), "Absolute Demo",
                                  "Explore XAML syntax with AbsoluteLayout"),

            // Part 3. XAML Markup Extensions
            new PageDataViewModel(typeof(SharedResourcesPage), "Shared Resources",
                                  "Using resource dictionaries to share resources"),

            new PageDataViewModel(typeof(StaticConstantsPage), "Static Constants",
                                  "Using the x:Static markup extensions"),

            new PageDataViewModel(typeof(RelativeLayoutPage), "Relative Layout",
                                  "Explore XAML markup extensions"),

            // Part 4. Data Binding Basics
            new PageDataViewModel(typeof(SliderBindingsPage), "Slider Bindings",
                                  "Bind properties of two views on the page"),

            new PageDataViewModel(typeof(SliderTransformsPage), "Slider Transforms",
                                  "Use Sliders with reverse bindings"),

            new PageDataViewModel(typeof(ListViewDemoPage), "ListView Demo",
                                  "Use a ListView with data bindings"),

            // Part 5. From Data Bindings to MVVM
            new PageDataViewModel(typeof(OneShotDateTimePage), "One-Shot DateTime",
                                  "Obtain the current DateTime and display it"),

            new PageDataViewModel(typeof(ClockPage), "Clock",
                                  "Dynamically display the current time"),

            new PageDataViewModel(typeof(HslColorScrollPage), "HSL Color Scroll",
                                  "Use a view model to select HSL colors"),

            new PageDataViewModel(typeof(KeypadPage), "Keypad",
                                  "Use a view model for numeric keypad logic")
        };
    }

    public static IList<PageDataViewModel> All { private set; get; }
}
```
### Guide Users Through Tasks
The UIActionSheet is a common UI element in iOS. The Xamarin.Forms DisplayActionSheet method lets you include this control in cross-platforms apps, rendering native alternatives in Android and UWP.
To display an action sheet, await DisplayActionSheet in any Page, passing the message and button labels as strings. The method returns the string label of the button that was clicked by the user. A simple example is shown here:
```
async void OnActionSheetSimpleClicked (object sender, EventArgs e)
{
  string action = await DisplayActionSheet ("ActionSheet: Send to?", "Cancel", null, "Email", "Twitter", "Facebook");
  Debug.WriteLine ("Action: " + action);
}
```
### Search Bar
A Search Bar takes in user input and performs a query to search the selected database or information. It can be instantiated in XAML with the placeholder text being a hint. A search is created with the following code;
```
SearchBar searchBar = new SearchBar{ Placeholder = "Search items..." };
```
For setting searchbar properties, especially with many values like color and how it looks,setting it similar to how you would set CSS is how to do so.
 ```
SearchBar searchBar = new SearchBar{ 
Placeholder = "Search items...",
PlaceHolderColor= color.Purple,
FontSize = Device.GetNamedSize(NamedSize.Medium, typeof(SearchBar)),
FontAttributes = FontAttributes.Bold
};
```
## Search bar event Handling
To execute a search, the usage of event handling will allow so. 
in XAML;
```
<SearchBar TextChanged="OnTextChanged" />
<ListView x:Name="searchResults" >
```
in C# code;
```
SearchBar searchBar = new SearchBar {/*...*/};
searchBar.TextChanged += OnTextChanged;
```
###Progress Bar
A progess bar shows to the user visually how far along they are in a given task, say signing up for a service or a quiz. It works by having a horizontal bar that fills as tasks are completed. 
To Control Progress bar, to main properties are needed, Progress as a float value between 0 and 1, and ProgressColor to assign the color in side the meter. 
To create a progress bar is simple. In Xaml
```
<ProgressBar Progress="0.5" />
```
in C# code;
```
ProgressBar progressBar = new ProgressBar { Progress = 0.5f };
```
As mentioned before, to modify the color of the meter, one must use the property progresscolor. It will apply when the Progress property is greater than 0, and will show the amount of the bar colored in relation to the value.
Xaml;
```
<ProgressBar ProgressColor="Orange" />
```
C#;
```
ProgressBar progressBar = new ProgressBar { ProgressColor = Color.Orange };
```
For animating the Progress bar, code must be written in C# that will fill the bar to the amount mentioned. 
```
await progressBar.ProgressTo(0.75, 500, Easing.Linear);

```

## Customize appearance
1. In MainPage.xaml, modify the Image declaration to customize its appearance:

```
<Image Source="http://upload.wikimedia.org/wikipedia/commons/thumb/f/fc/Papio_anubis_%28Serengeti%2C_2009%29.jpg/200px-Papio_anubis_%28Serengeti%2C_2009%29.jpg"
       Aspect="Fill"
       HeightRequest="{OnPlatform iOS=300, Android=250}"
       WidthRequest="{OnPlatform iOS=300, Android=250}"
       HorizontalOptions="Center" />
```

This code sets the Aspect property, which defines the scaling mode of the image, to Fill. The Fill member is defined in the Aspect enumeration, and stretches the image to completely fill the view, regardless of whether the image is distorted. For more information about image scaling, see Displaying images in the Images in Xamarin.Forms guide.

The OnPlatform markup extension enables you to customize UI appearance on a per-platform basis. In this example, the markup extension is used to set the HeightRequest and WidthRequest properties to 300 device-independent units on iOS and to 250 device-independent units on Android. For more information about the OnPlatform markup extension, see OnPlatform markup extension in the Consuming XAML Markup Extensions guide.

In addition, the HorizontalOptions property specifies that the image will be horizontally centered.


Creating a swipe container
The SwipeContainer class, which is shown in the following code example, is a generalized swipe recognition class that be wrapped around a View to perform swipe gesture recognition:

C#
```
Copy
public class SwipeContainer : ContentView
{
    public event EventHandler<SwipedEventArgs> Swipe;

    public SwipeContainer()
    {
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Left));
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Right));
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Up));
        GestureRecognizers.Add(GetSwipeGestureRecognizer(SwipeDirection.Down));
    }

    SwipeGestureRecognizer GetSwipeGestureRecognizer(SwipeDirection direction)
    {
        var swipe = new SwipeGestureRecognizer { Direction = direction };
        swipe.Swiped += (sender, e) => Swipe?.Invoke(this, e);
        return swipe;
    }
}
The SwipeContainer class creates SwipeGestureRecognizer objects for all four swipe directions, and attaches Swipe event handlers. These event handlers invoke the Swipe event defined by the SwipeContainer.

The following XAML code example shows the SwipeContainer class wrapping a BoxView:
```
XAML
```
Copy
<ContentPage ...>
    <StackLayout>
        <local:SwipeContainer Swipe="OnSwiped" ...>
            <BoxView Color="Teal" ... />
        </local:SwipeContainer>
    </StackLayout>
</ContentPage>
The following code example shows how the SwipeContainer wraps a BoxView in a C# page:
```
C#
```
Copy
public class SwipeContainerPageCS : ContentPage
{
    public SwipeContainerPageCS()
    {
        var boxView = new BoxView { Color = Color.Teal, ... };
        var swipeContainer = new SwipeContainer { Content = boxView, ... };
        swipeContainer.Swipe += (sender, e) =>
        {
          // Handle the swipe
        };

        Content = new StackLayout
        {
            Children = { swipeContainer }
        };
    }
}
```
When the BoxView receives a swipe gesture, the Swiped event in the SwipeGestureRecognizer is fired. This is handled by the SwipeContainer class, which fires its own Swipe event. This Swipe event is handled on the page. The SwipedEventArgs can then be examined to determine the direction of the swipe, with custom logic responding to the swipe as required.
