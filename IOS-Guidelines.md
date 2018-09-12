# iOS Human Interface Guidelines
-------------------------------------------------------------

## Visual Design

### Adaptivity and layout

### Animation

### Branding

### Color

### Terminology

### Typography
-------------------------------------------------------------

## Icons and Images

### Image size and resolution

### App Icon

### Custom Icons

### Launch Screen

### System Icons
-------------------------------------------------------------

## Bars

### Navigation Bars

### Search Bars

### Status Bars

### Tab Bars

### Tool Bars
-------------------------------------------------------------

## Views

### Action Sheets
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

### Collections

### Images Views

### Maps

### Pages

### Popovers

### Scroll Views

### Split Views
- A split view manages the presentation of two side-by-side panes of content, with persistent content in the primary pane and related information in the secondary pane.
- They can contain any variety of elements, including navigation bars, toolbars, tab bars, tables, collections, images, maps, and custom views
- Choose a split-view layout that works well with your content. By default, a split view devotes a third of the screen to the primary pane and two-thirds to the secondary pane. The screen can also be split into halves. Choose an appropriate split based on your content, and make sure the panes don’t look unbalanced.
- In general, restrict navigation to one side of a split view. 
- Provide multiple ways to access a hidden primary pane. On layouts where the primary pane may be offscreen, be sure to provide a button—typically in a navigation bar—to reveal the pane.

### Tables

### Text Views

### Web Views
-------------------------------------------------------------

## Controls

### Buttons

### Edit Menus

### Labels

### Page Controls

### Pickers

### Progress indicator

### Refresh Content Controls

### Segmented Controls

### Sliders

### Steppers

### Switches

### Text Fields

