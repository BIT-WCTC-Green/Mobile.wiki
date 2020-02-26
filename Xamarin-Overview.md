# Table of Contents
1. [What is Xamarin?](#what-is-xamarin)
   1. [Visual Studio Tools for Xamarin](#visual-studio-tools-for-xamarin)
   1. [Target All Platforms](#target-all-platforms)
   1. [Xamarin Offers 100% API Coverage](#xamarin-offers-100-api-coverage)
   1. [Develop on PC or Mac](#develop-on-pc-or-mac)
   1. [How Does Xamarin Work?](#how-does-xamarin-work)
   1. [iOS Design Themes](#ios-design-themes)
   1. [Apple's MVC Pattern](#apples-mvc-pattern)
      1. [The View Layer](#the-view-layer)
      1. [The Controller Layer](#the-controller-layer)
      1. [The Model Layer](#the-model-layer)
   1. [Android Activities](#android-activities)
   1. [Maximizing Shared Code](#maximizing-shared-code)
1. [Visual Studio Xamarin Live Player](#visual-studio-xamarin-live-player)
1. [Installing Xamarin](#installing-xamarin)
   1. [Windows](#windows)
      1. [Updating an existing Windows installation](#updating-an-existing-windows-installation)
   1. [Mac](#mac)
   1. [Linux](#linux)
1. [Android Emulator Troubleshoot/ Hardware Acceleration](#accelerate)
1. [SDK Setup](#sdk-setup)
   1. [Inside the Project to See Each Folder and Its Purpose](#inside-the-project-to-see-each-folder-and-its-purpose)
   1. [Resources](#resources)
1. [Profiling and Analysis](#profiling-and-analysis)
1. [Testing](#Testing)
<span id="what-is-xamarin"></span>
# What is Xamarin?

A Microsoft-owned San Francisco-based software company founded in 2011 by the engineers that created Mono, a cross-platform implementations of the Common Language Infrastructure (CLI) and Common Language Specifications (Microsoft .NET).

Xamarin extends the .NET framework by adding tools and unique libraries that are used specifically for app development. Xamarin uses C# to develop responsive apps for iOS, macOS, Android and more.

<span id="visual-studio-tools-for-xamarin"></span>
## Visual Studio Tools for Xamarin
Deliver native Android, iOS, and Windows apps with a single shared .NET code base.

<span id="target-all-platforms"></span>
## Target all platforms
* Single shared codebase for Android, iOS, and Windows
* Share code everywhere. Use the same language, APIs and data structures for 75+% (updated to 90% 09/16/2019) of app code across all mobile development platforms.

<span id="xamarin-offers-100-api-coverage"></span>
## Xamarin offers 100% API Coverage
* **Xamarin.IOS -** MapKit, UIKit, iBeacon, CoreGraphics, CoreMotion, System.Net, System, System.IO, System.Linq, System.Xml. System.Data, System.Collections, System.Numerics, System.Core, System.ServiceModel.
* **Xamarin.Android -** Text-to-Speech, Toolbar, Printing Framework, RenderScript, NFC, System.Net, System, System.IO, System.Linq, System.Xml. System.Data, System.Collections, System.Numerics, System.Core, System.ServiceModel.

### Additional platform support
* Samsung Tizen
* macOS
* GTK#
* WPF

## Develop on PC or Mac
* World-class IDEs on your preferred OS
* Use Visual Studio, a fully-featured and extensible IDE on Windows. Or, use Visual Studio for Mac, a rich IDE for macOS. Both offer UI designers, efficient code editing, debugging and publishing tools, and more.

* **Complete Binding for the underlying SDKs** – Xamarin contains bindings for nearly the entire underlying platform SDKs in both iOS and Android.
* * Objective-C, Java, C, and C++ Interop – Xamarin provides facilities for directly invoking Objective-C, Java, C, and C++ libraries, giving you the power to use a wide array of 3rd party code that has already been created. 
* **Modern Language Constructs** – Xamarin applications are written in C#, a modern language that includes significant improvements over Objective-C and Java such as Dynamic Language Features , Functional Constructs such as Lambdas , LINQ , Parallel Programming features, sophisticated Generics , and more.
* **Base Class Library (BCL)** – Xamarin applications use the .NET BCL, a massive collection of classes that have comprehensive and streamlined features such as powerful XML, Database, Serialization, IO, String, and Networking support, just to name a few.
* **Integrated Development Environment (IDE)** – Xamarin uses Visual Studio for Mac on Mac OS X and Visual Studio on Windows.  
* **Mobile Cross Platform Support** – Xamarin offers sophisticated cross-platform support for the three major mobile platforms of iOS, Android, and Windows Phone.
* **One-stop development for 96% of all mobile devices** - based on a Nielsen marketing Q3 2016 survey 

<span id="how-does-xamarin-work"></span>
## How Does Xamarin Work?
* Xamarin offers two commercial products: Xamarin.iOS and Xamarin.Android. They’re both built on top of Mono, an open-source version of the .NET Framework based on the published .NET ECMA standards. Mono has been around almost as long as the .NET framework itself, and runs on nearly every imaginable platform including Linux, Unix, FreeBSD, and Mac OS X.
* On iOS, Xamarin’s Ahead-of-Time ( AOT) Compiler compiles Xamarin.iOS applications directly to native ARM assembly code. On Android, Xamarin’s compiler compiles down to Intermediate Language ( IL), which is then Just-in-Time ( JIT) compiled to native assembly when the application launches.
* In both cases, Xamarin applications utilize a runtime that automatically handles things such as memory allocation, garbage collection, underlying platform interop, etc.

<span id="ios-design-themes"></span>
## iOS Design Themes
As an app designer, you have the opportunity to deliver an extraordinary product that rises to the top of the App Store charts. To do so, you'll need to meet high expectations for quality and functionality.
Three primary themes differentiate iOS from other platforms:

### Clarity. 
Throughout the system, text is legible at every size, icons are precise and lucid, adornments are subtle and appropriate, and a sharpened focus on functionality motivates the design. Negative space, color, fonts, graphics, and interface elements subtly highlight important content and convey interactivity.

### Deference. 
Fluid motion and a crisp, beautiful interface help people understand and interact with content while never competing with it. Content typically fills the entire screen, while translucency and blurring often hint at more. Minimal use of bezels, gradients, and drop shadows keep the interface light and airy, while ensuring that content is paramount.

### Depth. 
Distinct visual layers and realistic motion convey hierarchy, impart vitality, and facilitate understanding. Touch and discoverability heighten delight and enable access to functionality and additional content without losing context. Transitions provide a sense of depth as you navigate through content.

# Design Principles

To maximize impact and reach, keep the following principles in mind as you imagine your app’s identity.

## Aesthetic Integrity
Aesthetic integrity represents how well an app’s appearance and behavior integrate with its function. For example, an app that helps people perform a serious task can keep them focused by using subtle, unobtrusive graphics, standard controls, and predictable behaviors. On the other hand, an immersive app, such as a game, can deliver a captivating appearance that promises fun and excitement, while encouraging discovery.

## Consistency
A consistent app implements familiar standards and paradigms by using system-provided interface elements, well-known icons, standard text styles, and uniform terminology. The app incorporates features and behaviors in ways people expect.

## Direct Manipulation
The direct manipulation of onscreen content engages people and facilitates understanding. Users experience direct manipulation when they rotate the device or use gestures to affect onscreen content. Through direct manipulation, they can see the immediate, visible results of their actions.

## Feedback
Feedback acknowledges actions and shows results to keep people informed. The built-in iOS apps provide perceptible feedback in response to every user action. Interactive elements are highlighted briefly when tapped, progress indicators communicate the status of long-running operations, and animation and sound help clarify the results of actions.

## Metaphors
People learn more quickly when an app’s virtual objects and actions are metaphors for familiar experiences—whether rooted in the real or digital world. Metaphors work well in iOS because people physically interact with the screen. They move views out of the way to expose content beneath. They drag and swipe content. They toggle switches, move sliders, and scroll through picker values. They even flick through pages of books and magazines.

## User Control
Throughout iOS, people—not apps—are in control. An app can suggest a course of action or warn about dangerous consequences, but it’s usually a mistake for the app to take over the decision-making. The best apps find the correct balance between enabling users and avoiding unwanted outcomes. An app can make people feel like they’re in control by keeping interactive elements familiar and predictable, confirming destructive actions, and making it easy to cancel operations, even when they’re already underway.

Making sure that the user has confirmation if redirects are happening or dangerous actions have been taken leaves the user feeling comfortable and in control of the app. If the app seems to have a mind of it's own, then the user will be frustrated and will not know what is going on, which is a bad user experience we always want to avoid.

<span id="apples-mvc-pattern"></span>
## Apple’s MVC Pattern
The Model-View-Controller (MVC) design pattern assigns objects in an application one of three roles: model, view, or controller. The pattern defines not only the roles objects play in the application, it defines the way objects communicate with each other. 

* The Model is where your data resides. Things like persistence, model objects, parsers and networking code normally live there.
* The View layer is the face of your app. Its classes are typically reusable, since there aren’t any domain-specific logic in them. For example, a UILabel is a view that presents text on the screen, and it’s easily reusable.
* The Controller mediates between the view and the model, typically via the delegation pattern. In the ideal scenario, the controller entity won’t know the concrete view it’s dealing with. Instead, it will communicate with an abstraction via a protocol. A classic example is the way a UITableView communicates with its data source via the UITableViewDataSource protocol.

<span id="the-view-layer"></span>
### The View Layer
When a user interacts with your app, they are interacting with the view layer. The view is considered the “dumb” part of your app, since it shouldn’t contain any business logic. In addition to points of interaction, the view is responsible for presenting data to the user that has been operated on (or not) from the models and controllers. In code terms, you’ll normally see:
* UIView subclasses. These range from a basic UIView to complex custom UI controls.
* A UIViewController (arguably). Since a UIViewController is strongly coupled with its own root UIView and its different cycles (loadView, viewDidLoad), I personally consider it to be part of this layer, but not everyone agrees.
* Animations and UIViewController transitions.
* Classes that are part of UIKit/AppKit, Core Animation and Core Graphics.

### Introduction to Xamarin.Forms Styles
Styles allow the appearance of visual elements to be customized. Styles are defined for a specific type and contain values for the properties available on that type. Xamarin.Forms applications often contain multiple controls that have an identical appearance. For example, an application may have multiple Label instances that have the same font options and layout options, as shown in the following XAML code example:

`
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="Styles.NoStylesPage"
    Title="No Styles"
    IconImageSource="xaml.png">
    <ContentPage.Content>
        <StackLayout Padding="0,20,0,0">
            <Label Text="These labels"
                   HorizontalOptions="Center"
                   VerticalOptions="CenterAndExpand"
                   FontSize="Large" />
            <Label Text="are not"
                   HorizontalOptions="Center"
                   VerticalOptions="CenterAndExpand"
                   FontSize="Large" />
            <Label Text="using styles"
                   HorizontalOptions="Center"
                   VerticalOptions="CenterAndExpand"
                   FontSize="Large" />
        </StackLayout>
    </ContentPage.Content>
</ContentPage>
`

<span id="the-controller-layer"></span>
### The Controller Layer
* The controller layer is the least reusable part of your app, because it involves your domain-specific rules. It should be no surprise that what makes sense in your app probably wouldn’t make sense in someone else’s.
* Usually, you’ll see classes from this layer deciding things like:
* * What should be accessed first: the persistence or the network?
* * How often should you refresh the app?
* * What should the next screen be and in what circumstances?
* * If the app goes to the background, what should be cleaned?

<span id="the-model-layer"></span>
### The Model Layer
* The model layer is not as self-explanatory as it may seem.
* As you would expect, it will have your model objects, potentially covering most of the layer surface.
* I find the following components to also be part of the model layer:
* * **Network Code**. The shape should be something like this. Ideally, you’d only use a single class for network communication across your entire app.
* * **Persistence Code**. You would implement this with Core Data or simply by saving an NSData blob directly to disk.
* * **Parsing Code**. Any objects that parse network responses and the like should be included in the Model layer as well.

<span id="android-activities"></span>
## Android Activities
The Activity class defines the following call backs i.e. events. You don't need to implement all the callbacks methods. However, it's important that you understand each one and implement those that ensure your app behaves the way users expect.

**Android Activities**
* **`onCreate()`** - This is the first callback and called when the activity is first created.
* **`onStart()`** - This callback is called when the activity becomes visible to the user.
* **`onResume()`** -  This is called when the user starts interacting with the application.
* **`onPause()`** -  The paused activity does not receive user input and cannot execute any code and called when the current activity is being paused and the previous activity is being resumed.
* **`onStop()`** -  This callback is called when the activity is no longer visible.
* **`onDestroy()`** -  This callback is called before the activity is destroyed by the system.
* **`onRestart()`** - This callback is called when the activity restarts after stopping it.

<span id="maximizing-shared-code"></span>
## Maximizing shared code
Developing with Xamarin will always include platform specific code, averaging between 15-30%. Using Xamarin Forms reduces this platform specific code by sharing the UI definition.

### What is sharable?
In general, a method that does not depend on a platform or device is sharable, including: 
* Business or processing logic
* Parsing operations
* Web service access code
* Database work
* Async tasks

### What is NOT sharable?
* Accessing system information
* Accessing files and/or folders on the device
* Accessing personal information
* Using external devices

Providing an abstraction over the specific API will allow you to call the method from shared code. When you run into a situation where you need to use a platform-specific feature from your shared code, you will need to create an abstraction over the feature. Before you go through that effort however, you should look to see if an abstraction already exists. Here are some good places to look:

* Xamarin.Social	- The Xamarin.Social component provides an abstraction for popular social networking frameworks such as Facebook and Twitter.
* Xamarin.Auth - Xamarin.Auth provides a cross-platform implementation for client-side OAuth interactions.
* Xamarin.Mobile - Xamarin.Mobile provides an abstraction for common mobile services such as the camera.
* Open source plugins - A big list of community-created cross-platform plug-ins.
* .NET Foundation - The .NET Foundation has a bunch of open-source code.
* NuGet	- NuGet is the place to find shared binary components

<span id="visual-studio-xamarin-live-player"></span>
# Visual Studio Xamarin Live Player
Xamarin Live Player is a new tool addition to visual studio that allows windows users to test their app on their phone device. To use this feature you must first have:
* 2017 Visual Studio
* Xamarin addon package
* A Windows PC or Mac
* An iPhone or Android

### Step 1:
On your phone download the Xamarin Live Player app

### Step 2:
In Visual Studio go to Tools > Options > Xamarin > Other > and select the checkbox to enable Xamarin Live Player

### Step 3:
In Visual Studio go to Tools > Xamarin Live Player > Manage Devices...
A window will popup with a QR code. On your phone go into the Xamarin Live Player app and scan the QR code. It should say that your device is connected to Visual Studio.

### Step 4:
In Visual Studio close the window with the QR code on it. Click the drop down box next to the green arrow to run the program. Select your mobile device as the device you wish to test your app on.

### Step 5:
In visual studio click the green arrow (or F5) to run the program. Your mobile device will now simulate the app you created on your Windows PC or Mac.

<span id="installing-xamarin"></span>
# Installing Xamarin

<span id="windows"></span>
## Windows
Xamarin can be installed as part of a new Visual Studio 2019 installation, with the following steps:
1. Download Visual Studio 2019 Community, Visual Studio Professional, or Visual Studio Enterprise from the [ Visual Studio](https://visualstudio.microsoft.com/vs/) page (download links are provided at the bottom).
2. Double-click the downloaded package to start installation.
3. Select the Mobile development with .NET workload from the installation screen:
![](https://docs.microsoft.com/en-us/xamarin/get-started/installation/windows-images/vs2019-mobile-dev-workload-sml.png)
4. When you are ready to begin Visual Studio 2019 installation, click the Install button in the lower right-hand corner:
![](https://docs.microsoft.com/en-us/xamarin/get-started/installation/windows-images/vs2019-click-install.png)
Use the progress bars to monitor the installation: ![](https://docs.microsoft.com/en-us/xamarin/get-started/installation/windows-images/vs2019-progress-bars.png)
5. When Visual Studio 2019 installation has completed, click the Launch button to start Visual Studio:
![](https://docs.microsoft.com/en-us/xamarin/get-started/installation/windows-images/vs2019-launch.png)

<span id="updating-an-existing-windows-installation"></span>
### Updating an existing Windows installation
Xamarin can be added to existing installations of Visual Studio with the following steps:
1. Find the Visual Studio Installer on your computer.
For example, on a computer running Windows 8.1, hover over the lower right, select Find (the magnifier), and type Visual in the search box, then scroll to the listed Visual Studio Installer. On a computer running Windows 10, select Start, scroll to the letter V, and find it listed as Visual Studio Installer:<br/>
![](https://docs.microsoft.com/en-us/visualstudio/install/media/vs-2019/vs-installer-windows-start.png?view=vs-2019)
1. Open the installer by clicking on it. You will need to have administrator access.You can also find the installer here: C:\Program Files (x86)\Microsoft Visual Studio\Installer\vs_installer.exe
1. In the installer, look for your installed version of Visual Studio. Select it and choose Modify.
1. Choose the Workloads tab
1. Under Desktop & Mobile, check the box for the Mobile development with .NET workload 
![](https://docs.microsoft.com/en-us/xamarin/get-started/installation/windows-images/vs2019-mobile-dev-workload-sml.png)
1. Click install

Apple licensing requires the app be built on a Mac. Instead of compiling from a Mac, Xamarin provides a network connected Mac called the Xamarin Mac Agent to perform the build and simulation. *(Remote login must be enabled on the Mac)*

<span id="mac"></span>
## Mac
Latest XCode is required, meaning the latest MacOS is likely required.

Download Xamarin Unified Installer from [Xamarin.com](https://www.xamarin.com) or [Microsoft](https://visualstudio.microsoft.com/xamarin/). Or download Visual Studio for Mac, which includes Android SDK Tools.

<span id="linux"></span>
## Linux
Unfortunately there is no current distribution of Xamarin for Linux. According to Miguel de Icaza, a member of the Xamarin team, "The problem with supporting Linux is that we would need to create a self-contained Mono packaging for all of the bits we ship since most Linux distributions are slightly off when it comes to Mono." This is a conscious decision by the dev team and there is no current plan to do so. However, the Wine emulator available to most Linux distributions can be used as a workaround.

<span id="accelerate"></span>
# Android Emulator Troubleshoot/ Hardware Acceleration

* In the event that an android device is not available for USB connection, Visual Studio offers the convenience of Android emulation. However, as running an emulation may tax the computer's performance, you will need to utilize hardware acceleration on your computer. Without it, the emulation will not run as smoothly or may not run at all when debugging. 

* We can achieve a smooth emulation by utilizing Window's virtualization feature. (Virtualization is the creation of a virtual version of a device, like a server, storage device, or this instance a mobile android device).

* As it is the preferred accelerating hardware, Microsoft's Hyper-V is what should be checked for on the computer first: within the command prompt, enter "systeminfo". At the bottom of the results, if your hardware comes equipped with Hyper-V, you will see next to "Hyper-V Requirements", VM Monitor Mode Extensions, Virtualization Enabled in Firmware, Second Level Address Translation, and Data Execution Prevention Available all set to the value of "YES". 

* At this point, the final step would be to check the Hyper-V option, (along with the Hyper-V platform, Hyper-V Hypervisor, and Hyper-V Services which are found via droplist) within the "Turn Windows features on or off", found by Windows searching Windows features. You will be prompted to restart your computer.

* If the emulator fails to start at all, check that the proper tools are installed. HAXM may not be selected by default in some configurations even though it is required to run the emulator. To resolve this, check the configuration from the device manager in Visual Studio and verify the checkbox for HAXM is marked. If it is marked or it gets marked and the problem persists, verify the latest version of HAXM is installed on the machine via Intel's website. This is not automatically done in Visual Studio and may be required to use the emulator.

### If HYPER-V is NOT available:

* If the Hyper-V requirements are not present, you can accelerate using HAXM (Intel's Hardware Accelerated Execution Manager). To begin, check to see if you might have it installed by `sc query intelhaxm` within the command prompt. Under the SERVICE_NAME, if you see the name, it's clear that you're already equipped with the hardware accelerator. 

* Otherwise, you'll have to install it via https://github.com/intel/haxm/releases/tag/v7.5.2 .

*Note, you may have to turn on Virtualization via BIOS on your device.

<span id="sdk-setup"></span>
# SDK Setup
I found setting up the SDK as a not very intuitive process.  Here is a step by step link on how to install for visual studio on windows:
https://docs.microsoft.com/en-us/xamarin/android/get-started/installation/android-sdk?tabs=vswin

#Other Resources
MOSH Video About Xamarin - https://www.youtube.com/watch?v=93ZU6j59wL4
Xamarin's YouTube Channel - https://www.youtube.com/channel/UCe-f02uZgEXdHmHpC3loAQg

<span id="inside-the-project-to-see-each-folder-and-its-purpose"></span>
## Inside the Project to see each Folder and its purpose:

* **Properties** – Contains the AndroidManifest.xml file that describes all of the requirements for the Xamarin.Android application, including name, version number, and permissions. The Properties folder also houses AssemblyInfo.cs, a .NET assembly metadata file. It is a good practice to fill this file with some basic information about your application.

* **References** – Contains the assemblies required to build and run the application. If you expand the References directory, you'll see references to .NET assemblies such as System, System.Core, and System.Xml, as well as a reference to Xamarin's Mono.Android assembly.

* **Assets** – Contains the files the application needs to run including fonts, local data files, and text files. Files included here are accessible through the generated Assets class. 

* **Resources** – Contains application resources such as strings, images, and layouts. You can access these resources in code through the generated Resource class. The Android Resources guide provides more details about the Resources directory. The application template also includes a concise guide to Resources in the AboutResources.txt file.

<span id="resources"></span>
## Resources
The Resources directory contains four folders named drawable, layout, mipmap and values, as well as a file named Resource.designer.cs.

* **drawable** – The drawable directories house drawable resources such as images and bitmaps.

* **mipmap** – The mipmap directory holds drawable files for different launcher icon densities. In the default template, the drawable directory houses the application icon file, Icon.png.

* **layout** – The layout directory contains Android designer files (.axml) that define the user interface for each screen or Activity. The template creates a default layout called Main.axml.

* **values** – This directory houses XML files that store simple values such as strings, integers, and colors. The template creates a file to store string values called Strings.xml.

* **Resource.designer.cs** – Also known as the Resource class, this file is a partial class that holds the unique IDs assigned to each resource. It is automatically created by the Xamarin.Android tools and is regenerated as necessary. This file should not be manually edited, as Xamarin.Android will overwrite any manual changes made to it.

The platform was built by the developers behind Mono, an open source development platform based on the .NET Framework, led by Miguel de Icaza and first introduced in 2001. The Xamarin company was founded on May 16, 2011.


However, unlike its predecessor, Xamarin was created as a commercial project until the company was acquired by Microsoft in 2016. Xamarin became a popular cross-platform product for developing mobile apps within the Microsoft ecosystem. This acquisition broke the financial barrier for using Xamarin. As Microsoft made Xamarin SDK open-source, it became part of Xamarin Visual Studio Integrated Development Environment.

The platform has two major products: Xamarin.iOS and Xamarin.Android. In the case of iOS, the source code is compiled directly into native ARM assembly code (Ahead-of-Time compilation), while Android Xamarin apps are first compiled down to Intermediate Language and then – into native assembly code at runtime (Just-in-Time compilation). However, in both cases the process is automated and tailored to handle such issues as memory allocation, garbage collection, and platform interoperability by default.

<span id="profiling-and-analysis"></span>
# Profiling and Analysis
Xamarin Profiler is a stand alone application that is used to analyze Xamarin applications. It analyzes the program while it is running to gather data about how your app is running on a more granular level.
## Allocations
The allocations tool gathers information about memory usage so that developers can see what actions and processes trigger jumps in memory usage and where optimization may be helpful.
## Time Profiler
The time profiler measures the amount of time that it takes an application to complete a method. This information can help developers see what methods are slowing down the application, and can thus modify them if needed.

<span id="Testing"></span>
## Testing
Xamarin in .NET visual studio allows for testing in the program for different Platforms with little trouble. Testing can be done on specific phone types as well.  For best practices, testing the program on multiple systems is necessary for adequate reliability. While emulators are useful, testing on physical hardware is the final test before your Xamarin app can be published. Testing can also be done in the cloud, which different store fronts offer. A common one to use is App Center Test on Ios and Android.  For unit testing in Xamarin, Apple iOS' use Touch.Unit which uses JUnit and NUnit writing tests. For Andoid, the open source version of Touch.Unit is call Andr.Unit, which can be obtained form github.

### The App Lifecycle

The base application class contains three basic lifecycle methods: **OnStart**, **OnSleep**, and **OnResume**
There are also methods for executing code on **PageAppearing** and **PageDisappearing**
* **OnStart** - called when the application starts
* **OnSleep** - called each time the application goes to the background
* **OnResume** - called when the application is resumed, after leaving the background

Note that there is no method called when the app is terminated.

* **PageAppearing** - raised when a page is about to appear on the screen
* **PageDisappearing** - raised when a page is about to disappear from the screen

These events can be used to track pages as they are loaded and unloaded.

The collection of these events/methods demonstrates the app lifecycle, as it is started, sent to the background, used, and eventually terminated.
