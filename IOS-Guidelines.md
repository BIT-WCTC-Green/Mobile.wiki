# iOS Human Interface Guidelines
-------------------------------------------------------------

## User Interaction
### 3D Touch
Sensors that detect how deeply users press the display

* On home screen, a 3D Touch displays quick actions for the app
* "Peek and Pop" allows previews of images and links
* On a Live Photo, 3D Touch plays the video and sound

### Haptics
Enhances the users experience by interacting with their sense of touch. It can be used to confirm a transaction in cooperation with audio and visual feedback.

Using standard UI elements(switches, sliders, and pickers) will use Apple's default haptics.

* Avoid confusing the user by using haptics to reinforce a cause-and-effect relationship.
* Haptics should be used to compliment the app's other feedback.
* They should be used sparingly for significant interactions.
* Make sure they are used consistently.
* Allow the user to turn them off.

### Apple Pencil
An Apple stylus 

* Support expected behaviors, for mark-making and drawing
* Determine between Apple Pencil interaction and finger touch
* Allow users to use the pen right when it's connected, without the need for clicking a button. People should also have no need to switch from pen to finger when using the apple pen, and controls should respond to the pen in the same manner as a finger.
* Applications that use the apple pen should use the tilt, force, and orientation information to determine how the user wishes to draw with it.
* Controls for the pen should be placed at the top of the screen to avoid interference with either hand.
* Users with the pen should be able to double-tap in order to switch between the tools they use with the pen. For example, being able to switch colors or between eraser and drawing mode.

### Audio
Manipulation of sound 

* Volume buttons to affect all sound systemwide
* Silence switch to disable nonessential sounds
* Headphone controls to reroute automatically when pluggin in/out
* Onscreen volume slider

| Category        | Meaning                                                                                                                                                                                       | Behavior                                                                                                            |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Solo Ambient    | Sound isn’t essential, but it silences other audio. For example, a game with a soundtrack.                                                                                                    | Responds to the silence switch. Doesn’t mix with other sounds. Doesn’t play in the background.                      |
| Ambient         | Sound isn’t essential, and it doesn’t silence other audio. For example, a game that lets people play music from another app during gameplay in place of the game’s soundtrack.                | Responds to the silence switch. Mixes with other sounds. Doesn’t play in the background.                            |
| Playback        | Sound is essential and might mix with other audio. For example, an audiobook or educational app that teaches a foreign language, which people might want to listen to after leaving the app.  | Doesn’t respond to the silence switch. May or may not mix with other sounds. Can play in the background.            |
| Record          | Sound is recorded. For example, a note-taking app that offers an audio recording mode. An app of this nature might switch its category to playback if it lets people play the recorded notes. | Doesn’t respond to the silence switch. Doesn’t mix with other sounds. Can record in the background.                 |
| Play and record | Sound is recorded and played, potentially simultaneously. For example, an audio messaging or video calling app.                                                                               | Doesn’t respond to the silence switch. May or may not mix with other sounds. Can record and play in the background. |


### Authentication
### Data Entry
When possible, present choices. Make data entry as efficient as possible. Consider using a picker or table instead of a text field, for example, because it’s easier to choose from a list of predefined options than to type a response.

Get information from the system whenever possible. Don’t force people to provide information that can be gathered automatically or with the user's permission, such as contact or calendar information.

Provide reasonable default values. To the extent possible, prefill fields with the most likely values. Providing good defaults minimizes decision making and speeds up the process.

Enable advancement only after collecting required values. Before enabling a Next or Continue button, make sure all required fields have values. Use the enablement of the button as a visual cue that it’s time to proceed.

Dynamically validate field values. It’s frustrating when you have to go back and correct mistakes after filling out a lengthy form. Whenever possible, check field values immediately after entry so users can correct them right away.

Require field values only when necessary. Use the required fields only for information that is truly necessary to proceed.

Ease navigation through value lists. Especially in tables and pickers, it should be easy to pick a value. Consider sorting value lists alphabetically or in another logical manner that facilitates speedy scanning and selection.

Show a hint in a text field to help communicate purpose. A text field can contain placeholder text—such as "Email" or "Password"—when there’s no other text in the field. Don’t use a separate label to describe a text field when placeholder text is sufficient.

