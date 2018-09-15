# Bars

## Navigation Bars
A navigation bar appears at the top of an app screen, below the status bar, and enables navigation through a series of hierarchical screens. When a new screen is displayed, a back button, often labeled with the title of the previous screen, appears on the left side of the bar. Sometimes, the right side of a navigation bar contains a control, like an Edit or a Done button, for managing the content within the active view. In a split view, a navigation bar may appear in a single pane of the split view. Navigation bars are translucent, may have a background tint, and can be configured to hide when the keyboard is onscreen, a gesture occurs, or a view resizes.
 
**Consider temporarily hiding the navigation bar when displaying full-screen content.** The navigation bar can be distracting when you want to focus on content. Temporarily hide the bar to provide a more immersive experience. Photos hides the navigation bar and other interface elements when viewing full-screen photos. If you implement this type of behavior, let users restore the navigation bar with a simple gesture, like a tap.

### Navigation Bar Titles
**Consider showing the title of the current view in the navigation bar.** In most cases, a title helps people understand what they’re looking at. However, if titling a navigation bar seems redundant, you can leave the title empty. For example, Notes doesn’t title the current note because the first line of content supplies all the context needed.

**Standard Title Preview**

![Standard Title](https://developer.apple.com/design/human-interface-guidelines/ios/images/NavigationBar_Standard_2x.png)

**Large Title Preview**

![Large Title](https://developer.apple.com/design/human-interface-guidelines/ios/images/NavigationBar_Large_2x.png)

**Use a large title when you need to provide extra emphasis on context.** In some apps, the big, bold text of a large title can help orient people as they browse and search. In a tabbed layout, for example, large titles can help clarify the active tab and inform the user when they've scrolled to the top. Phone uses this approach, while Music uses large titles to differentiate content areas like albums, artists, playlists, and radio. A large title transitions to a standard title as the user begins scrolling content. Large titles don't make sense in all apps and should never compete with content. Although the Clock app has a tabbed layout, large titles are unnecessary because each tab has a distinct, recognizable layout.

### Navigation Bar Controls
**Avoid crowding a navigation bar with too many controls.** In general, a navigation bar should contain no more than the view’s current title, a back button, and one control that manages the view’s contents. If you use a segmented control in the navigation bar, the bar shouldn’t include a title or any controls other than the segmented control.

**Use the standard back button.** People know that the standard back button lets them retrace steps through a hierarchy of information. However, if you implement a custom back button, make sure it still looks like a back button, behaves intuitively, matches the rest of your interface, and is consistently implemented throughout your app. If you replace the system-provided back button chevron with a custom image, supply a custom mask image too. iOS uses this mask to animate the button title during transitions.

**Don’t include multisegment breadcrumb paths.** The back button always performs a single action—returning to the previous screen. If you think people might get lost without the full path to the current screen, consider flattening your app’s hierarchy.

**Give text-titled buttons enough room.** If your navigation bar includes multiple text buttons, the text of those buttons may appear to run together, making the buttons indistinguishable. Add separation by inserting a fixed space item between the buttons.

**Consider using a segmented control in a navigation bar to flatten your app's information hierarchy.** If you use a segmented control in a navigation bar, do so only at the top level of your hierarchy and be sure to choose accurate back-button titles at lower levels.

## Search Bars
A search bar allows people to search through a large collection of values by typing text into a field. A search bar can be displayed alone, or in a navigation bar or content view. When displayed in a navigation bar, a search bar can be pinned to the navigation bar so it's always accessible, or it can be collapsed until the user swipes down to reveal it.

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/SearchBar_Prominent_2x.png)

**Use a search bar instead of a text field to implement search.** A text field doesn’t have the standard search bar appearance that people expect.

**Enable the Clear button.** Most search bars include a Clear button that erases the contents of the field.

**Enable the Cancel button when appropriate.** Most dedicated search bars include a Cancel button that immediately terminates the search.

**Clear button Preview**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/search_Clear_2x.png)
 
**Cancel button Preview**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/search_Cancel_2x.png)

**If necessary, provide hints and context in a search bar.** A search bar's field can contain placeholder text—like “Search Clothing, Shoes and Accessories” or simply “Search”—as a reminder of the context being searched. A succinct, one-line prompt with appropriate punctuation can also appear directly above a search bar to provide guidance. Stocks uses a prompt to let people know they can enter a company name or stock symbol.

 
**Placeholder text**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/search_Placeholder_2x.png)
 
**Introductory text**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/sentenceSearch_bar_2x.png)

**Consider providing helpful shortcuts and other content below a search bar.** Use the area under a search bar to help people get to content faster. Safari, for example, shows your bookmarks as soon as you tap the search field. Select one to go right to it without entering any search terms. Stocks shows a list of results as you type into the search field. Tap one at any time without typing any more characters.

### Scope Bars
A scope bar can be added to a search bar to let people refine the scope of a search.

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/ScopeBar_2x.png)

**Favor improving search results over including a scope bar.** A scope bar can be useful when there are clearly defined categories in which to search. However, it’s best to improve search results so scoping isn’t necessary.

## Status Bars
The status bar appears along the upper edge of the screen and displays useful information about the device’s current state, like the time, cellular carrier, network status, and battery level. The actual information shown in the status bar varies depending on the device and system configuration.

**Use the system-provided status bar.** People expect the status bar to be consistent systemwide. Don’t replace it with a custom status bar.

 
**Light status bar**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/StatusBar_Light_2x.png)
 
**Dark status bar**

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/StatusBar_Dark_2x.png)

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

![](https://developer.apple.com/design/human-interface-guidelines/ios/images/ToolBar_Bottom_2x.png)
