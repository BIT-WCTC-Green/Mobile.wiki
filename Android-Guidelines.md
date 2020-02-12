# Build for billions
The markets with the fastest growing internet and smartphone penetration can have some challenging issues, such as:
* Slow, intermittent, or expensive connectivity.
* Devices with screens, memory, and processors that may be less capable than devices in other markets.
* Limited opportunities to recharge batteries during the day.
To help your app succeed and deliver the best possible experience in developing markets, we've put together some advice on how to address these issues.
* Understanding accessibility and increasing app visibility.
* Security – To protect the users and your app.
* API compatibility.
* The Copyright protected act.


The practices described in this section are relevant to all apps, not only apps published in developing markets. Apps that use memory, power, and network bandwidth efficiently will perform better in any market and produce a better experience for all users.

# Design for Android
Android users expect your app to feel intuitive. Fortunately, the way to do this is easy. Just make your Android app's look and behavior consistent with the Android platform.
Simply follow 
1. material design guidelines (for visual components and navigation patterns) and 
1. quality guidelines (for compatibility, performance, security, and more), to create a better experience for your users.

**[Material Design Basics](#material-design-basics)**
The Material Environment overview is described below. 
Mostly we think of [Components](https://material.io/guidelines/components/bottom-navigation.html) when discussing Material Design. But [Patterns](https://material.io/guidelines/patterns/confirmation-acknowledgement.html), [Animation](https://material.io/guidelines/motion/material-motion.html), [Style](https://material.io/guidelines/style/color.html) (including color scheme), and [Usability](https://material.io/design/usability/accessibility.html) also are part of Material Design.

Material Design comes designed with a default theme that can be used right from the get-go. Default colors are implemented for primary, secondary, and alternatives. This default theme includes additional colors that define your UI, such as the colors for backgrounds, surfaces, errors, typography, and iconography. All of these colors can be customized for your app.  These default base set colors will provide a good starting point to design the outline of each asset to the application.

## UI should always be interactive
Apps that are unresponsive when performing background activity feel slow and reduce user satisfaction. Ensure your app always has a responsive UI regardless of any background activity. Achieve this by performing network operations or any heavy-duty operations in a background thread—keep the UI thread as idle as you can.
Material Design apps use minimal visual changes when loading content by representing each operation with a single activity indicator. Avoid blocking dialogs with loading indicators.
Empty states occur when a view has no content to show. It might be a list that has no items or a search that returns no results. Avoid empty states using starter, educational, or best match content. When these options aren’t applicable display a non-interactive image and a text tagline that tell the user what they’ll see when there is something to display.
### Icon sizes
When creating an icon, view and edit it at 400% (192 x 192 dp), which will display edges at 4dp. By maintaining this ratio, any changes to the original will be scaled up or down proportionally, which preserves sharp edges and correct alignment when the scale is returned to 100% (48dp).

### Primary color
A primary color is the main color for your application's theme as it appears the most frequently throughout each page.  You can create a color theme for your app using your primary color, as well as alternatives for a dark or light version of the theme.

**Quality Guidelines**
There are basic [core concepts](https://developer.android.com/docs/quality-guidelines/core-app-quality?hl=en) to guide quality: standards for navigation, notifications, installation location, and more. The app must be stable and load quickly. Its data must be secure. See all the core considerations [here](https://developer.android.com/docs/quality-guidelines/core-app-quality?hl=en).
Additional guidelines are specific to types of mobile device, such as [tablets](https://developer.android.com/docs/quality-guidelines/tablet-app-quality?hl=en), [cars](https://developer.android.com/docs/quality-guidelines/car-app-quality?hl=en), [television](https://developer.android.com/docs/quality-guidelines/tv-app-quality?hl=en), and [wearables](https://developer.android.com/docs/quality-guidelines/wear-app-quality?hl=en) (watches, FitBits, etc.).

# Visual Design and User Interaction
## Menu Placement / Action Bar
* Menu is placed on the top left of the screen.
* Action bar is on the top right of the screen and can be used to navigate between pages of the app. These pages are by default set as a triple vertical dot icon, but it can be replaced by images or text.



## Standard Design
* The app does not redefine the expected function of a system icon (such as the Back button).
* The app does not replace a system icon with a completely different icon if it triggers the standard UI behavior.
* If the app provides a customized version of a standard system icon, the icon strongly resembles the system icon and triggers the standard system behavior.
*The app does not redefine or misuse Android UI patterns, such that icons or behaviors could be misleading or confusing to users.
* It is recommended to use material design color palettes for your apps. There are several tools available for picking your color palette with several recommended colors to choose from. 
* It is also important for your app to have a consistent color scheme. This means pick a few colors to use throughout your app and only use those colors.  
* Understanding user’s need can improve an app usage, this include adding a helpful accessibility for the vision or hearing impaired and or voice prompt for other situational impaired users.

## Navigation
##### Navigation Principles
* The app supports standard system Back button navigation and does not make use of any custom, on-screen "Back button" prompts which all dialogs are dismissable using the Back button.
* Pressing the Home button at any point navigates to the Home screen of the device.
* Multiple forms of navigation should not be used in conjunction with each other (such as having one bottom navigation menu and a separate right menu). A common exception to this is having a "more" icon in the app bar which open a side pane that includes further options.
##### Navigation Directions

**Lateral navigation**
* refers to moving between screens at the same level of hierarchy. An app’s primary navigation component should provide access to all destinations at the top level of its hierarchy.

**Forward navigation**
* refers to moving between screens at consecutive levels of hierarchy, steps in a flow, or across an app. Forward navigation embeds navigation behavior into containers (such as cards, lists, or images), buttons, links, or by using search.

**Reverse navigation**
* refers to moving backward through screens either chronologically (within one app or across different apps) or hierarchically (within an app). Platform conventions determine the exact behavior of reverse navigation within an app.
## Transitions
Transitions move the application from one page or element to another. During transitions, UI elements can behave in four ways:
1. Persistent: The UI element transforms by moving or changing, but it remains onscreen throughout the transition process
2. Outgoing: The UI element starts onscreen, but moves offscreen or disappears during the transition
3. Incoming: The UI element moves onscreen or fades in during the transition
4. Static: The UI element does not change during the transition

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

Positioning:
When present, FABs are displayed on bottom app bars in one of two ways:
* Overlap: The FAB is at a higher elevation than the bottom app bar, and has no effect on the bar’s shape.
* Inset: The FAB is at the same elevation as the bottom app bar, and the bar shape transforms to let the FAB dock in a notch carved into the bottom app bar.

## Notifications
Notifications are brief messages that users can access at any time from the status bar. They provide updates, reminders, or information that's important. Touching a notification opens the associated app.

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
* Connectivity: The app should notify users when connectivity is lost, but should have a usable offline state, allowing the user to still preform some actions locally that will be preformed when the connection is restored. Slower connections should cause the app to prioritize relevant data and applications should detect changes in the network and adapt accordingly. Image loading libraries and local caching assist in reducing the amount of data needing to be transferred.

# Compatibility, Performance, and Stability
Compatibility, performance and stability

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

# Core app quality
* Before publishing your apps, test them against these criteria to ensure they function well on many devices and meet the android standards. 
* Visual design and user interaction - these criteria ensure that your app provides stand Android visual design and interaction patterns where appropriate for appropriate, for a consistent and intuitive user experience.
* Functionality - These criteria ensure that your app provides the expected functional behavior, with the appropriate level of permissions
* Compatibility, performance, and stability - These criteria ensure that apps provide the compatibility, performance, stability, and responsiveness expected by users.
* Security - These criteria ensure that apps handle user data and personal information safely.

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


## Google Play Games Services
### Sign-in Requirements
* provide sign-in option 
* Do not request unnecessary scopes when creating sign-in client
* Allow players to stay signed-in 
* Provide players an option to sign 
* Remember if players declined to sign-in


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
_Tips:_ 1) Create clear, simple layouts; 2) Be accommodating in design (think of this ahead of time, not as an after thought); 3) Use specific, assistive tools to make things easier.

One thing to note about usability is that it's not optional. You can get in trouble and even sued if you don't follow the [Americans with Disabilities Act](https://www.ada.gov/anprm2010/web%20anprm_2010.htm) because everyone should have equal access to content no matter their circumstance.

# Assistive technology
Assistive technology helps increase, maintain, or improve the functional capabilities of individuals with disabilities, through devices like screen readers, magnification tools, and hearing aids.

## Screen readers
A **screen reader** is a program that uses a braille display or reads text aloud, such as Google's screen reader [TalkBack](https://support.google.com/accessibility/android/answer/6283677?hl=en&amp;ref_topic=3529932). Content can be labelled for those who use screen readers or experience a text-only version of your UI.

### Navigation with a screen reader
Screen readers give users multiple ways to navigate a screen, including:
* **Explore by touch:** Touch interface screen readers allow users to run their finger over the screen to hear what is directly underneath. This provides the user a quick sense of an entire interface. Or the user can quickly move to a UI element from muscle memory. In TalkBack, this feature is called “explore by touch”. To select an item, the user double taps.
* **Linear navigation:** Users may also move focus by swiping backwards or forwards on screen to read pages linearly, from top to bottom. This allows users to hone in on certain elements. In TalkBack, this is called linear navigation.

Users can switch between both “explore by touch” and “linear navigation” modes.

### Navigation by landmark
Some assistive technologies allow users to navigate between page landmarks, such as headings, when these landmarks use the appropriate semantic markup.

### Design for Billions
Optimize app content so that users with poor network connection and older devices are still able to use the application.
* Use image loading libraries
* Dynamically size image content
* Serve WebP images
* Make your app usable offline
* Prioritize bandwidth

## Directional controllers

Hardware or software directional controllers (such as a D-pad, trackball, or keyboard) allow users to jump from selection to selection in a linear fashion.

### Focus Order
Input focus follows the order of visual layout. This layout usually flows from the top to the bottom of a user's screen. Keep in mind what is most important to the least important item on the screen.

Things to consider in focus movement and their points:

*Which item should have focus, should determine the order in which elements receive focus
*The elements are grouped
*Where focus moves when the element in focus disappears

Focus points can be expressed through a combination of visual indicators and accessibility text.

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
Needs to be applied to UI elements in a meaningful way. Color should be used to highlight certain elements for a reason, whether it be to draw the user's eye towards a certain action, highlight specific content and more. Less is more when it comes to color, the more colors there are, the more distracted the user will become, especially with brighter colors in higher density areas.

Material Design has a tool that you can use to find the perfect colors for your project.
Material Design Color Palette Tool: https://material.io/resources/color/#!/?view.left=0&view.right=0) 

### Consistency
Color should be consistent and compatible with the brand it's representing. Link colors should be the same to create an intuitive indicator for the user to click on during the site. There shouldn't be different colors for related links.

### Distinction
Color should be used in a way that elements are distant by having sufficient contrast. After all, the purpose of using a color, is to distinguish certain elements above other elements.

### Intentionality
Color should be used purposefully to convey a meaning by way of relationship between elements. Your color(s) that have been chosen should be used very purposefully and almost sparingly to add value to colored elements.

### Dark Theme Principles

- Darken with grey - Dark grey should be used, rather than black, for elevation when a wide range of depth is needed.

- Color with accents - Colored accents should be limited as the majority of space should be dark surfaces.

- Conserve energy - Reduce the use of light pixels in order to conserve battery life.

- Enhanced accessibility - Accessibility color contrast standards must be met in order to accommodate users with low vision.


# Components

## App bars: bottom
#### Usage
Bottom app bars are 
* Actionable - highlight important screen actions and raise awareness of the floating action button
* Flexible - its layout and actions change based on the needs of the screen
* Ergonomic - easy to reach from a handheld position on a mobile device

When to use: 
* Bottom app bars should be used for mobile devices only, access to a bottom navigation drawer, and screens with two to five actions.
* Bottom app bars shouldn't be used for apps with a bottom navigation bar and screens with one or no actions.

#### Anatomy
Bottom app bars have three different layouts based on the presence of a FAB (floating action button) and its position in the bar.
* Centered FAB: Use buttom app bars on home screens that feature a navigation menu control and a prominent action (such as a FAB). A minimum of one and a maximum of two additional actions can be placed on the opposite side of the bar.
* End FAB: Use a FAB on secondary screens that require a floating action button and three to four additional actions.
* No FAB: When no floating action button is needed, the bottom app bar  can accommodate a navigation menu icon and up to four actions aligned on the opposite edge.
* Landscape: Actions remain aligned to screen edges for easy handheld access.

#### Behavior
* Elevation: The bottom app bar can be covered by keyboards and other temporary surfaces. If your app requires frequent obstruction of the bar, another component should be used instead. Do not attach a bottom app bar to the top of those components.
* Placement: 
  * Navigation: Provide navigation outside of a bottom app bar that allows users to return to the previous app screen. Do not place navigation actions in a bottom app bar, as they can be covered by temporary surfaces (such as keyboards).
  * Pairing with a top app bar:
    - Place a single navigation menu control in a bottom app bar (for reachability)
    - Place a single overflow menu control as the trailing action
    - Place actions, like Search, in a consistent location throughout the app
    - Place destructive actions, such as “Delete,” in the top app bar
  * Snackbars: To avoid obstruction, snackbars and toasts should animate in place vertically above a bottom app bar. 

## App bars: top
The top app bar displays information and actions relating to the current screen.

#### Usage
Top app bars are:
* Persistent - appear at the top of each screen in an app, and can disappear upon scroll
* Guiding - provide a reliable way to guide users through an app
* Consistent - have a consistent position and content to increase familiarity

Types:
* Regular 
* Contextual action bar: provide actions for selected items

#### Anatomy
The recommended placement of elements in a top app bar for left-to-right languages is:
* Place navigation on the far left
* Place any titles to the right of navigation
* Place contextual actions to the right of navigation
* Place an overflow menu (if used) to the far right

The bar holds the content of the top app bar. A variety of bar heights are available:
* Regular
* Prominent: recommended for longer titles or image use because they provide more space 
* Dense (Desktop only)
* Prominent dense (Desktop only)

Navigation icon (optional) usually aligned on the left of the bar. It can take any of the following forms:
* A menu icon, which opens a navigation drawer
* An up arrow, which navigating up an app’s hierarchy
* A back arrow, which returns to the previous screen

Titles (optional) are left-aligned on desktop and can be used to describe:
* The screen a user is currently on
* The section the user is currently in
* The app being used

Action items and overflow menu (optional) are placed on the right side of an app bar, either as icons or in an overflow menu. 

#### Contextual action bar
A top app bar can transform into a contextual action bar to provide contextual actions to selected items. 
When a top app bar transforms into a contextual action bar, the following changes occur:
* The bar color changes
* Navigation icon is replaced with a close icon
* Top app bar title text converts to contextual action bar text
* Top app bar actions are replaced with contextual actions
Upon closing, the contextual action bar transforms back into a top app bar.

Anatomy: 
* Close button (instead of a navigation icon)
* Contextual title
* Contextual actions
* Overflow menu (optional)

## Backdrop
A backdrop appears behind all other surfaces in an app, displaying contextual and actionable content.

#### Usage
A backdrop is composed of two surfaces: a back layer and a front layer. The back layer displays actions and context, and these control and inform the front layer’s content.

A backdrop is:
* Relevant - Its back layer is persistent, displaying controls and content that relate to the front layer.
* Immediate - Its back layer can be accessed from any scroll position.
* Contextual - focus attention on one layer at a time

#### Anatomy
* Back layer: contains components for navigation or filtration, such as navigation, steppers, text fields or selection controls.
* Front layer: can contain browsing components, such as text lists, image lists, cards, or text.
* Subheader (optional): a fixed area on the front layer that contains a title and optional iconography.

## Banners

#### Usage
* A banner displays a prominent message and provides actions for users to address (or dismiss the banner). It requires a user's action to be dismissed.
* Banners should be displayed at the top of the screen, below a top app bar. They are persistent and nonmodal, allowing the user to either ignore them or interact with them at any time.
* Banners are
  * Appropriately interruptive - their level of interruption should match the information they contain and the context in which they appear.
  * Clear - communicate a succinct message and what will happen if users interact with them
  * Focused - contain a single message and specific actions a user can take

#### Anatomy
* Supporting illustration (optional)
* Container: is rectangular, extending the full width of a layout. The container should be placed in a consistent and prominent location throughout an app, sharing the same elevation as screen content.
* Text: communicates a change or error within an app.
* Buttons: must be labeled with texts which represent the banner's action.

#### Placement
1. Banners and top bars
Banners are placed at the top of the screen below the top app bar. They can be fixed, or scroll with content, depending on the environment:
* On mobile, they scroll off-screen with content, at the same elevation as app content.
* On desktop, they remain fixed at the top of the screen, at the same elevation as the top app bar.
2. Banners and persistent search
When a banner appears with a persistent search bar, it’s placed below the search bar.
3. Banners and bottom navigation
When bottom navigation is present, banners should remain at the top of the screen.
4. Banners in wide layouts
Banners in wide layouts span the entire width of the screen. They appear at the same elevation as the top app bar and remain on screen while content scrolls.
5. Banners and pannable content
Banners remain on screen when scrolling pannable content.

## Bottom navigation
#### Usage
* Bottom navigation bars display three to five destinations at the bottom of a screen. Each destination is represented by an icon and an optional text label. When a bottom navigation icon is tapped, the user is taken to the top-level navigation destination associated with that icon.

* Bottom navigations are 
  * Ergonomic - easy to reach on a handheld mobile device
  * Consistent - appears at the bottom of every screen when used
  * Related - Its destinations should be of equal importance.

* When to use
Bottom navigation should be used for:
  * Top-level destinations that need to be accessible from anywhere in the app
  * Three to five destinations
  * Mobile or tablet only
Bottom navigation shouldn’t be used for:
  * Single tasks, such as viewing a single email
  * User preferences or settings

#### Anatomy 
* Container
* Inactive icon
* Inactive text label
* Active icon
* Active text label

#### States
Bottom navigation destinations may be active, inactive, focused or pressed.

Bottom navigation uses opacity and text to show when a destination is active. States are used to show pressed, focused, and unselected states.

Inactive destination states are represented with reduced opacities; active states have full opacity.


## Cards 
#### Usage
* Cards are surfaces that display content and actions on a single topic.
* They should be easy to scan for relevant and actionable information. Elements, like text and images, should be placed on them in a way that clearly indicates hierarchy.
* Cards are
  * Contained - identifiable as a single, contained unit
  * Independent - can stand alone, without relying on surrounding elements for context
  * Individual - It cannot merge with another card, or divide into multiple cards.

#### Anatomy 
The card container is the only required element in a card. Other optional elements are thumbnail, header text, subhead, media, supporting text, buttons, and icons.

## Image Lists
Image lists represent a collection of items in a repeated pattern. They help improve the visual comprehension of the content they hold.
#### Actions
Image lists items may be tapped, dragged, filtered, or sorted.

### Types
* Standard image lists are best for items of equal importance. They have a uniform container size, ratio, and padding.
* Quilted image lists emphasize certain items over others in a collection. They create hierarchy using varied container sizes and ratios.
* Woven image lists facilitate the browsing of peer content. They display content in containers of varying ratios to create a rhythmic layout.
* Masonry image lists facilitate the browsing of uncropped peer content. Container heights are sized based on the image size.

### Anatomy
Image lists are comprised of containers that are set at a certain aspect ratio. Each item in an image list can display optional text and iconography below or above the image container.
* Image container - The image container displays an image list item’s image or illustration.
* Text Labels (optional) - Text labels display one line of text related to an image list item.
* Actionable Iconography (optional) - Actionable iconography can represent related actions.
* Text Protection (optional) - Text protection is a semi-opaque scrim placed in front of imagery to keep text above it legible.
* Image list item - Image list items represent individual items in an image list.


## Lists
Lists are a continuous group of text or images. They are composed of items containing primary and supplemental actions, which are represented by icons and text.

### Types
* Single-line list - contains maximum of one line of text
* Two-line list - contains maximum of two lines of text
* Three-line list - contains maximum of three lines of text

### Anatomy
Lists are optimized for reading comprehension. A list consists of a single continuous column of subdivisions called rows that contain items of content.
* List
* Row
* List item content


## Menus
A menu displays a list of choices on a temporary surface. They appear when users interact with a button, action, or other control.

### Types
Menus allow users make a selection from multiple options. They are less prominent and take up less space than selection controls, such as a set of radio buttons.
* Dropdown menus - Dropdown menus display a list of options, triggered by an icon, button, or action. Their placement varies based on the element that opens them.
* Exposed dropdown menus - Exposed dropdown menus display the currently selected menu item above the list of options. Some variations can accept user-entered input.

### Anatomy
Menus display lists of related options (which can be grouped together) as well as unrelated options. Menus appear when a user taps an interactive UI element such as an icon, button, action, or content, such as selected items or text.


## Navigation drawer
Navigation drawers provide access to destinations and app functionality, such as switching accounts. They can either be permanently on-screen or controlled by a navigation menu icon.

### Types
* Standard drawer - Standard navigation drawers allow users to simultaneously access drawer destinations and app content. They are often co-planar with app content and affect the screen’s layout grid.Standard drawers can be permanently visible or opened and closed by tapping a navigation menu icon. They can be used on tablet and desktop only. On mobile, modal drawers are used instead.

### Anatomy
Navigation drawers contain a list embedded within a sheet. They can be enhanced with headers and dividers to organize longer lists.


## Pickers
Date pickers let users select a date or range of dates. They should be suitable for the context in which they appear.
Date pickers can be embedded into:
* Dialogs on mobile
* Text field dropdowns on desktop

### Types
* Mobile date input pickers - Mobile date input pickers allow the manual entry of dates using the numbers on a keyboard. Users can input a date or a range of dates in a dialog.
* Desktop date pickers - Desktop date pickers allow the selection of a specific date and year. The desktop date picker displays a date input field by default, and a dropdown calendar appears when the user taps on the input field. The user can interact with either form of date entry. Desktop date pickers are ideal for navigating dates in both the near future (or past) and the distant future (or past), as they provide multiple ways to select dates.


## Progress indicators
Progress indicators inform users about the status of ongoing processes, such as loading an app, submitting a form, or saving updates. They communicate an app’s state and indicate available actions, such as whether users can navigate away from the current screen.

### Types
#### Linear and circular
Material Design offers two visually distinct types of progress indicators: linear and circular progress indicators. Only one type should represent each kind of activity in an app. For example, if a refresh action displays a circular indicator on one screen, that same action shouldn’t use a linear indicator elsewhere in the app.

### Anatomy
Linear progress indicators are composed of two required elements:
* Track - The track is a fixed width rule, with set boundaries for the indicator to travel along.
* Indicator - The indicator animates along the length of the track.


## Selection controls
Selection controls allow users to complete tasks that involve making choices such as selecting options, or switching settings on or off. Selection controls are found on screens that ask users to make decisions or declare preferences such as settings or dialogs.

### Types
* Radio buttons - Use radio buttons to select a single option from a list or expose all available options
* Checkboxes - Use checkboxes to select one or multiple items from a list, present a list containing sub-selections or to turn an option on or off
* Switches - Use switches to toggle a single option on or off, or immediately activate or deactivate something


## Sheets: bottom
Bottom sheets are surfaces containing supplementary content that are anchored to the bottom of the screen.

### Types
* Standard bottom sheets display content that complements the screen’s primary content. They remain visible while users interact with the primary content.
* Modal bottom sheets are an alternative to inline menus or simple dialogs on mobile and provide room for additional items, longer descriptions, and iconography. They must be dismissed in order to interact with the underlying content.
* Expanding bottom sheets provide a small, collapsed surface that can be expanded by the user to access a key feature or task. They offer the persistent access of a standard sheet with the space and focus of a modal sheet.


## Sheets: side
Side sheets are surfaces containing supplementary content that are anchored to the left or right edge of the screen.

### Types
* Standard side sheets - Display content that complements the screen’s primary content. They remain visible while users interact with primary content.
* Modal side sheets - Used on mobile instead of standard side sheets, due to limited screen size. They can display the same types of content as standard side sheets, but must be dismissed in order to interact with the underlying content


## Sliders
Sliders reflect a range of values along a bar, from which users may select a single value. They are ideal for adjusting settings such as volume, brightness, or applying image filters.

Sliders can have icons on both ends of the bar that reflect a range of values.

#### Immediate effects
Changes made with sliders are immediate, allowing a user to make slider adjustments until finding their preference. They shouldn’t be paired with settings that have even minor delays in providing user feedback.

#### Current state
Sliders reflect the current state of the settings they control.

### Types
* Continuous sliders - Continuous sliders allow users to select a value along a subjective range.
* Discrete sliders - Discrete sliders can be adjusted to a specific value by referencing its value indicator. Possible selections may be organized through the use of tick marks, which a slider thumb will snap to (or to which an input will round up or down).

### Anatomy
* Track - The track shows the range available for user selection. For left-to-right (LTR) languages, the smallest value appears on the far left, and the largest value on the far right. For right-to-left (RTL) languages this orientation is reversed, with the smallest value on the far right and the largest value on the far left.
* Thumb - The thumb slides along the track, displaying the selected value through its position.
* Value label (optional) - A value label displays the currently selected, specific numerical value.
* Tick mark (optional) - Tick marks represent predetermined values to which the user can move the slider.


## Snackbars
Snackbars inform users of a process that an app has performed or will perform. They appear temporarily, towards the bottom of the screen. They shouldn’t interrupt the user experience, and they don’t require user input to disappear.
#### Frequency
Only one snackbar may be displayed at a time.
#### Actions
A snackbar can contain a single action. Because they disappear automatically, the action shouldn’t be “Dismiss” or “Cancel.”


## Tabs
Tabs organize and allow navigation between groups of content that are related and at the same level of hierarchy.
####Tabs in a set
Each tab should contain content that is distinct from other tabs in a set. For example, tabs can present different sections of news, different genres of music, or different themes of documents.

### Types
* Fixed tabs - Fixed tabs display all tabs on one screen, with each tab at a fixed width. The width of each tab is determined by dividing the number of tabs by the screen width. They don’t scroll to reveal more tabs; the visible tab set represents the only tabs available.
* Scrollable tabs - Scrollable tabs are displayed without fixed widths. They are scrollable, such that some tabs will remain off-screen until scrolled.


## Text fields
Text fields allow users to enter text into a UI. They typically appear in forms and dialogs.

### Types
Text fields come in two types:
* Filled text fields
* Outlined text fields
Both types of text fields use a container to provide a clear affordance for interaction, making the fields discoverable in layouts.


## Tooltips
When activated, tooltips display a text label identifying an element, such as a description of its function.

### Behavior
A tooltip is displayed upon tapping and holding a screen element or component (on mobile) or hovering over it (desktop). Continuously display the tooltip as long as the user long-presses or hovers over the element.
#### Timing
Display the tooltip for 1.5 seconds. If the user takes another action before that time ends, the tooltip will disappear.
#### Motion
Over 150ms, tooltips fade in and scale up using the deceleration curve. They fade out over 75ms.

## Chips
Chips allow users to enter information, make selections, filter content, or trigger actions. They sort of look like buttons, and normally are used to indicate if a search form has been included. 
A good example is when sending an email, when typing in the persons name who you are sending the message too, when selected will be put into one of these chips.

Anatomy

1. Container
Chip containers hold all chip elements, and their size is determined by those elements. A container can also be defined by a stroke.

2. Thumbnail [optional]
Thumbnails identify entities (like individuals) by displaying an avatar, logo, or icon.

3. Text
Chip text can be an entity

# Android for Auto
### While this realm of guidelines are meant for app usage on the road, there are some principles that translate well into standard mobile apps as well. 
Android auto aims to simplify the interface and standardize user interaction with voice actions to minimize distraction and prevent incidents. This can translate to other forms of transportation and mobility. 
### Audio 
Within Audio app anatomy, (which is the most relevant to be found in other structures), the main consumption view refers to the view that is displayed when playing media. 
There is a standard for placing the Primary and Secondary action cards (the set of controls to the display view)
* Typical media app controls include Play/Pause, Previous, and Next in specific locations.
* Play/Pause belongs dead center, Next to the right, Previous to the left, and if there are additional controls, they are to be placed in the far right position triggered by an overflow button (indicated by vertical ellipses). 

The secondary action card contains features of up to four actions. They include a thumbs up/down, and a means for the driver to return to the primary action card if both cards aren't accessible on the display view. 

# Android for TVs

Users have different expectations when watching TV, compared to using a phone or tablet. A typical TV user sits about 10 feet away from the screen, so small details are less noticeable and small text is hard to read. Since users sit away from a TV, they must use a remote control device to navigate and make selections rather than touching elements on the screen. These differences significantly affect the requirements for what makes a good TV user experience.

### there 4 main views to condenser for android TVs

* Browse View
   This is the first thing the user sees.
   It should show the most reverent items front and center.
   put your content into a grid view.
   Access to the Search must be quick to access
   must include a Browse view with categories.
* Detail View
   This view must details about the media that the user is about to consume.
   I must have all actions in a row.
   it must have art work to go with it.
* Consumption View
   Is divided into Primary and secondary controls
   Primary controls should have a maximum of seven actions and is the primary way to control the media.
  Secondary actions display below the transport card, and contain non-essential functionality like closed captioning and aspect ratio. A maximum of five secondary actions is recommended.
* In-app Search
  Should have a text and speech in put.
  Apps including the in-app search feature should also participate in Global Search, which allows Google to index their app so that users can find your app’s content even when it is not in the foreground.


The first step toward creating a great experience for TV users is to review and follow the Android TV design guidelines, which provides instructions on how to build the best user experience for TV apps. You should also review the Building TV Apps training, to understand the fundamental implementation requirements for a TV app.

# Android for Wearables

Wearable technology (smart watches, FitBits and more) is made with Wear OS by Google (formerly Android Wear).

It must be [Timely](https://designguidelines.withgoogle.com/wearos/wear-os-by-google/creative-vision.html#creative-vision-timely), [Glanceable](https://designguidelines.withgoogle.com/wearos/wear-os-by-google/creative-vision.html#creative-vision-glanceable), [Easy-to-tap](https://designguidelines.withgoogle.com/wearos/wear-os-by-google/creative-vision.html#creative-vision-easy-to-tap), and [Time-saving](https://designguidelines.withgoogle.com/wearos/wear-os-by-google/creative-vision.html#creative-vision-time-saving). Find the design guidelines [here](https://designguidelines.withgoogle.com/wearos).

Introductory training is available [here](https://developer.android.com/training/wearables).

Important core aspects are Functionality and Visual Design.

## Functionality
* Wear apps must include a watch APK running directly on the device and that is discoverable in the on-watch Play Store.
* The functionality must be as expected or as described in the Play Store listing.
* Notifications from messaging apps must have reply enabled via RemoteInput.
* The app must mention Wear OS in its Google Play Store listing.

## Visual design/user interaction
* Layout is formatted for square display, and all elements fit onscreen.
* Layout is formatted for round displays (including devices with a bottom inset), and all elements fit onscreen.
* The text is large (suggested min 12sp).
* Confirmation animations are displayed in response to notifications if appropriate.
* At least one Wear OS screenshot is in the app's Play Store listing.

## Four Key Interaction Types
### Notifications
* Display ambient and contextual data
* Provides access to simple functions such as replying to a message, opening a location on a map, or playing a song
* Provides the user an easy way to access your app
* Many templates available
* [Notification Design Patterns](https://designguidelines.withgoogle.com/wearos/patterns/notifications.html)

### Watch Faces & Complications
* _Complication_ is a gadget that can add additional information to the watch face
* User can open an app or change display with a single tap
* Makes your app readily available for a user
* [Watch Faces Design Patterns](https://designguidelines.withgoogle.com/wearos/patterns/interactive-watch-faces.html)

### Wear OS / Native Apps
* Unique and custom applications
* Utilize the watch's hardware
* Operates independent of a phone

### Voice Commands
* Interface hands-free with Wear OS
* Uses Google framework
* Can trigger actions on installed apps and commence searches
* [Voice Capabilities](https://developer.android.com/training/wearables/apps/voice.html)

# How to improve connectivity
Over half of all users worldwide will experience your app over a 2G connection. Improve their experience! Optimize for low-speed and offline working by storing data, queuing requests, and optimizing images.

Here are some tips on how:

Optimize images
* Serve WebP images
* Dynamically size images
* Use image loading libraries

Optimize networking
* Make your app usable offline
* Use Room to fetch and cache data
* Deduplicate network requests

Fine-tune data transfer
* Prioritize bandwidth
* Use less bandwidth on slower connections
* Detect network changes, then change app behavior

### Device Capability
Reaching new users means supporting an increasing variety of Android platform versions and device specifications. To improve the user experience, optimize for common RAM configurations, and screen sizes and resolutions.
* Your app can provide a better user experience for billions of users if it supports screens of various sizes and resolutions.
* Not all of your users may be using devices powered by the latest, greatest version of the Android platform.
* Memory is an unsung hero of the user experience. Good memory management can make your app more stable and more performance in some cases, its effective use may be the only thing making your app usable at all. 

## Reduce data costs

###Reduce App Size


#### Reduce APK graphical Assets
use SVG format for images and WebP for photos

##### Reduce code size
The more libraries you need is the more code needed to run, and not all are made to be used in apps.
ProGuard can be used to find unneeded code and remove it from the apk.

#### Allow it to be used on an SD card
needs explicit permission from the app to be written on an SD card and is not allowed by default.
changed in the AndroidManifest.xml file under android:installLocation flag

####Reduce Disk usage
More likely to be uninstalled if it takes up a lot of disk space and the user is running low.
Apply boundaries around your caches.