### Drag and Drop
### Feedback
### File Handling
* **AutoSave** - Make the user aware that their work is being saved and preserved. AutoSave at regular increments.
* **Cloud-Based** - Do not provide option to save files locally. Users want files on all devices, and cloud-based storage ensures this.
* **File Browsing** - Use system document picker. Custom file browsers need to be intuitive, efficient, and graphical.
* **File Preview** - Allow users to preview documents without leaving your app. See [Quick Look](https://developer.apple.com/design/human-interface-guidelines/ios/system-capabilities/quick-look/).
* **File Sharing** - Your app can share files with other apps when appropriate. See [Document Provider](https://developer.apple.com/design/human-interface-guidelines/ios/extensions/document-providers/).
### Gestures
### Near Field Communication
### Undo and Redo
* In many apps you can shake the screen to undo and redo certain operations, such as typing or deleting. When this is done an alert asks the user to confirm or cancel the undo or redo operation.
* **Briefly and precisely describe the operation to be undone or redone.**
* **If you use the shake gesture for undo and redo, don’t use it for other actions.**
* **Provide undo and redo buttons sparingly.**
* **Perform undo and redo operations in the current context only.**


## Visual Design

### Adaptivity and layout
* Configuring to automatically change shape and size depending on the device
* Provide positive experience in any environment or format
### Auto Layout
* Development tool for constructing adaptive interfaces
* Define rules (constraints) that govern content in your app
* I.e constrain a button so its always horizontally centered
* Can set specified constraints when certain environmental variations (traits) are detected
* I.e different screen sizes, resolutions, split view, multitasking modes, portrait/landscape
### Layout Guides and Safe Area
* Define rectangular regions that don’t visibly appear
* Makes it easier to apply standard margins around content
* Safe area ensures insetting based on device and context
* Also prevents underlapping the status bar, navigation bar, toolbar and tab bar
### Size Classes
* Assigned to content areas based on their size
* Regular - denotes expansive space
* Compact - denotes constrained space
* Can be any combination of regular/compact width/height for devices
* Can change compact/regular based on portrait orientation versus landscape orientation
### General Layout Considerations
* Ensure primary content is clear at its default size (avoid horizontal scrolling, zooming for images to see content)
* Maintain overall consistent appearance throughout app - similar functions should be similar looking
* Use visual weight and balance to convey importance: Large items catch the eye more and are easier to tap
* Use alignment to ease scanning and to communicate organization and hierarchy: alignment makes an app look neat, helps focus while scrolling and easier to find information
* If possible support both portrait and landscape orientations
* Prepare app for text-size changes: might require adjusting layout to accommodate different sizes
* Provide ample touch targets for interactive elements
* Preview app on multiple devices: helps find layout issues
* Apply readability margins when displaying text on larger devices
### Adapting to Changes in Context
* Maintain focus on current content during context changes: content is highest priority.  Makes people feel like they’ve lost control of the app when focus changes
* Avoid gratuitous layout changes: maintain comparable experience in portrait/landscape
* If it's essential that your app run in single orientation support both variants
* Customize your app’s response to rotation according to context: shouldn’t switch orientations during gameplay
* Make sure app works on ipad, not just iphone
* Be mindful of aspect ratio differences when reusing existing artwork
### Designing a full-screen experience
* Extend visual elements to fill the screen
* Avoid explicitly placing interactive controls at the very bottom of the screen and in corners: far corners of the screen are harder to reach
* Inset essential content to prevent clipping: center content 
* Inset full-width buttons: use rounded corners when full length at bottom of screen
* Don’t mask or call special attention to key display features: don’t hide rounded corners, sensor housing or indicator for accessing home screen
* Be mindful of status bar height
* If your app currently hides the status bar, reconsider that decision for full-screen iphones
* Allow auto-hiding of the indicator for accessing the home screen sparingly.  Should only be enabled for playing videos or photo slideshows


### Animation
* Used to convey status, provide feedback, enhance sense of direct manipulation and help visualize the results of their actions
* Use animation and motion judiciuosly: have purpose when using motion.  Can be distracting otherwise.  Requires more testing to see if they work well
* Strive for realism and credibility: should make sense and not defy physical laws.  (slide up to view, slide down to close, slidings should match)
* Use consistent animation: strie for fluid changes and physics based scrolling.  
* Make animations optional: Accessibility preferences should minimize or eliminate application animations


### Branding
* Provide enough branding to give context, but not a distracting amount
* Incorporate refined, unobtrusive branding: people use app for entertainment, information, a task.  Subtly incorporate brand
* Don’t let branding get in way of app design: make it feel like an iOS app.  Intuitive, easy to navigate
* Defer to content over branding:  real estate is short on an app so make way for viewing content.  Try a custom color scheme instead of your brand logo fixed on the screen
* Resist the temptation to display your logo throughout your app: only do so if it is necessary for context (in navigation bars)
* Adhere to apple’s trademark guidelines.  Apple trademarks should not appear in app name or imagery

### Color

### Terminology
* Use familiar, understandable words and phrases. Avoid acronyms and technical jargon. 
* Keep interface text clear and concise. Keep it short and simple so the user doesn't have to read too much.
* Identify interactive elements appropriately. Use action verbs such as connect, send, and add.
* Avoid language that might sound patronizing. Avoid we, our, me, and my.
* Strive for an informal, friendly tone. Use you and your to address the user directly.
* Be careful when using humor. Remember that humor in one culture doesn't necessarily translate well to other cultures.
* Use relevant and consistent language and imagery. You tap, flick, swipe, pinch, and drag content on the touchscreen. You press physical buttons and content that responds to 3D Touch. You rotate and shake the device.
* Refer to dates accurately. Generally, dates should reflect the time zone of the person viewing the event. An exception to this would be for flight tracking.

## Typography
### Fonts
* San Francisco (SF) is system typeface in iOS. For legibility, clarity, and consistency
* New York (NY). New York is a serif typeface that provides a unique tone designed to complement the SF fonts.
### Typography Guidelines
* If possible use a single typeface: mixing typefaces and make app seem sloppy.  
* Use built-in text styles whenever possible: these are visually distinct and keep legibility.  
* Make sure custom fonts are legible: best to stick with system fonts, make sure its readable (Even at small sizes)
* Implement accessibility features for custom fonts: 
Dynamic Type sizes
* San Francisco and New York typeface legible in small and large sizes.  
* Prioritize content when responding to text-size changes (cases of visually impaired)
* Use correct font variant in interface mockups

### Video
* Two viewing modes: full-screen(aspect fill) and fit-to-screen(aspect).  The system selects mode based on video’s aspect ratio
* Full screen aspect-fill viewing mode: video scales to fill display (some edge cropping may occur) This is the default viewing mode for wide video (2:1 through 2.40:1). 
* Fit-to-Screen(aspect) viewing mode: Entire video is visible on screen.  Letterboxing or pillarboxing will occur.  This is the default viewing mode for standard video (4:3, 16:9, and anything up to 2:1) and ultra-wide video (anything above 2.40:1).
* Make sure custom video players behave as expected: Filling display could lead to too much cropping and if it does you should fit to screen instead.  People should be allowed to switch viewing modes
* Allow display video content at its original aspect ratio:  when used with embedded letterbox iOS is unable to correctly scale video.  Padding embedded can cause videos to appear smaller


-------------------------------------------------------------

## Icons and Images


### Image size and resolution
High resolution (assuming 1920x1080) artwork must be supplied with the app so that it supports all devices
De-interlaced PNG files, JPEG for photos, PDFs for glyphs
Use the 8-bit color palette for PNG graphics that don’t require full 24-bit color.
Optimize JPEG files to find a balance between size and quality
Provide alternative text labels for images and icons for VoiceOver


### App Icon
Embrace simplicity. Find a single element that captures the essence of your app and express that element in a simple, unique shape. Add details cautiously. If an icon’s content or shape is overly complex, the details can be hard to discern, especially at smaller sizes.

Provide a single focus point. Design an icon with a single, centered point that immediately captures attention and clearly identifies your app.

Design a recognizable icon. People shouldn’t have to analyze the icon to figure out what it represents. For example, the Mail app icon uses an envelope, which is universally associated with mail. Take time to design a beautiful and engaging abstract icon that artistically represents your app’s purpose.

Keep the background simple and avoid transparency. Make sure your icon is opaque, and don’t clutter the background. Give it a simple background so it doesn’t overpower other app icons nearby. You don’t need to fill the entire icon with content.

Use words only when they’re essential or part of a logo. An app’s name appears below its icon on the Home screen. Don’t include nonessential words that repeat the name or tell people what to do with your app, like "Watch" or "Play." If your design includes any text, emphasize words that relate to the actual content your app offers.

Don’t include photos, screenshots, or interface elements. Photographic details can be very hard to see at small sizes. Screenshots are too complex for an app icon and don’t generally help communicate your app’s purpose. Interface elements in an icon are misleading and confusing.

Don’t use replicas of Apple hardware products. Apple products are copyrighted and can’t be reproduced in your icons or images. In general, avoid displaying replicas of devices, because hardware designs tend to change frequently and can make your icon look dated.

Don’t place your app icon throughout the interface. It can be confusing to see an icon used for different purposes throughout an app. Instead, consider incorporating your icon’s color scheme. See Color.

Test your icon against different wallpapers. You can’t predict which wallpaper people will choose for their Home screen, so don’t just test your app against a light or dark color. See how it looks over different photos. Try it on an actual device with a dynamic background that changes perspective as the device moves.

Keep icon corners square. The system applies a mask that rounds icon corners automatically.


### Custom Icons
When creating icons, make them recognizable and simple. Some tips to follow include designing icons as glyphs and prepare them with a scale factor of @2x and save them as PDFs. Also make sure the icons are consistent, legible, contain no text, and an provide alternative text label.
Icon sizes should conform to the chart below.
Target sizes
Maximum sizes
72px × 72px (24pt × 24pt @3x)
84px × 84px (28pt × 28pt @3x)
48px × 48px (24pt × 24pt @2x)
56px × 56px (28pt × 28pt @2x)
Tab Bar Icon Size
In portrait orientation, tab bar icons appear above tab titles. In landscape orientation, the icons and titles appear side-by-side. Depending on the device and orientation, the system displays either a regular or compact tab bar. Your app should include custom tab bar icons for both sizes.
Attribute
Regular tab bars
Compact tab bars
Target width and height (circular glyphs)
75px × 75px (25pt × 25pt @3x)
54px × 54px (18pt × 18pt @3x)


50px × 50px (25pt × 25pt @2x)
36px × 36px (18pt × 18pt @2x)
Target width and height (square glyphs)
69px × 69px (23pt × 23pt @3x)
51px × 51px (17pt × 17pt @3x)


46px × 46px (23pt × 23pt @2x)
34px × 34px (17pt × 17pt @2x)
Target width (wide glyphs)
93px (31pt @3x)
69px (23pt @3x)


62px (31pt @2x)
46px (23pt @2x)
Target height (tall glyphs)
84px (28pt @3x)
60px (20pt @3x)


56px (28pt @2x)
40px (20pt @2x)


### Launch Screen
A launch screen appears instantly when your app starts up. The launch screen is quickly replaced with the first screen of your app, giving the impression that your app is fast and responsive. The launch screen isn’t an opportunity for artistic expression. It’s solely intended to enhance the perception of your app as quick to launch and immediately ready for use. Every app must supply a launch screen.
When creating a launch screen, design one that’s nearly identical to the first screen of your application. Some other things to be aware of are avoid including text on your launch screen, don’t bring too much attention to the launch screen, and don’t advertise.
 
 
 
 
Launch Screen Sizes:
Device
Portrait size
Landscape size
12.9" iPad Pro
2048px × 2732px
2732px × 2048px
10.5" iPad Pro
1668px × 2224px
2224px × 1668px
9.7" iPad
1536px × 2048px
2048px × 1536px
7.9" iPad mini 4
1536px × 2048px
2048px × 1536px
iPhone XS Max
1242px × 2688px
2688px × 1242px
iPhone XS
1125px × 2436px
2436px × 1125px
iPhone XR
828px × 1792px
1792px × 828px
iPhone X
1125px × 2436px
2436px × 1125px
iPhone 8 Plus
1242px × 2208px
2208px × 1242px
iPhone 8
750px × 1334px
1334px × 750px
iPhone 7 Plus
1242px × 2208px
2208px × 1242px
iPhone 7
750px × 1334px
1334px × 750px
iPhone 6s Plus
1242px × 2208px
2208px × 1242px
iPhone 6s
750px × 1334px
1334px × 750px
iPhone SE
640px × 1136px
1136px × 640px



### System Icons
Use all system icons appropriately and effectively. Provide alternative text for icons to help people with visual impairments to better navigate. In the case where you can’t find an appropriate icon for your needs, create one rather then mis-use an existing icon. Text can also be used in place of icons when there is no effective icons to represent action. Example below: Cancel.

There are 3 category of icons for iOS:
•	Navigation Bar and Toolbar Icons
•	Tab Bar Icons
•	Home Screen Quick Action Icons



Navigation Bar & Toolbar Icons 












Tab Bar Icons








Home Screen Quick Action Icons


-------------------------------------------------------------

## Bars

### Navigation Bars

A navigation bar appears at the top of an app screen, below the status bar, and enables navigation through a series of hierarchical screens. When a new screen is displayed, a back button, often labeled with the title of the previous screen, appears on the left side of the bar. Sometimes, the right side of a navigation bar contains a control, like an Edit or a Done button, for managing the content within the active view. In a split view, a navigation bar may appear in a single pane of the split view. Navigation bars are translucent, may have a background tint, and can be configured to hide when the keyboard is onscreen, a gesture occurs, or a view resizes.

 
Consider temporarily hiding the navigation bar when displaying full-screen content. The navigation bar can be distracting when you want to focus on content. Temporarily hide the bar to provide a more immersive experience. Photos hides the navigation bar and other interface elements when viewing full-screen photos. If you implement this type of behavior, let users restore the navigation bar with a simple gesture, like a tap.


### **TIP**
Use a toolbar when navigation isn’t needed or you want multiple controls for managing content. See Toolbars.

## Navigation Bar Titles
Consider showing the title of the current view in the navigation bar. In most cases, a title helps people understand what they’re looking at. However, if titling a navigation bar seems redundant, you can leave the title empty. For example, Notes doesn’t title the current note because the first line of content supplies all the context needed.

 
## Large title
Use a large title when you need to provide extra emphasis on context. In some apps, the big, bold text of a large title can help orient people as they browse and search. In a tabbed layout, for example, large titles can help clarify the active tab and inform the user when they've scrolled to the top. Phone uses this approach, while Music uses large titles to differentiate content areas like albums, artists, playlists, and radio. A large title transitions to a standard title as the user begins scrolling content. Large titles don't make sense in all apps and should never compete with content. Although the Clock app has a tabbed layout, large titles are unnecessary because each tab has a distinct, recognizable layout. 

## Standard title
This appears as a smaller text then the large title when the user begins scrolling through a page. Like a navigation bar on a responsive web page, this is so it gets out of the way of the user, but can help the user keep track of where they are if they get lost.

## Navigation Bar Controls
Avoid crowding a navigation bar with too many controls. In general, a navigation bar should contain no more than the view’s current title, a back button, and one control that manages the view’s contents. If you use a segmented control in the navigation bar, the bar shouldn’t include a title or any controls other than the segmented control.

Use the standard back button. People know that the standard back button lets them retrace steps through a hierarchy of information. However, if you implement a custom back button, make sure it still looks like a back button, behaves intuitively, matches the rest of your interface, and is consistently implemented throughout your app. If you replace the system-provided back button chevron with a custom image, supply a custom mask image too. iOS uses this mask to animate the button title during transitions.

Don’t include multi segment breadcrumb paths. The back button always performs a single action—returning to the previous screen. If you think people might get lost without the full path to the current screen, consider flattening your app’s hierarchy.

Give text-titled buttons enough room. If your navigation bar includes multiple text buttons, the text of those buttons may appear to run together, making the buttons indistinguishable. Add separation by inserting a fixed space item between the buttons. 

Consider using a segmented control in a navigation bar to flatten your app's information hierarchy. If you use a segmented control in a navigation bar, do so only at the top level of your hierarchy and be sure to choose accurate back-button titles at lower levels.

### Search Bars
Search Bars
Search bar allows a user to search a large collection of values of typing text into a field. Displayed alone, or in navigation bar or content view. Can be pinned to the navigation bar or collapsible until the user swipes down to reveal it.
•	Search Bar instead of text field for better appearance
•	Clear Button that erases the contents
•	Cancel Button for most dedicated search bars to cancel searches
•	Use Hints or Placeholder text to help Search and remind the user what should be searched
•	Shortcuts and other content under The Search bar to allow user to get to that content faster
Scope Bars
Help an user refine the search of the search bars, search results should be better than a scope bar included.

### Status Bars
###### Use the system-provided status bar
- Keep it consistent system-wide.
###### Coordinate the status bar style with your app design
- Dark status bar goes well above light-colored content, and vice versa
###### Obscure content under the status bar
- Keep the status bar readable: Blur data beneath, use a navigation bar or display a solid-color image beneath the status bar.
###### Consider temporarily hiding the status bar when displaying full-screen media
- Reduce user distractions.
###### Avoid permanently hiding the status bar
- Use a gesture to reveal the status bar if hidden to keep users from having to leave your app to access status bar information.
# Use the status bar to denote network activity
- Use the network activity indicators if your application uses the network.


### Tab Bars

### Toolbars
Toolbars appear at the bottom of the screen, containing buttons for performing actions relevant to the current view or the content within it. Toolbars should be translucent, may have a background tint, and should auto-hide when the user is not likely to need it. For example, hide while scrolling or when a keyboard is open.
###### Toolbar buttons should be relevant
Frequently used commands that make sense for the current context.
###### Consider whether icons or text-titled buttons are right for your app
If less than three buttons are needed, text might be clearer to use instead of icons. Text allows for badges, such as inbox count in an email app.
###### Avoid using a segmented control
Segmented controls let people switch contexts, where a toolbar should only apply to the current screen.
###### Give text-titled buttons enough room
Add fixed space between the buttons to prevent text-titled buttons from overlapping. 

-------------------------------------------------------------

### Action Sheet
An action sheet is a specific style of alert that appears in response to a control or action, and presents a set of two or more choices related to the current context. Use an action sheet to let people initiate tasks, or to request confirmation before performing a potentially destructive operation. On smaller screens, an action sheet slides up from the bottom of the screen. On larger screens, an action sheet appears all at once as a popover.

**Provide a Cancel button if it adds clarity.**
A Cancel button instills confidence when the user is abandoning a task. Cancel buttons should always be included in action sheets at the bottom of the screen.

**Make destructive choices prominent.**
Use red for buttons that perform destructive or dangerous actions, and display these buttons at the top of an action sheet.

**Avoid enabling scrolling in an action sheet.**
If an action sheet has too many options, people must scroll to see all of the choices. Scrolling requires extra time to make a choice and is hard to do without inadvertently tapping a button.


### Activity Views
An activity is a task, such as Copy, Favorite, or Find, that’s useful in the current context. Once initiated, an activity can perform a task immediately, or ask for more information before proceeding. Activities are managed by an activity view, which appears as a sheet or popover, depending on the device and orientation. Use activities to give people access to custom services or tasks your app can perform.

**The system provides a number of built-in activities, including Print, Message, and AirPlay.**
These tasks always appear first in activity views and can’t be reordered. You don’t need to create custom activities that perform these built-in tasks. Activity views also display share and action extensions from other apps

**Design simple template images to represent your custom activities.**
A template image uses a mask to create an icon. Use black and white with appropriate transparency and antialiasing, and don’t include a drop shadow. Template images should be centered in an area measuring about 70px × 70px.

**Craft activity titles that succinctly describe your tasks.**
Titles appear below the icons in an activity view. Short titles work best. When a title is too long, iOS first shrinks the text and then—if the title is still too long—truncates it. In general, avoid including your company or product name in a title.

**Make sure activities are appropriate for the current context.**
Although system-provided tasks can’t be reordered in an activity, they can be excluded if they aren’t applicable to your app. For example, to prevent people from printing images, you can exclude the Print activity. You can also identify which custom tasks to show at any given time.

**Use the Action button to display an activity view.**
People are accustomed to accessing system-provided activities when they tap the Action button. Avoid confusing people by providing an alternative way to do the same thing.


### Alerts
Alerts convey important information related to the state of your app or the device, and often request feedback. An alert consists of a title, an optional message, one or more buttons, and optional text fields for gathering input. Aside from these configurable elements, the visual appearance of an alert is static and can’t be customized.

**Minimize alerts.**
Alerts disrupt the user experience and should only be used in important situations like confirming purchases and destructive actions (such as deletions), or notifying people about problems. The infrequency of alerts helps ensure that people take them seriously. Ensure that each alert offers critical information and useful choices.

**Test the appearance of alerts in both orientations.**
An alert may appear differently in landscape mode and portrait mode. Optimize alert text so it reads well in any orientation without scrolling.

**Alert Titles and Messages**
- Write short, descriptive, multiword alert titles. The less text people have to read onscreen, the better. Try to craft a title that avoids adding extra text as a message. Because single-word titles rarely provide useful information, consider asking a question or using short sentences. Whenever possible, keep titles to a single line. Use sentence-style capitalization and appropriate punctuation for complete sentences. Don’t use ending punctuation for sentence fragments.

- If you must provide a message, write short, complete sentences. Try to keep messages short enough to fit on one or two lines to prevent scrolling. Use sentence-style capitalization and appropriate punctuation.

- Avoid sounding accusatory, judgmental, or insulting. People know that alerts notify them about problems and dangerous situations. As long as you use a friendly tone, it’s better to be negative and direct than positive and oblique. Avoid pronouns such as you, your, me, and my, which are sometimes interpreted as insulting or patronizing.

- Avoid explaining the alert buttons. If your alert text and button titles are clear, there should be no need to explain what the buttons do. In rare cases where you must provide guidance, use the word tap, preserve capitalization when referencing buttons, and don’t enclose button titles in quotes.

**Alert Buttons**
- Generally, use two-button alerts. Two-button alerts provide an easy choice between two alternatives. Single-button alerts inform, but give no control over the situation. Alerts with three or more buttons create complexity and can require scrolling, which is a bad user experience. If you find that you need more than two choices, consider using an action sheet instead.

- Give alert buttons succinct, logical titles. The best button titles consist of one or two words that describe the result of selecting the button. As with all button titles, use title-style capitalization and no ending punctuation. To the extent possible, use verbs and verb phrases that relate directly to the alert title and message—for example, View All, Reply, or Ignore. Use OK for simple acceptance. Avoid using Yes and No.

- Place buttons where people expect them. In general, buttons people are most likely to tap should be on the right. Cancel buttons should always be on the left.

- Label cancellation buttons appropriately. A button that cancels an alert’s action should always be labeled Cancel.

- Identify destructive buttons. If an alert button results in a destructive action, such as deleting content, set the button’s style to Destructive so that it gets appropriate formatting by the system. Additionally, provide a Cancel button so people can safely opt out of the destructive action. Make the Cancel button bold by marking it as the default button.

- Allow people to cancel alerts by exiting to the Home screen. Accessing the Home screen while an alert is visible exits the app. It should also produce the same effect as tapping the Cancel button—that is, the alert is dismissed without performing any action. If your alert doesn’t have a Cancel button, consider implementing a cancel action in your code that runs when someone exits your app.


### Collections
A collection manages an ordered set of content, such as a set of photos, and presents it in a customizable and highly visual layout. Because a collection doesn’t enforce a strictly linear format, it’s particularly well-suited to displaying items that vary in size. Generally speaking, collections are ideal for showing off image-based content. Backgrounds and other decorative views can optionally be implemented to visually distinguish subsets of items.

Collections support both interactivity and animation. By default, you can tap to select, touch and hold to edit, and swipe to scroll. If your app requires it, more gestures can be added for performing custom actions. Within a collection, animations can be enabled whenever items are inserted, deleted, or reordered, and custom animations are also supported.

**Avoid creating radical new designs when a standard row or grid layout is sufficient.**
A collection should enhance the user experience, not become the center of attention. Make it easy to select an item. If it’s hard to tap an item in your collection, people will get frustrated and lose interest before reaching the content they want. Use adequate padding around content to keep the layout clean and prevent overlapping of content.

**Consider using a table instead of a collection for text.**
It’s generally simpler and more efficient to view and digest textual information when it’s displayed in a scrollable list.

**Use caution when making dynamic layout changes.**
The layout of a collection can be changed at any time. If you dynamically change the layout while people are viewing and interacting with it, be sure the change makes sense and is easy to track. Unmotivated layout changes can make your app seem unpredictable and difficult to use. If context is lost due to a layout change, people are likely to feel like they’re no longer in control.


### Image Views
An image view displays a single image or an animated sequence of images over a transparent or opaque background. Within an image view, images may be stretched, scaled, sized to fit, or pinned to a specific location. Image views are noninteractive by default.

**If possible, make sure all images in an animated sequence are consistently sized.**
Ideally, images should be prescaled to fit the view so the system doesn't have to do any scaling. If the system must perform scaling, it's easiest to achieve the desired results when all images are the same size and shape.

### Maps
A map view lets you display geographical data within your app and supports most of the functionality provided by the built-in Maps app. A map view can be configured to show a standard map, satellite imagery, or both. It can include pins and overlays, and supports zooming and panning. If your app supports routing, such as in a run-tracking app, you can use a map view to display the route.

In general, keep your map interactive.People are accustomed to using gestures to interact with the Maps app, and expect to be able to interact with your map in similar ways.

Use expected pin colors. A pin identifies a point of interest on your map. People are familiar with the standard pin colors in the Maps app. Avoid redefining the meaning of these colors in your app. Use red for a destination, green for a starting location, and purple for a user-specified location.

### Pages
A page view controller provides a way to implement linear navigation between pages of content, such as in a document, book, notepad, or calendar. A page view controller uses one of two styles to manage transitions between pages during navigation—scrolling or page-curl. A scrolling transition has no specific appearance; pages fluidly scroll from one to the next. A page-curl transition causes pages to curl over as you swipe across the screen, turning like pages in a physical book.

If appropriate, implement a way to navigate nonlinearly. When a page view controller is used, pages flow sequentially and there’s no way to jump between nonadjoining pages. If people may need to access pages out of sequence in your app, implement a custom control that provides this functionality.

### Popovers
A popover is a transient view that appears above other content onscreen when you tap a control or in an area. Typically, a popover includes an arrow pointing to the location from which it emerged. Popovers can be nonmodal or modal. A nonmodal popover is dismissed by tapping another part of the screen or a button on the popover. A modal popover is dismissed by tapping a Cancel or other button on the popover.
Popovers are most appropriate on larger screens and can contain any variety of elements, including navigation bars, toolbars, tab bars, tables, collections, images, maps, and custom views. When a popover is visible, interactions with other views are normally disabled until the popover is dismissed. Use a popover to show options or information related to the content onscreen. Many iPad apps, for example, show a popover of sharing options when you tap the Action button.
- Avoid displaying popovers on iPhones
- Use a Close button for confirmation and guidance only.
- Always save work when automatically closing a nonmodal popover.
- Position popovers appropriately onscreen.
- Show one popover at a time.
- Don’t show another view over a popover.
- When possible, let users close one popover and open another with a single tap.
- Avoid making a popover too big.
- Make sure custom popovers look like popovers.
- Provide a smooth transition when changing the size of a popover.

### Scroll Views
A scroll view allows users to browse content, such as text in a document or a collection of images, that’s larger than the visible area. As people swipe, flick, drag, tap, and pinch, a scroll view follows the gesture, revealing or zooming content in a way that feels natural. A scroll view itself has no appearance, but does display transient scrolling indicators as people interact with it. A scroll view can also be configured to operate in paging mode, where scrolling reveals an entirely new page of content rather than moving around the current page.

- Support zoom behavior appropriately. 
- Consider showing a page control element when a scroll view is in paging mode.
- Don’t place a scroll view inside of another scroll view.
- In general, display one scroll view at a time.

### Split Views
- A split view manages the presentation of two side-by-side panes of content, with persistent content in the primary pane and related information in the secondary pane.

- They can contain any variety of elements, including navigation bars, toolbars, tab bars, tables, collections, images, maps, and custom views

- Choose a split-view layout that works well with your content. By default, a split view devotes a third of the screen to the primary pane and two-thirds to the secondary pane. The screen can also be split into halves. Choose an appropriate split based on your content, and make sure the panes don’t look unbalanced.

- In general, restrict navigation to one side of a split view. 

- Provide multiple ways to access a hidden primary pane. On layouts where the primary pane may be offscreen, be sure to provide a button—typically in a navigation bar—to reveal the pane.

### Tables

- A table presents data as a scrolling, single-column list of rows that can be divided into sections or groups. Use a table to display large or small amounts of information cleanly and efficiently in the form of a list.

- iOS implements two styles of table, plain and grouped.

  -  Plain: Rows can be separated into labeled sections, and an optional index can appear vertically along the right edge of the table. A header can appear before the first item in a section, and a footer can appear after the last item.

- Begin showing table content quickly. Don’t wait for extensive table content to load before showing something. Fill onscreen rows with textual data immediately and show more complex data—such as images—as it becomes available.

- Communicate progress as content loads. If a table’s data takes time to load, show a progress bar or spinning activity indicator to reassure people that your app is still running.

- Keep content fresh. Consider updating your table’s content regularly to reflect newer data. Just don’t change the scrolling position. Instead, add the content to the beginning or end of the table, and let people scroll to it when they’re ready. Some apps display an indicator when new data has been added, and provide a control for jumping right to it.

- Avoid combining an index with table rows containing right-aligned elements. An index is controlled by performing large swiping gestures. If other interactive elements reside nearby, such as disclosure indicators, it may be difficult to discern the user’s intent when a gesture occurs and the wrong element may be activated.
 
- Keep text succinct to avoid clipping. Truncated words and phrases are hard to scan and decipher. Text truncation is automatic in all table cell styles, but it can present more or less of a problem depending on which cell style you use and where truncation occurs.

- Provide feedback when a selection is made. People expect a row to highlight briefly when its content is tapped. Then, people expect a new view to appear or something to change, such as a checkmark appearing, that indicates a selection has been made.

### Text Views

- A text view displays multiline, styled text content. Text views can be any height and enable scrolling when the content extends outside of the view. By default, content within a text view is left-aligned and uses the system font in black. If a text view is editable, a keyboard appears when you tap inside the view.

- Keep text legible. Although you can use multiple fonts, colors, and alignments in creative ways, it’s essential to maintain the readability of your content. It’s a good idea to adopt Dynamic Type so your text still looks good if people change text size on their device. You should also test your content with accessibility options enabled, such as bold text.

- Show the appropriate keyboard type. iOS provides several different keyboard types, each designed to facilitate a different type of input. To streamline data entry, the keyboard displayed during the editing of a text view should be appropriate for the type of content in the field

### Web Views

- A web view loads and displays rich web content, such as embedded HTML and websites, directly within your app. Mail uses a web view, for example, to show HTML content in messages.

- Enable forward and back navigation when appropriate. Web views support forward and back navigation, but this behavior is disabled by default. If people will use your web view to visit multiple pages, enable forward and back navigation, and provide corresponding controls to initiate these features.

- Avoid using a web view to build a web browser. Using a web view to let people briefly access a website without leaving the context of your app is fine, but Safari is the primary way people browse the web on iOS.
-------------------------------------------------------------

## Controls

### Buttons
Buttons initiate app-specific actions, have customizable backgrounds, and can include a title or an icon. The system provides a number of predefined button styles for most use cases. You can also design fully custom buttons.

**System Buttons**

System buttons often appear in navigation bars and toolbars, but may be used anywhere.

* Use verbs in titles. An action-specific title shows that a button is interactive and says what happens when you tap it.
* Use title-case for titles. Capitalize every word except articles, coordinating conjunctions, and prepositions of four or fewer letters.
* Keep titles short. Overly long text can crowd your interface and may get truncated on smaller screens.
* Consider adding a border or a background only when necessary. By default, a system button has no border or background. In some content areas, however, a border or background is necessary to denote interactivity. In the Phone app, bordered number keys reinforce the traditional model of making a call, and the background of the Call button provides an eye-catching target that’s easy to hit.

**Detail Disclosure Buttons**

A Detail Disclosure button opens a view—typically, a modal view—containing additional information or functionality related to a specific item onscreen. Although you can use them in any type of view, Detail Disclosure buttons are commonly used in tables to access information about specific rows.

* Use Detail Disclosure buttons appropriately in tables. When a Detail Disclosure button is present in a table row, tapping the button shows additional information. Tapping elsewhere selects the row or results in app-defined behavior. If you want people to tap the entire row to see additional detail, don’t use a Detail Disclosure button. Instead, use a detail disclosure accessory control, which appears as a chevron.

**Info Buttons**

An Info button reveals configuration details about an app, sometimes on the back of the current view, after flipping the view around. Info buttons come in two styles—light and dark. Pick the style that best coordinates with your app’s design and doesn’t get lost onscreen.

**Add Contact Buttons**

Users can tap an Add Contact button to browse a list of existing contacts and to select one for insertion into a text field or other view. In Mail, for example, you can tap the Add Contact button in the To field of a message to select a recipient from your list of contacts.

* Allow keyboard entry in addition to the Add Contact button. The Add Contact button provides an alternative, not a replacement, to typing contact information. It’s fine to provide it as a shortcut for adding existing contacts, but let people enter contact information with the keyboard too.

### Edit Menus

People can touch and hold or double-tap an element in a text field, a text view, a web view, or an image view to select content and reveal edit options, such as Copy and Paste.

* Show appropriate commands for the current context. By default, the options include Cut, Copy, Paste, Select, Select All, and Delete commands, any of which can optionally be disabled. If nothing is selected, the menu shouldn’t show options that require a selection, such as Copy or Cut. Similarly, the menu shouldn’t have a Select option if something is already selected.

* Adjust placement of edit options, if necessary. By default, the menu is positioned above or below the insertion point or selection, depending on available space, and includes a pointer to the related content. Although you can’t change the shape of the menu, its position is configurable—you can prevent it from covering important content or parts of your interface.

* Don’t implement other controls with the same functionality as the edit menu. Providing multiple ways to initiate an operation results in an inconsistent user experience and leads to confusion. If your app lets people use the menu to copy content, for example, don’t implement a copy button too.

* Allow potentially useful noneditable text to be selected and copied. People often want to add static content, such as an image label or social media status, to an email, a note, or a web search.

* Don’t add edit options to a button. If you do this, people attempting to reveal the options will end up activating the button instead.

* Make edit operations undoable. The menu doesn’t require confirmation before its actions are performed. Because someone could change their mind after performing an operation, always implement undo and redo support.

* Expand edit options with useful custom commands. You can add value by providing additional app-specific commands. Like the standard commands, any custom commands should operate on selected text or objects.

* Show custom commands after the system-provided ones. Don’t intersperse custom commands with the system-provided ones, which are well known and frequently used.

* Minimize the number of custom commands. Don’t overwhelm people with too many choices.

* Keep custom command names short. Command names should be verbs or short verb phrases that succinctly describe the action to be performed. Use title-style capitalization—capitalize every word except articles, coordinating conjunctions, and prepositions of four or fewer letters.


### Labels

A label describes an onscreen interface element or provides a short message. Although people can’t edit labels, they can sometimes copy the content of labels. Labels can display any amount of static text, but are best kept short.

* Keep labels legible. Labels can include plain or styled text. If you adjust the style of a label or use custom fonts, be sure to not sacrifice legibility. It’s best to adopt Dynamic Type so your labels still look good when a user changes text size on their device.You should also test your labels with accessibility options enabled, such as bold text.

### Page Controls

A page control shows the position of the current page in a flat list of pages. It appears as a series of small indicator dots, representing the available pages in the order they were opened. A solid dot denotes the current page. Visually, these dots are always equidistant, and are clipped if too many appear onscreen. Users can tap the leading or trailing edge of a page control to visit the next or previous page, but they can't tap a specific dot to go to a specific page. Navigation always occurs sequentially, usually by swiping the page to one side.

* Don’t use a page control with hierarchical pages. A page control doesn’t show how pages are related or indicate which page corresponds to each dot. This type of control is designed for pages that are peers to one another.

* Don’t display too many pages. More than about 10 dots are hard to count at a glance, and more than about 20 open pages are time-consuming to visit in sequence. If your app needs to display more than 20 pages as peers, consider using a different arrangement—such as a grid—that enables nonsequential navigation.

* Center page controls at the bottom of the screen. A page control should always be centered and positioned between the bottom of the content and the bottom of the screen. This keeps it visible, without blocking content.

### Pickers
A picker includes one or more scrollable lists of distinct values, each of which has a single selected value—appearing in darker text in the center of the view. A picker is often displayed at the bottom of the screen or in a popover when the user is editing a field or tapping a menu. Pickers can also appear inline, such as while editing a date in a Calendar event. The height of a picker is roughly the height of five rows of list values. The width of a picker is either the width of the screen or its enclosing view, depending on the device and context.

###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Pickers.png)  
**Use predictable and logically ordered values.** Many values in a picker may be hidden when the scrollable lists are stationary. It's best when people can predict what these values are, such as with a list of alphabetized countries, so they can move through the lists quickly.

**Avoid switching screens to show a picker.** A picker works well when displayed in context, below or in close proximity to the field being edited.

**Use a table instead of a picker for large value lists. **Long lists can be tedious to navigate in a picker. A table has adjustable height and can include an index, making scrolling much faster.

For developer guidance, see [UIPickerView](https://developer.apple.com/documentation/uikit/uipickerview)

### Date Pickers
A date picker is an efficient interface for selecting a specific date, time, or both. It also provides an interface for displaying a countdown timer.
###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Date_Pickers.png)  
A date picker has four modes, each of which presents a different set of selectable values.

* **Date**. Displays months, days of the month, and years.
* **Time**. Displays hours, minutes, and (optionally) an AM/PM designation.
* **Date and time**. Displays dates, hours, minutes, and (optionally) an AM/PM designation.
* **Countdown timer**. Displays hours and minutes, up to a maximum of 23 hours and 59 minutes.
The exact values shown in a date picker and their order depend upon the user’s locale.

**Consider providing less granularity when specifying minutes**. By default, a minute list includes 60 values (0 to 59). You can optionally increase the minute interval as long as it divides evenly into 60. For example, you might want quarter-hour intervals (0, 15, 30, and 45).

For developer guidance, see [UIDatePicker](https://developer.apple.com/documentation/uikit/uidatepicker).
### Progress indicator
Don’t make people sit around staring at a static screen waiting for your app to load content or perform lengthy data processing operations. Use activity indicators and progress bars to let people know your app isn’t stalled and to give them some idea of how long they’ll be waiting.

See also [Loading](https://developer.apple.com/design/human-interface-guidelines/ios/app-architecture/loading/).

### Activity Inicators
An activity indicator spins while an unquantifiable task, such as loading or synchronizing complex data, is performed. It disappears when the task completes. Activity indicators are noninteractive.

###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Activity_Indicators.png)  

****Favor progress bars over activity indicators****. If activity is quantifiable, use a progress bar instead of an activity indicator so people can better gauge what’s happening and how long it will take.

**Keep activity indicators moving. **People associate a stationary activity indicator with a stalled process. Keep it spinning so they know something’s happening.

**If it’s helpful, provide useful information while waiting for a task to complete.** Include a label above an activity indicator to give extra context. Avoid vague terms like loading or authenticating because they don’t usually add any value.

For developer guidance, see [UIActivityIndicatorView](https://developer.apple.com/documentation/uikit/uiactivityindicatorview).

### Progress Bars
A progress bar includes a track that fills from left to right to show the progression of a task with a known duration. Progress bars are noninteractive, although they are often accompanied by a button for canceling the corresponding operation.

###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Progress_Bar.png)  

**Always report progress accurately.** Don’t display inaccurate progress information just to make your app appear busy. Only use progress bars for tasks that are quantifiable. Otherwise, use an activity indicator.

**Use progress bars for tasks with a well-defined duration.** Progress bars are great for showing the status of a task, especially when it helps convey how much longer the task needs to complete.

**Hide the unfilled portion of track in navigation bars and toolbars. **By default, a progress bar’s track includes both filled and unfilled portions. When used in a navigation bar or toolbar, such as to denote a page loading, a progress bar should be configured to hide the unfilled portion of the track.

**Consider customizing a progress bar’s appearance to match your app. **A progress bar’s appearance can be adjusted to match your app’s design. You can specify, for example, a custom tint or image for both the track and fill.

For developer guidance, see [UIProgressView](https://developer.apple.com/documentation/uikit/uiprogressview).

### Network Activity Indicators
On all devices except iPhone X, a network activity indicator spins in the status bar at the top of the screen as networking occurs. It disappears when networking is complete. This indicator looks just like an activity indicator and is noninteractive.
### 
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/network_activity.png)  
**Show this indicator only for network operations lasting more than a few seconds. **Don’t display the indicator for quick network operations because it’s likely to disappear before anyone notices its presence or realizes what it’s meant to communicate.

See also Status Bars. For developer guidance, see the networkActivityIndicatorVisible method of [UIApplication](https://developer.apple.com/documentation/uikit/uiapplication).
### Refresh Content Controls.
A refresh control is manually initiated to immediately reload content, typically in a table view, without waiting for the next automatic content update to occur. A refresh control is a specialized type of activity indicator, is hidden by default, and becomes visible when dragging down on the view to be reloaded. In Mail, for example, you can drag the list of Inbox messages down to check for new messages.

###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Refresh_Controls.png)  

**Perform automatic content updates.** Although people appreciate being able to trigger an immediate content refresh, they also expect automatic refreshes to occur periodically. Don’t make users responsible for initiating every update. Keep data fresh by updating it regularly.

**Supply a short title only if it adds value.** Optionally, a refresh control can include a title. In most cases, this is unnecessary, as the animation of the control indicates that content is loading. If you do include a title, don’t use it to explain how to perform a refresh. Instead, provide information of value about the content being refreshed. A refresh control in Podcasts, for example, uses a title to tell people when the last podcast update occurred.

For developer guidance, see [UIRefreshControl](https://developer.apple.com/documentation/uikit/uirefreshcontrol).
### Segmented Controls
A segmented control is a linear set of two or more segments, each of which functions as a mutually exclusive button. Within the control, all segments are equal in width. Like buttons, segments can contain text or images. Segmented controls are often used to display different views. In Maps, for example, a segmented control lets you switch between Map, Transit, and Satellite views.

###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Segmented_Controls.png)  
**Limit the number of segments to improve usability.** Wider segments are easier to tap. On iPhone, a segmented control should have five or fewer segments.

**Try to keep segment content size consistent.** Because all segments have equal width, it doesn’t look great if content fills some segments but not others.

**Avoid mixing text and images in a segmented control.** Although individual segments can contain text or images, mixing the two in a single control can lead to a disconnected and confusing interface.

**Position content appropriately in a custom segmented control. **If you change the background appearance of a segmented control, make sure content still looks good and doesn’t appear misaligned.

For developer guidance, see [UISegmentedControl](https://developer.apple.com/documentation/uikit/uisegmentedcontrol).
### Sliders
A slider is a horizontal track with a control called a thumb, which you can slide with your finger to move between a minimum and maximum value, such as screen brightness level or position during media playback. As a slider’s value changes, the portion of track between the minimum value and the thumb fills with color. A slider can optionally display left and right icons that illustrate the meaning of the minimum and maximum values.
###
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/sliders.png)  

**Customize a slider’s appearance if it adds value.** A slider’s appearance, including track color, thumb image, and left and right icons, can be adjusted to blend with your app’s design and to communicate intent. A slider that adjusts image size, for example, could show a small image icon on the left and a large image icon on the right.

**Don’t use a slider to adjust audio volume.** If you need to provide volume control in your app, use a volume view, which is customizable and includes a volume-level slider and a control for changing the active audio output device. To learn about implementing a volume view, see MPVolumeView.

For more information regarding developer guidance visit [UIKit - UISlider](https://developer.apple.com/documentation/uikit/uislider)
### Steppers
A stepper is a two-segment control used to increase or decrease an incremental value. By default, one segment of a stepper displays a plus symbol and the other displays a minus symbol. These symbols can be replaced with custom images, if desired.

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Steppers.png)  


**Make the value affected by the stepper obvious.** A stepper itself doesn’t display any values, so make sure people know which value they’re changing when they use a stepper.

**Don’t use a stepper when large value changes are likely.** Steppers work well for making small changes that require a few taps. On a printing screen, for example, it makes sense to use a stepper to set the number of copies because people rarely change this setting by much. On the other hand, it doesn’t make sense to use a stepper to choose a page range because even a reasonable page range would require lots of taps.

For developer guidance, see [https://developer.apple.com/documentation/uikit/uistepper](UIStepper.)
### Switches
A switch is a visual toggle between two mutually exclusive states—on and off.
![](https://developer.apple.com/design/human-interface-guidelines/ios/images/Switches_Default.png)  

**Consider adjusting a switch’s appearance to match the style of your app.** If it works well in your app, change the colors of a switch in its on and off states or use custom imagery to represent the switch.

Use switches in table rows only. Switches are intended for use in tables, such as in a list of settings that can be toggled on and off. If you need similar functionality in a toolbar or navigation bar, use a button instead, and provide two distinct icons that communicate the states.

**Avoid adding labels to describe the values of a switch.** Switches are either on or off. Providing labels that describe these states is redundant and clutters the interface.

**Consider using switches to manage the availability of related interface elements.** Switches often affect other content onscreen. Enabling the Airplane Mode switch in Settings, for example, disables certain other settings, such as Cellular and Personal Hotspot. Disabling the Wi-Fi switch in Settings > Wi-Fi causes available networks and other options to disappear.


### Text Fields
A text field is a single-line, fixed-height field, often with rounded corners, that automatically brings up a keyboard when the user taps it. Use a text field to request a small amount of information, such as an email address.

**Show a hint in a text field to help communicate purpose.** A text field can contain placeholder text—such as "Email" or "Password"—when there’s no other text in the field. Don’t use a separate label to describe a text field when placeholder text is sufficient.

**Display a Clear button in the right end of a text field when appropriate.** When this element is present, tapping it clears the contents of the text field, eliminating the need to keep tapping the Delete key.

**Use secure text fields when appropriate.** Always use a secure text field when your app asks for sensitive data, such as a password.

**Use images and buttons to provide clarity and functionality in text fields.** You can display custom images in the left or right sides of a text field, or you can add a system-provided button, such as the Bookmarks button. In general, use the left end of a text field to indicate a field’s purpose and the right end to indicate the presence of additional features, such as bookmarking.

For devloper guidance, see [UITextField](https://developer.apple.com/documentation/uikit/uitextfield)
![Email Keybaord](https://developer.apple.com/design/human-interface-guidelines/ios/images/Text_Fields_Email.png)  
![Phone Keyboard](https://developer.apple.com/design/human-interface-guidelines/ios/images/Text_Fields_Phone.png)
### Keyboards
Show the appropriate keyboard type. iOS provides several different keyboard types, each designed to facilitate a different type of input. To streamline data entry, the keyboard displayed when editing a text field should be appropriate for the type of content in the field. If your app asks for an email address, for example, it should display the email address keyboard. For a complete list of available keyboard types, see the [UIKeyboardType ](https://developer.apple.com/documentation/uikit/uikeyboardtype)constant of [UITextInputTraits](https://developer.apple.com/documentation/uikit/uitextinputtraits).

For related guidance, see [Custom Keyboards](https://developer.apple.com/design/human-interface-guidelines/ios/extensions/custom-keyboards/).

# Bars
-------------------------------------------------------------
## Navigation Bars
A navigation bar appears at the top of an app screen, below the status bar, and enables navigation through a series of hierarchical screens. When a new screen is displayed, a back button, often labeled with the title of the previous screen, appears on the left side of the bar. Sometimes, the right side of a navigation bar contains a control, like an Edit or a Done button, for managing the content within the active view. In a split view, a navigation bar may appear in a single pane of the split view. Navigation bars are translucent, may have a background tint, and can be configured to hide when the keyboard is onscreen, a gesture occurs, or a view resizes.
 
**Consider temporarily hiding the navigation bar when displaying full-screen content.** The navigation bar can be distracting when you want to focus on content. Temporarily hide the bar to provide a more immersive experience. Photos hides the navigation bar and other interface elements when viewing full-screen photos. If you implement this type of behavior, let users restore the navigation bar with a simple gesture, like a tap.

### Navigation Bar Titles
**Consider showing the title of the current view in the navigation bar.** In most cases, a title helps people understand what they’re looking at. However, if titling a navigation bar seems redundant, you can leave the title empty. For example, Notes doesn’t title the current note because the first line of content supplies all the context needed.

**Standard Title Preview**

![Standard Title](https://developer.apple.com/design/human-interface-guidelines/ios/images/NavigationBar_Standard.png)

**Large Title Preview**

![Large Title](https://developer.apple.com/design/human-interface-guidelines/ios/images/NavigationBar_Large.png)

**Use a large title when you need to provide extra emphasis on context.** In some apps, the big, bold text of a large title can help orient people as they browse and search. In a tabbed layout, for example, large titles can help clarify the active tab and inform the user when they've scrolled to the top. Phone uses this approach, while Music uses large titles to differentiate content areas like albums, artists, playlists, and radio. A large title transitions to a standard title as the user begins scrolling content. Large titles don't make sense in all apps and should never compete with content. Although the Clock app has a tabbed layout, large titles are unnecessary because each tab has a distinct, recognizable layout.

### Navigation Bar Controls
**Avoid crowding a navigation bar with too many controls.** In general, a navigation bar should contain no more than the view’s current title, a back button, and one control that manages the view’s contents. If you use a segmented control in the navigation bar, the bar shouldn’t include a title or any controls other than the segmented control.

**Use the standard back button.** People know that the standard back button lets them retrace steps through a hierarchy of information. However, if you implement a custom back button, make sure it still looks like a back button, behaves intuitively, matches the rest of your interface, and is consistently implemented throughout your app. If you replace the system-provided back button chevron with a custom image, supply a custom mask image too. iOS uses this mask to animate the button title during transitions.

**Don’t include multisegment breadcrumb paths.** The back button always performs a single action—returning to the previous screen. If you think people might get lost without the full path to the current screen, consider flattening your app’s hierarchy.

**Give text-titled buttons enough room.** If your navigation bar includes multiple text buttons, the text of those buttons may appear to run together, making the buttons indistinguishable. Add separation by inserting a fixed space item between the buttons.

**Consider using a segmented control in a navigation bar to flatten your app's information hierarchy.** If you use a segmented control in a navigation bar, do so only at the top level of your hierarchy and be sure to choose accurate back-button titles at lower levels.

## Search Bars
A search bar allows people to search through a large collection of values by typing text into a field. A search bar can be displayed alone, or in a navigation bar or content view. When displayed in a navigation bar, a search bar can be pinned to the navigation bar so it's always accessible, or it can be collapsed until the user swipes down to reveal it.

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/SearchBar_Prominent.png)

**Use a search bar instead of a text field to implement search.** A text field doesn’t have the standard search bar appearance that people expect.

**Enable the Clear button.** Most search bars include a Clear button that erases the contents of the field.

**Enable the Cancel button when appropriate.** Most dedicated search bars include a Cancel button that immediately terminates the search.

**Clear button Preview**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/search_Clear.png)
 
**Cancel button Preview**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/search_Cancel.png)

**If necessary, provide hints and context in a search bar.** A search bar's field can contain placeholder text—like “Search Clothing, Shoes and Accessories” or simply “Search”—as a reminder of the context being searched. A succinct, one-line prompt with appropriate punctuation can also appear directly above a search bar to provide guidance. Stocks uses a prompt to let people know they can enter a company name or stock symbol.

 
**Placeholder text**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/search_Placeholder.png)
 
**Introductory text**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/sentenceSearch_bar.png)

**Consider providing helpful shortcuts and other content below a search bar.** Use the area under a search bar to help people get to content faster. Safari, for example, shows your bookmarks as soon as you tap the search field. Select one to go right to it without entering any search terms. Stocks shows a list of results as you type into the search field. Tap one at any time without typing any more characters.

### Scope Bars
A scope bar can be added to a search bar to let people refine the scope of a search.

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/ScopeBar.png)

**Favor improving search results over including a scope bar.** A scope bar can be useful when there are clearly defined categories in which to search. However, it’s best to improve search results so scoping isn’t necessary.

## Status Bars
The status bar appears along the upper edge of the screen and displays useful information about the device’s current state, like the time, cellular carrier, network status, and battery level. The actual information shown in the status bar varies depending on the device and system configuration.

**Use the system-provided status bar.** People expect the status bar to be consistent systemwide. Don’t replace it with a custom status bar.

 
**Light status bar**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/StatusBar_Light.png)
 
**Dark status bar**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/StatusBar_Dark.png)

**Coordinate the status bar style with your app design.** The visual style of the status bar’s text and indicators is either light or dark, and can be set globally for your app or individually for different screens. A dark status bar works well above light-colored content and a light status bar works well above dark-colored content.

**Obscure content under the status bar.** By default, the background of the status bar is transparent, allowing content beneath to show through. Keep the status bar readable and don’t imply that content behind it is interactive. There are several common techniques for doing this:

* Use a navigation bar in your app, which automatically displays a status bar background and ensures that content doesn’t appear under the status bar.
* Display a custom image, like a gradient or solid color, behind the status bar.
* Place a blurred view behind the status bar.

**Consider temporarily hiding the status bar when displaying full-screen media.** A status bar can be distracting when users are trying to focus on media. Temporarily hide these elements to provide a more immersive experience. The Photos app, for example, hides the status bar and other interface elements when the user browses full-screen photos.

**Avoid permanently hiding the status bar.** Without a status bar, people must leave your app to check the time or see if they have a Wi-Fi connection. Let people redisplay a hidden status bar by using a simple, discoverable gesture. When browsing full-screen photos in the Photos app, a single tap shows the status bar again.

**Use the status bar to denote network activity.** When your app uses the network, especially for lengthy operations, show the network activity status bar indicator so people know activity is occurring. See Network Activity Indicators.

## Tab Bars
* Appears at the bottom of an app screen
* Provides the ability to quickly switch between different sections of an app
* Translucent, may have a background tint, maintain the same height in all screen orientations, and are hidden when a keyboard is displayed.
* May contain any number of tabs, but the number of visible tabs varies based on the device size and orientation.
* If some tabs can’t be displayed due to limited horizontal space, the final visible tab becomes a More tab, which eveals the additional tabs in a list on a separate screen.

**In general, use a tab bar to organize information at the app level**
**Use a tab bar strictly for navigation.**
* Should not be used to perform actions. If you need to provide controls that act on elements in the current view, use a toolbar instead.
* Avoid having too many tabs.
* Include essential tabs only, and use the minimum tabs necessary for your information hierarchy.
* In general, use between three and five tabs on iPhone. A few more are acceptable on iPad.

**Don’t remove or disable a tab when its function is unavailable.**
* Ensure that all tabs are always enabled, and explain why a tab’s content is unavailable. For example, if there are no songs on an iOS device, the My Music tab in the Music app explains how to download songs.

**Always switch contexts in the attached view.**
* Selecting a tab should always affect the view that’s directly attached to the tab bar, not another view elsewhere on screen.
* Selecting a tab in a popover shouldn’t cause the view behind the popup to change.

**Make sure tab bar icons are visually consistent and balanced.**

**Use badging to communicate unobtrusively.** You can display a badge—a red oval containing white text and either a number or an exclamation point—on a tab to indicate that new information is associated with that view or mode.

**TAB BAR VS TOOLBAR**
* A tab bar lets the user switch quickly between different sections of an app, such as the Alarm, Stopwatch, and Timer tabs in the Clock app.
* A toolbar contains buttons for performing actions related to the current context, like creating an item, deleting an item, adding an annotation, or taking a photo.
* Tab bars and toolbars never appear together in the same view.

## Toolbars
* Appears at the bottom of an app screen and contains buttons for performing actions relevant to the current view or content within it.
* Translucent, may have a background tint, and often hide when people are unlikely to need them.
* Hidden when a keyboard is onscreen.

**Provides relevant toolbar buttons.**
* Should contain frequently used commands that make sense in the current context.

**Consider whether icons or text-titled buttons are right for your app.**

* Icons work well when you need more than three toolbar buttons.
* When you have three buttons or fewer, text can sometimes be clearer.

**Avoid using a segmented control in a toolbar.**

* Segmented controls let people switch contexts, whereas a toolbar is specific to the current screen.

* If you need to provide a way to switch contexts, consider using a tab bar instead.

**Give text-titled buttons enough room.**

If your toolbar includes multiple buttons, the text of those buttons may appear to run together, making the buttons

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/ToolBar_Bottom.png)

# App Architecture
## Accessibility

**Provide alternative text labels for images, icons, and interface elements.** Alternative text labels aren’t visible onscreen, but they let VoiceOver audibly describe what's onscreen, making navigation easier for people with visual impairments.

**Respond to accessibility preferences.** Your app should also check and respond to accessibility preferences when appropriate, such as when the option to reduce motion is enabled.

**Test your app with accessibility features.** In addition to text and motion changes, accessibility options can change contrast, invert colors, reduce transparency, and more.

**Include closed captions and audio descriptions.** Closed captions allow the deaf and hard-of-hearing to perceive spoken dialogue and other audible content in videos.

**Use sufficient color contrast ratios.** Strive for a minimum contrast ratio of 4.5:1, although 7:1 is preferred because it meets more stringent accessibility standards.

## Multitasking
All IOS apps need to be able to quickly switch to different apps altogether because of multitasking. An app written for IOS should be able to "pause" to be in the background once views are switched. Along with this, the app should be able to do split view on iPads with other apps by not taking up too much CPU, memory, screen space, or other system resources. **Be prepared for interruptions** and keep in mind that the app should be able to resume when the user is ready, be adaptable for different view sizes, and adjust volume appropriately- that means if the user gets a call while the app is running, stop the app audio for the call and resume when it is over.

## Modality
Modality is a design technique that presents content in a temporary mode that’s separate from the user's previous current context and requires an explicit action to exit. Presenting content modally can:

* Help people focus on a self-contained task or set of closely related options
* Ensure that people receive and, if necessary, act on critical information

iOS provides Alerts, Activity Views (or Share sheets), and Action Sheets that you use in specific situations in your app. To present custom modal content in your app, iOS 13 and later supports the following presentation styles.

### Sheet
The sheet presentation style appears as a card that partially covers the underlying content and dims all uncovered areas to prevent interaction with them. The top edge of the parent view or a previous card is visible behind the current card to help people remember the task they suspended when they opened the card. People dismiss a card by:

* Swiping down from the top of the screen
* Swiping down from anywhere on the screen when card content is scrolled to the top
* Tapping a button

Use a sheet for nonimmersive modal content that doesn’t enable a complex task.

### Fullscreen
The fullscreen presentation style covers the entire screen. The previous view is completely covered, minimizing visual distraction. People dismiss a full-screen modal view by tapping a button.

Use a full-screen modal view for immersive content—such as videos, photos, or camera views—or a complex task that benefits from a full-screen presentation, such as marking up a document or editing a photo.

> NOTE: 
> If you use the current context modal view style to display modal content within a split view pane, > > popover, or other view that isn’t fullscreen, you should switch to using a sheet when presenting modal content in a compact environment.

**Use modality when it makes sense.** Create a modal experience only when it’s critical to focus people’s attention on making a choice or performing a task that’s different from their current task. A modal experience takes people out of their current context and requires an action to dismiss, so it’s essential to use it only when it provides a clear benefit.

**Reserve alerts for delivering essential - and ideally actionable - information.** Typically, an alert appears because something has gone wrong. Because an alert interrupts the experience and requires a tap to dismiss, it’s important for people to feel that the intrusion is warranted. For guidance, see Alerts.

**Keep modal tasks simple, short, and narrowly focused.** Avoid creating an app within your app. If a modal task is too complex, people can lose sight of the task they suspended when they entered the modal context. Be especially wary of creating modal tasks that involve a hierarchy of views because people can get lost and forget how to retrace their steps. If a modal task must contain subviews, provide a single path through the hierarchy and a clear path to completion. Avoid using a Done button for anything other than completing the task.

**Always include a button that dismisses the modal view.** For example, you might use Done or Cancel. Including a button ensures that the modal view is accessible to assistive technologies and provides an alternative to dismissal gestures.

**When necessary, help people avoid data loss by getting confirmation before closing a modal view.** Regardless of whether people use a dismiss gesture or a button to close the view, if the action could result in the loss of user-generated content, present an action sheet that explains the situation and gives people ways to resolve it.

**Don’t display a card that appears on top of a popover.** Although you can display a card within a popover, nothing should appear on top of a popover (except possibly an alert). In rare cases when you need to present a card after people take an action in a popover, close the popover before displaying the card.

**In general, display a title that identifies the modal task.** When people enter a modal task, they switch away from their previous context, so it’s a good idea to make the new context clear. You might also provide text in other parts of the view that more fully describes the task or provides guidance.

**Coordinate the modal view appearance with your app.** For example, when a modal view includes a navigation bar, it should use the same appearance as the navigation bar in your app.

**Choose a modal transition style that makes sense in your app.** Use a transition style that coordinates with your app and enhances the awareness of the temporary context shift. The default transition vertically slides the modal view up from the bottom of the screen and back down when it’s dismissed. Use consistent modal transition styles throughout your app.

### Context Menus
In iOS 13 and later, you can use context menus to give people access to additional functionality related to onscreen items without cluttering the interface.
* Adopt context menus consistently.
* Include only the most commonly used commands that apply to the item.
* Use submenus to manage complexity. 
* Keep submenus to one level. 
* Place the most frequently used items at the top of the menu.
* Use separators to group related menu items.
* Avoid providing a context menu and an edit menu for the same item.
* Avoid providing an action button that opens the item preview.