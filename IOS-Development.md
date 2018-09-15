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
 