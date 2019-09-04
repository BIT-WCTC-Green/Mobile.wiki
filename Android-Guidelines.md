# Visual Design and User Interaction
## Menu Placement / Action Bar
* Menu is placed on the top left of the screen.
* Action bar is on the top right of the screen and can be used to navigate between pages of the app. These pages are by default set as a triple vertical dot icon, but it can be replaced by images or text.

## Standard Design
* The app does not redefine the expected function of a system icon (such as the Back button).
* The app does not replace a system icon with a completely different icon if it triggers the standard UI behavior.
* If the app provides a customized version of a standard system icon, the icon strongly resembles the system icon and triggers the standard system behavior.
*The app does not redefine or misuse Android UI patterns, such that icons or behaviors could be misleading or confusing to users.

## Navigation
* The app supports standard system Back button navigation and does not make use of any custom, on-screen "Back button" prompts which all dialogs are dismissable using the Back button.
* Multiple forms of navigation should not be used in conjunction with each other (such as having one bottom navigation menu and a separate right menu). A common exception to this is having a "more" icon in the app bar which open a side pane that includes further options.

## Menus
##### Menu Principles
* Nimble - Menus should be easily opened, closed, and interacted with.
* Contextual - Menu content should be based on user needs.
* Scannable - The user must be able to easily scan menu items.
##### Menu Types
* Dropdown - Displays a list of options that is visible only when triggered by an icon, button, or other action.
* Exposed dropdown - Displays currently selected option above the list of options. Some variations may include user input.
##### Menu Placement
* Elevation - In front of all other permanent user interface elements.
* Height - Maximum height at least one row less than the height of the app's user interface.
* Position - Relative to the edge of the screen or browser.
  * Usually appears next to (or in front of) the element that generated their display.
  * Can appear to the left, right, or above the generating element if menu is cut off by the browser or screen edge.
* Menu should not be activated by a button placed away from it (a button on the right should not open a side menu on the left)

## Contained Buttons

### Selection

Selection should be obvious to users and recognizable. Selections can show something like a circle being filled in, or color changing darker to indicate that selection is happening. Without an indicator like this it can be difficult for users to know the functionality exists, or how to use it. Selections can be check boxes, radio buttons, or a switch in most cases. Selections can be used to add, delete, share, and do other actions to items within an application.

#### Mobile
* On mobile devices selection mode should be activated by pressing and holding on something that can be selected.
* For example if you want to select items to delete off of a checklist you should be able to press and hold on that item, and have a selection screen appear.
* This would allow you to either click delete, exit the selection by clicking on an escape button or the selected item, or select more items in the checklist.
* You could also incorporate gestures to you app for selecting items in the list and swiping down to other items for a quick select, unless you already have gestures like swiping left or right to view other tabs.

#### Desktop
* Desktops should not display check boxes unless selection mode is activated, unless the menu is only for selecting items. 
* For example you should only display check boxes if your app is composed mainly of a checklist of items to do and you are checking them off as done.
* If your app just displays something like music in a playlist it should have no check boxes, unless you select and item first. This could enable the user to select a song, then check more songs they may want to add or delete to their playlist.

Buttons must:
* Buttons should indicate that they can trigger an action.
* Buttons should be easy to find among other elements, including other buttons.
* A button’s action and state should be clear.

A contained button is assigned values for a specific color, shape, and type family. By default, contained buttons have the following default values:
* The color is #6200EE
* The text is 14pt, Roboto, Medium, and all caps
* The corners have a rounded radii of 4dp Notifications
* Notifications are persistent only if related to ongoing events (such as music playback or a phone call).
* Notifications do not contain advertising or content unrelated to the core function of the app, unless the user has opted in.

## Floating Action Button (FAB)

### Usage
- It appears in front of all screen content
- Usually appears as a circular shape
* FABs come in three types 
	1. Regular
	2. Mini
	3. Extended

- It should represent the primary action of the app to do a constructive action (create, share explore)
- They are not required on every screen of the app
- There should not be multiple FABs on the screen
	- Two FAB's are ok if they perform distinct, yet equally important, actions.

### Anatomy
1. Container
2. Icon
  * Non-standard icons should not be used (do not use a settings icon to access the homepage content)

## Notifications
* Notifications are persistent only if related to ongoing events (such as music playback or a phone call).
* Notifications do not contain advertising or content unrelated to the core function of the app, unless the user has opted in.

The app uses notifications only to:
* Indicate a change in context relating to the user personally (such as an incoming message), or
Expose information/controls relating to an ongoing event (such as music playback or a phone call).





