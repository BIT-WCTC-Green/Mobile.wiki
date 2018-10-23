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