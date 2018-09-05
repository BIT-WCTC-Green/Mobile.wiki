# Visual Design and User Interaction

* The app does not redefine the expected function of a system icon (such as the Back button).
* The app does not replace a system icon with a completely different icon if it triggers the standard UI behavior.
* If the app provides a customized version of a standard system icon, the icon strongly resembles the system icon and triggers the standard system behavior.
*The app does not redefine or misuse Android UI patterns, such that icons or behaviors could be misleading or confusing to users.

Navigation
* The app supports standard system Back button navigation and does not make use of any custom, on-screen "Back button" prompts which all dialogs are dismissible using the Back button.

Notifications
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
Amet dolor omnis quod dolorum dignissimos. Voluptate aut ea incidunt animi aliquam facilis aut quasi. Consequatur qui deleniti commodi aut autem occaecati et. Sit voluptatem enim quaerat nulla vel rerum aut amet.

Velit in assumenda aut. Earum veritatis quo placeat explicabo sed molestiae molestiae. Corporis occaecati ex pariatur deserunt et. Architecto facilis excepturi veritatis aut incidunt expedita modi earum. Est quos repellat facere iste veritatis quis iusto. Eligendi quia cupiditate aspernatur nihil.

# Security
Amet dolor omnis quod dolorum dignissimos. Voluptate aut ea incidunt animi aliquam facilis aut quasi. Consequatur qui deleniti commodi aut autem occaecati et. Sit voluptatem enim quaerat nulla vel rerum aut amet.

Velit in assumenda aut. Earum veritatis quo placeat explicabo sed molestiae molestiae. Corporis occaecati ex pariatur deserunt et. Architecto facilis excepturi veritatis aut incidunt expedita modi earum. Est quos repellat facere iste veritatis quis iusto. Eligendi quia cupiditate aspernatur nihil.

# Testing Procedures
Amet dolor omnis quod dolorum dignissimos. Voluptate aut ea incidunt animi aliquam facilis aut quasi. Consequatur qui deleniti commodi aut autem occaecati et. Sit voluptatem enim quaerat nulla vel rerum aut amet.

Velit in assumenda aut. Earum veritatis quo placeat explicabo sed molestiae molestiae. Corporis occaecati ex pariatur deserunt et. Architecto facilis excepturi veritatis aut incidunt expedita modi earum. Est quos repellat facere iste veritatis quis iusto. Eligendi quia cupiditate aspernatur nihil.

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

                 The app provides high-quality graphics for all targeted screen 
                 sizes and form factors.
                 No aliasing at the edges of menus, buttons, and other UI 
                 elements is visible.
	
                 The app displays text and text blocks in an acceptable manner.

                 Composition is acceptable in all supported form factors.
                 No cut-off letters or words are visible.
                 No improper word wraps within buttons or icons are visible.
                 Sufficient spacing between text and surrounding elements.