# Functionality
Link to functionality: 
https://developer.android.com/docs/quality-guidelines/core-app-quality#fn	
* Functionality - the app should work as expected from a users perspective
* Permissions: absolute minimum of permissions, without access to sensitive data or costing the user money (accessing calls, SMS). Core capability is the only sensitive data that should be accessed.  
* Install location:   Needs to act normal on an SD card if its supported.
* Audio: Doesn’t play audio if app is not in foreground or not being used, unless this is a core feature (music app).  Audio resumes when app returns to the foreground or indicates that it is paused when it returns to the screen.
* UI and Graphics: Supports both orientations quickly (landscape and portrait) and shows same features and fills the screen.  
* User/app state: It shouldn’t be running if it is not in use (i.e keeping GPS power-on).  It shouldn’t run in background unless it is a core feature. The app accurately resumes the app when it last accessed, or as closely as possible to the previous state.


# Compatibility, Performance, and Stability
Compatability, performance and stability

https://developer.android.com/docs/quality-guidelines/core-app-quality

Stability - The app does not crash, force close, freeze, 
            or otherwise function abnormally on any targeted device

Performance - The app loads quickly or provides onscreen feedback to the user 
              (a progress indicator or similar cue) if the app takes longer than 
              two seconds to load. With StrictMode enabled 
              (see StrictMode Testing, below), no red flashes 
              (performance warnings from StrictMode) are visible when exercising 
              the app, including during game play, animations and UI transitions, 
              and any other part of the app.

SDK - The app runs on the latest public version of the Android platform without 
      crashing or loss of core function. The app targets the latest SDK by 
      setting the targetSdk value to minimize the use of any platform-provided 
      compatibility fallbacks. The app is built with the latest SDK by setting 
      the compileSdk value.

Battery - The app supports power management features in Android 6.0+ 
          (Doze and App Standby) properly. In the case where core functionality 
          is disrupted by power management, only qualified apps may request an 
          exemption.

Media - Music and video playback is smooth, without crackle, stutter, or other 
        artifacts, during normal app use and load.

Visual quality - The app displays graphics, text, images, and other UI 
                 elements without noticeable distortion, blurring, or pixelation.

The app provides high-quality graphics for all targeted screen sizes and form factors.
No aliasing at the edges of menus, buttons, and other UI elements is visible.
The app displays text and text blocks in an acceptable manner. Composition is acceptable in all supported form factors. No cut-off letters or words are visible. No improper word wraps within buttons or icons are visible.
Sufficient spacing between text and surrounding elements.

# Security
App data storage should always be stored internally. When external data is being accessed, it should first be verified. Also, no personal or sensitive user data should be logged to the system or app-specific log.

If sensitive or user data is required for the application to run the app must get the users permission first to access the data. Furthermore any data transferred between user and application must be encrypted to protect the user from anyone snooping on the network.

Guidelines for WebViews include to disable JavaScript (if possible) as well as only loading whitelisted content.

Network security guidelines include encrypting all network traffic via SSL/TLS and that the application itself declares a network security configuration.

When cryptography is used within the app, the app should use strong, platform-provided cryptographic algorithms and should not implement custom algorithms. When using a random number generator, it should be cryptographically secure.

Some other key security points include that the app does not dynamically load code from outside the app's APK. Also, all libraries, SDKs, and dependencies should be up to date.

# Google Play
## Policies 
* Ensure that the app strictly adheres to the terms of the Google Play Developer Content Policy.
* App maturity level is appropriately set.
* Power management features are supported. (Android 6.0+)
**Note:** In the case where core functionality is disrupted by power management, only qualified apps may request an exemption.
## App Details Page
### Featured graphic follows guidelines.
* High quality
* Does not resemble an advertisement
* Doesn’t contain device images or screenshots
* Legible on smallest targeted screen size
Screenshots and videos must not show or reference non-Android devices or represent the experience of your app in a misleading way.
## User Support
* User reported bugs are addressed if they are reproducible and occur on many devices, or if the app is popular or new.
If a bug occurs on only a few devices, you should still address it if those devices are particularly popular or new.
# Testing Procedures
These main procedures help discover various types of quality issues with your app. You can use more specific tests to create your own test plans. 


### Core Suite
Navigate to all parts of the app – all screens, dialog's, settings and all user flows

•	App allows for editing or content creation make sure to enter those flows to create or modify content

•	Introduce transient changes in network connectivity, battery function, GPS, system load, etc…

Press Home Key, then relaunch the app

Switch to another running app and switch back to test app under Recent app switcher

Press Back Button 

Rotate device between landscape and portrait orientation at least three times

Test “Running” tab – switch to another app and test app into the background. Setting and check whether the test app has any services running while in the background

Press the power button to put device to sleep and again to wake up
Lock the device when power button is pressed, Press the power to sleep, then press the Power again to wake, then unlock the device
Slide-out keyboard, slide the keyboard in and out at least once

Text external display ports

Trigger and observe notifications of all types the app can display


### Install on SD Card
Repeat Core Suite while running the app of an SD card

### Hardware Acceleration
Repeat Core Suite while hardware acceleration is enabled

### Performance & Stability
Make sure the app will be stable with the latest release of Android

### Performance Monitoring
Make sure the app doesn’t slow down the phone.

### Battery 
Repeat Core Suite across normal battery cycles

### Security 
Review the process of data transfer

Review the data stored in external storage areas such as cloud storage and SD cards.

For each WebView, attempt to navigate to sites and content that are outside of your control.

### Google Play 
Review access to user’s Google Play accounts

### Payments 
Review transaction methods and access

### StrictMode 
StrictMode is used to test app performance and alerts you if background processes are affected 

# Usability
## Accessibility
One part of usability for Android is making apps accessible to people with different disabilities like hearing impairment, loss of vision, broken hand, etcetera.
_Tips:_ 1) Create clear, simple layouts; 2) Be accommodating in design (think of this ahead of time, not as an after thought); 3) Use specific, assistive tools to make things easier

# Assistive technology
Assistive technology helps increase, maintain, or improve the funcitonal capabilities of individuals with disabilities, through devices like screen readers, magnification tools, and hearing aids.

## Screen readers
A **screen reader** is a program that uses a braille display or reads text aloud, such as Google's screen reader [TalkBack](https://support.google.com/accessibility/android/answer/6283677?hl=en&amp;ref_topic=3529932). Content can be labelled for those who use screen readers or experience a text-only version of your UI.

### Navigation with a screen reader
Screen readers give users multiple ways to navigate a screen, including:
* **Explore by touch:** Touch interface screen readers allow users to run their finger over the screen to hear what is directly underneath. This provides the user a quick sense of an entire interface. Or the user can quickly move to a UI element from muscle memory. In TalkBack, this feature is called “explore by touch”. To select an item, the user double taps.
* **Linear navigation:** Users may also move focus by swiping backwards or forwards on screen to read pages linearly, from top to bottom. This allows users to hone in on certain elements. In TalkBack, this is called linear navigation.

Users can switch between both “explore by touch” and “linear navigation” modes.

### Navigation by landmark
Some assistive technologies allow users to navigate between page landmarks, such as headings, when these landmarks use the appropriate semantic markup.

## Directional controllers

Hardware or software directional controllers (such as a D-pad, trackball, or keyboard) allow users to jump from selection to selection in a linear fashion.

# Material Environment 
Material Design reflects the qualities of the real world. So, whatever you have in mind for designing, consider what it would actually look like and how you would interact with it if there were a physical model that you were dealing with. 
### Depth 
Just as in real life, material deals with 3 dimensions of depth, x,y, and z. 
The x and y dimensions can be manipulated, but always treat the z dimension as a uniform size. DO NOT make things "deeper" or thicker. Imagine dealing with pieces of paper: if you want something to appear on top, the paper would be stacked atop the others. That's what Material Design is shooting for. 

*Additionally, resist the urge to add artificial shadows to make something appear to be "on top".Don't try to use shadows if you're not elevating a surface.

### Attributes
material surfaces behave like rigid surfaces (that remain the same size), are Stretchable(use your imagination), and are Pannable (surface pans across content until limit is set,then it behaves like a rigid object)
 
### Layout
Understanding layout - Material Design layouts encourage consistency across platforms, environments and screen sizes by using uniform elements and spacing.

3 things you should focus on are predictability (user shouldn't have to think twice about where to find things), Consistency, and Responsiveness. More over, the grid layout is similar to CSSGRID: where you have columns, and gutters. Unlike cssgrid however, you don't have the rows (at least explicitly). The rows are created by manipulating the gutters and having them split the columns horizontally. 
## spacing
the grid should follow an 8dp grid--to translate well to mobile, tablet, or desktop. 
- use 4dp for iconography, typography, and other similar components. 

## Pixel Density
Screen density = Screen width or height in pixels/ Screen width or height in inches.

Density-independent pixels, often written as dp but pronounced "dips" are flexible units that scale to have uniform dimensions on any screen. They provide a flexible way to accommodate a design across platforms.

## Scalable pixels(sp)
serve the same purpose as density-independent pixels, but for fonts. The primary reason difference between an sp and a dp is to preserve a user's font settings. Users who have larger text settings for accessibility will see font sizes match their text size preferences.

### Responsive layout grid 
The responsive layout grid adapts to screen size and orientation ensuring consistency across layouts.

## breakpoints 
a breakpoint is the range of predetermined screen sizes that have specific layout requirements. At a given breakpoint range, the layouts adjust to suit the screen size and orientation.

## Color
Needs to be applied to UI elements in a meaningful way.

### Consistency
Color should be consistent and compatible with the brand its representing.

### Distinction
Color should be used in a way that elements are distant by having sufficient contrast.

### Intentionality
Color should be used purposefully to convey a meaning by way of relationship between elements.

### Dark Theme Principles

- Darken with grey - Dark grey should be used, rather than black, for elevation when a wide range of depth is needed.

- Color with accents - Colored accents should be limited as the majority of space should be dark surfaces.

- Conserve energy - Reduce the use of light pixels in order to conserve battery life.

- Enhanced accessibility - Accessibility color contrast standards must be met in order to accommodate users with low vision.