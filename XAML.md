# What is XAML?
XAML is a declarative markup language. As applied to the .NET Framework programming model, XAML simplifies creating a UI for a .NET Framework application. You can create visible UI elements in the declarative XAML markup, and then separate the UI definition from the run-time logic by using code-behind files, joined to the markup through partial class definitions. XAML directly represents the instantiation of objects in a specific set of backing types defined in assemblies. This is unlike most other markup languages, which are typically an interpreted language without such a direct tie to a backing type system. XAML enables a workflow where separate parties can work on the UI and the logic of an application, using potentially different tools.

When represented as text, XAML files are XML files that generally have the .xaml extension. The files can be encoded by any XML encoding, but encoding as UTF-8 is typical.

The following example shows how you might create a button as part of a UI. This example is just intended to give you a flavor of how XAML represents common UI programming metaphors (it is not a complete sample).

XAML

`<StackPanel>`
  `<Button Content="Click Me"/>`
`</StackPanel>`

Why use XAML?

> XAML stands for eXtensible Application Markup Language (XAML), and it is a language created by Microsoft specifically to create user interface definitions. 


Xamarin.Forms XAML vs. MS XAML

> Xamarin.Forms XAML is based on the Microsoft 2009 XAML specification; however, this only defines the syntax of the language. Just like WPF, Silverlight, UWP, and Windows Workflow - all of which use XAML, the things you declare in the XAML will change. This means that the layout panels and controls are unique to Xamarin.Forms. 

XAML Compilation in Xamarin.Forms

> XAML can be optionally compiled directly into intermediate language (IL) with the XAML compiler (XAMLC). XAML compilation is disabled by default to ensure backwards compatibility. It can be enabled at both the assembly and class level by adding the XamlCompilation attribute.

XAML compilation offers a number of a benefits:
* It performs compile-time checking of XAML, notifying the user of any errors.
* It removes some of the load and instantiation time for XAML elements.
* It helps to reduce the file size of the final assembly by no longer including .xaml files.


What is the XAML Standard?

> In May 2017, Microsoft announced the XAML Standard initiative. This is a standards-based effort to unify the XAML dialects across all the XAML-based technologies including UWP and Xamarin.Forms.

> XAML Standard is a specification that defines a common vocabulary which all the platforms will use. This includes a standard set of controls and XAML features which you will be able to leverage across all of the platforms which support the standard. This will allow you to write a XAML version of a UI page and have it be shared across UWP and Xamarin.Forms. For example, you could define a Settings.xaml page, where you have some text, toggle switches and some buttons. You'd only need to design and create one XAML file to describe this UI and it could be used everywhere.

> It's important to understand that this is just a specification which the frameworks will conform to; you can continue to use the same UI controls you have always used in both frameworks even after the standard is implemented.

> The XAML Standard v1 draft spec is being defined as open source and is expected to be finalized by the end of 2017. Until it is completed and implemented by each platform, you will need to use the specific controls defined by Xamarin.Forms.

Properties and types in XAML

> Xamarin.Forms allows you to create your UI using a common, shared set of classes which then generate the specific native UI on each platform. 

### Anatomy of a XAML File
* App.xaml - the XAML file
* App.xaml.cs - a C# code-behind file associated with the XAML file.

Event handling in XAML

> Once your XAML UI is defined, you will add code to respond to user interactions. Xamarin.Forms notifies you of user input through standard .NET events.

> There are two fundamental ways that code and XAML interact. 
> * An object defined in XAML can fire an event that is handled in the code-behind file.
> * The code-behind file can access an object defined in XAML using the name assigned to it with the x:Name attribute. 

XAML Tags

You can label a tag where all of the properties are inline such as:

`<Label Text="Hello, XAML!"` <br>
       `VerticalOptions="Center"` <br>
       `FontAttributes="Bold"` <br>
      `FontSize="Large" />` <br>
However, this makes the properties only applicable in one spot of you code and would need repetition for any other labels you would want to match this. This is why markup extensions are used in XAML when we want tags to use like properties. 

Markup extensions

XAML Markup Extensions is a way to set properties that can be indirectly referenced from other sources. They are useful for sharing objects, referencing variables and most of all, data binding.

> Much of your XAML definition will be known at compile time; we often know where elements should be positioned and what colors and fonts will be used, and we either set literal values onto the properties, or we let the platform make those decisions for us. However, sometimes we want to set a property value to something that cannot be determined at compile time; a value that can only be known when the program is running. In these cases, we need to use an object that can provide a value to XAML at runtime. Microsoft has defined the Markup Extension for that purpose.




Platform-specific values in XAML

> You will often need to fine-tune your UI for each platform. The Device.OS property lets you select a unique value for each platform. The OnPlatform class is part of the Xamarin.Forms infrastructure. It lets you specify values to be used on iOS, Android, and Windows; it then automatically selects the correct value at runtime based on the executing platform.

#MVVM
The Model-View-ViewModel (MVVM) pattern was invented with XAML in mind. The pattern creates a separation between three software layers —  the View; the Model; and the ViewModel. The View and the ViewModel are usually connected through data bindings defined in the XAML file. The BindingContext for the View is usually an instance of the ViewModel.


Reusing XAML views

> If you ever find yourself copying-pasting XAML, you might want to consider packaging your XAML and the associated code-behind into a unit that you can reuse on other pages or other applications.

> Here we will look at a built-in control, the ContentView to achieve this. A ContentView is a reusable XAML block, which can then be included on one or more screens. It is similar to a UserControl in the Windows world, or a Fragment in Android. ContentView works very much like ContentPage – it consists of a XAML markup file which describes the UI fragment you are building, and an associated code-behind file where you can interact with that UI. The difference is this isn't a complete page – it's just a part of the page. You can include custom properties and events in the ContentView to allow the consumer of the view to customize the information or receive updates in the form of events.

By default, the object instance that is created in an object graph by processing a XAML object element does not possess a unique identifier or object reference. In contrast, if you call a constructor in code, you almost always use the constructor result to set a variable to the constructed instance, so that you can reference the instance later in your code.

### How to create a label

In the solution, explorer navigate to the MainPage.xaml and add the following code

```XAML
<?xml version="1.0" encoding="utf-8"?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="LabelTutorial.MainPage"
             x:Name="testName'>
   <StackLayout Margin="20,35,20,20">
        <Label Text="Welcome to Xamarin.Forms!"
               HorizontalOptions="Center" />
   </StackLayout>
</ContentPage>

```
Here you are able to change the output manually by changing the label Text field otherwise you can use the Name field to change the text programmatically.

### Markup Extensions<br>
# The ConstraintExpression Markup Extension
Markup extensions can have properties, but they are not set like XML attributes. In a markup extension, property settings are separated by commas, and no quotation marks appear within the curly braces.

This can be illustrated with the Xamarin.Forms markup extension named ConstraintExpression, which is used with the RelativeLayout class. You can specify the location or size of a child view as a constant, or relative to a parent or other named view. The syntax of the ConstraintExpression allows you set the position or size of a view using a Factor times a property of another view, plus a Constant. Anything more complex than that requires code.

XAML markup extensions constitute an important feature in XAML that allow properties to be set to objects or values that are referenced indirectly from other sources. XAML markup extensions are particularly important for sharing objects, and referencing constants used throughout an application, but they find their greatest utility in data bindings.

Markup extensions are dynamic placeholders for attribute values in XAML. They resolve the value of a property at runtime. Markup extensions are surrounded by curly braces (Example: Background="{StaticResource NormalBackgroundBrush}"). WPF has some built-in markup extensions, but you can write your own, by deriving from MarkupExtension. These are the built-in markup extensions:

* **Binding**<br>
 To bind the values of two properties together.
* **StaticResource**<br>
One time lookup of a resource entry
* **DynamicResource**<br>
 Auto updating lookup of a resource entry
* **TemplateBinding**<br>
 To bind a property of a control template to a dependency property of the control
* **x:Static**<br>
 Resolve the value of a static property.
* **x:Null**<br>
 Return null
* **x:Type**<br>
 Supplies the CLR Type object that is the underlying type for a specified XAML type.
* **x:Array**<br>
 Provides support for XAML to accept arrays of objects.
* **ContraintExpression**<br>
 Allows user to set the position or size of a view using a `Factor` time a property of another view, plus a `Constant`

The first identifier within a pair of curly braces is the name of the extension. These XAML markup extensions are not extensions of XML. XAML is entirely legal XML. They’re called “extensions” because they are backed by code in classes that implement IMarkupExtension. You can write your own custom markup extensions. If one of these properties needs to be changed, you might prefer to make the change just once rather than three times. If this were code, you’d likely be using constants and static read-only objects to help keep such values consistent and easy to modify.
In XAML, one popular solution is to store such values or objects in a resource dictionary. The VisualElement class defines a property named Resources of type ResourceDictionary, which is a dictionary with keys of type string and values of type object. You can put objects into this dictionary and then reference them from markup, all in XAML. All preciding identifiers are named parameters in the form of Property=Value. The following example shows a label whose Content is bound to the Text of the textbox. When you type a text into the text box, the text property changes and the binding markup extension automatically updates the content of the label.
## Advantages of XAML:
* XAML is often more succinct and readable than equivalent code.
* The parent-child hierarchy inherent in XML allows XAML to mimic with greater visual clarity the parent-child hierarchy of user-interface objects.
* XAML can be easily hand-written by programmers, but also lends itself to be toolable and generated by visual design tools.

## Disadvantages of XAML:
XAML cannot contain code. All event handlers must be defined in a code file.<br>
XAML cannot contain loops for repetitive processing. (However, several Xamarin.Forms visual objects—most notably ListView —can generate multiple children based on the objects in its ItemsSource collection.)<br>
XAML cannot contain conditional processing (However, a data-binding can reference a code-based binding converter that effectively allows some conditional processing.)<br>
XAML generally cannot instantiate classes that do not define a parameterless constructor. (However, there is sometimes a way around this restriction.)<br>
XAML generally cannot call methods. (Again, this restriction can sometimes be overcome.)<br>
 
`<TextBox x:Name="textBox"/>`<br>
`<Label Content="{Binding Text, ElementName=textBox}"/>`

For some objects you can declare new values using inner text that's used as initialization values for construction. In XAML, this technique and syntax is called initialization text. Conceptually, initialization text is similar to calling a constructor that has parameters. Initialization text is useful for setting initial values of certain structures.

You can set properties on objects that you declared by using object element syntax. There are multiple ways to set properties in XAML:

By using attribute syntax.
By using property element syntax.
By using element syntax where the content (inner text or child elements) is setting the XAML content property of an object.
By using a collection syntax (which is usually the implicit collection syntax).

Setting an attribute value is the typical means by which you set a property value in a markup language, for example in XML or HTML. Setting XAML attributes is similar to how you set attribute values in XML. The attribute name is specified at any point within the tags following the element name, separated from element name by at least one whitespace. The attribute name is followed by an equals sign. The attribute value is contained within a pair of quotes. The quotes can be either double quotes or single quotes so long as they match and enclose the value. The attribute value itself must be expressible as a string. The string often contains numerals, but to XAML, all attribute values are string values until the XAML parser gets involved and does some basic value conversion.
<Rectangle Name="rectangle1" Width="100" Height="100" Fill="Blue" />

## x:Static Markup Extension
Despite the similarities of their names, x:Static and StaticResource are very different. StaticResource returns an object from a resource dictionary while x:Static accesses one of the following:

* a public static field
* a public static property
* a public constant field
* an enumeration member

The StaticResource markup extension is supported by XAML implementations that define a resource dictionary, while x:Static is an intrinsic part of XAML, as the x prefix reveals.

Exampale
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="{x:Static LayoutOptions.Start}"
       HorizontalTextAlignment="{x:Static TextAlignment.Center}"
       TextColor="{x:Static Color.Aqua}" />
```
## Shared Resources
In XAML, sometimes we want certain objects to have to same property settings without having to rewrite the value over and over again. For example, if we have 5 buttons on the page and want to test out different colors for the buttons, if you assign a color to each, in order to change the color you would have to go back to each and rewrite the color 5 times.

Instead of this, use shared resources like the example below where we define the color red and the key to access this color is _textColor_.
```XAML
<ContentPage.Resources>
    <ResourceDictionary>
        <Color x:Key="textColor">Red</Color>
    </ResourceDictionary>
</ContentPage.Resources>
```
Now we can use the key with each button and if we want to change the color, it only needs changing in the key above!
```XAML
<Button Text="First button!"
      TextColor="{StaticResource textColor}"/>
<Button Text="Second button!"
      TextColor="{StaticResource textColor}"/>
<Button Text="Third button!"
      TextColor="{StaticResource textColor}"/>
<Button Text="Fourth button!"
      TextColor="{StaticResource textColor}"/>
<Button Text="Fifth button!"
      TextColor="{StaticResource textColor}"/>
```


## Property Elements

Properties of classes are typically set as XML attributes as in the following example:

```XAML
<Label Text="Hello World!"
       VerticalOptions="Center"
       FontAttributes="Bold"
       FontSize="Large"
       TextColor="Blue" />
```

There is also another way that you can set a property in XAML by using the property-element syntax:

```XAML
<Label>
    <Label.Text>
        Hello World!
    </Label.Text>
    <Label.FontAttributes>
        Bold
    </Label.FontAttributes>
    <Label.FontSize>
        Large
    </Label.FontSize>
    <Label.TextColor>
        Blue
    </Label.TextColor>
    <Label.VerticalOptions>
        Center
    </Label.VerticalOptions>
</Label>
```
The Grid has two properties RowDefinitions and ColumnDefinitions. These two properties are of type RowDefineCollection and ColumnDefineCollection, which are collections of RowDefine and ColmunDefinition objects. You need to use property element syntax to set these collections
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="XamlSamples.GridDemoPage"
             Title="Grid Demo Page">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
            <RowDefinition Height="100" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="100" />
        </Grid.ColumnDefinitions>
        ...
    </Grid>
</ContentPage>
```
## Content Properties
In the previous examples, the ```StackLayout```, ```Grid```, and ```AbsoluteLayout``` objects are set to the ```Content``` property of the ```ContentPage```, and the children of these layouts are actually items in the ```Children``` collection. Yet these ```Content``` and ```Children``` properties are nowhere in the XAML file.

You can certainly include the ```Content``` and ```Children``` properties as property elements, such as in the **XamlPlusCode** sample:
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="XamlSamples.XamlPlusCodePage"
             Title="XAML + Code Page">
    <ContentPage.Content>
        <StackLayout>
            <StackLayout.Children>
                <Slider VerticalOptions="CenterAndExpand"
                        ValueChanged="OnSliderValueChanged" />

                <Label x:Name="valueLabel"
                       Text="A simple Label"
                       FontSize="Large"
                       HorizontalOptions="Center"
                       VerticalOptions="CenterAndExpand" />

                <Button Text="Click Me!"
                      HorizontalOptions="Center"
                      VerticalOptions="CenterAndExpand"
                      Clicked="OnButtonClicked" />
            </StackLayout.Children>
        </StackLayout>
    </ContentPage.Content>
</ContentPage>
```
The real question is: Why are these property elements _not_ required in the XAML file?

Elements defined in Xamarin.Forms for use in XAML are allowed to have one property flagged in the ```ContentProperty``` attribute on the class. If you look up the ```ContentPage``` class in the online Xamarin.Forms documentation, you’ll see this attribute:
```C#
[Xamarin.Forms.ContentProperty("Content")]
public class ContentPage : TemplatedPage
```
This means that the ```Content``` property-element tags are not required. Any XML content that appears between the start and end ```ContentPage``` tags is assumed to be assigned to the ```Content``` property.

```StackLayout```, ```Grid```, ```AbsoluteLayout```, and ```RelativeLayout``` all derive from ```Layout<View>```, and if you look up ```Layout<T>``` in the Xamarin.Forms documentation, you’ll see another ```ContentProperty``` attribute:
```C#
[Xamarin.Forms.ContentProperty("Children")]
public abstract class Layout<T> : Layout ...
```
That allows content of the layout to be automatically added to the ```Children``` collection without explicit ```Children``` property-element tags.

Other classes also have ```ContentProperty``` attribute definitions. For example, the content property of ```Label``` is ```Text```. Check the API documentation for others.

# Property Elements
In XAML, properties of classes are normally set as XML attributes:
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="Center"
       FontAttributes="Bold"
       FontSize="Large"
       TextColor="Aqua" />
```

However, there is an alternative way to set a property in XAML. To try this alternative with TextColor, first delete the existing TextColor setting:
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="Center"
       FontAttributes="Bold"
       FontSize="Large" />
```

Open up the empty-element Label tag by separating it into start and end tags:
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="Center"
       FontAttributes="Bold"
       FontSize="Large">

</Label>
```

Within these tags, add start and end tags that consist of the class name and a property name separated by a period:
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="Center"
       FontAttributes="Bold"
       FontSize="Large">
    <Label.TextColor>

    </Label.TextColor>
</Label>
```

Set the property value as content of these new tags, like this:
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="Center"
       FontAttributes="Bold"
       FontSize="Large">
    <Label.TextColor>
        Aqua
    </Label.TextColor>
</Label>
```

These two ways to specify the TextColor property are functionally equivalent, but don't use the two ways for the same property because that would effectively be setting the property twice, and might be ambiguous.

With this new syntax, some handy terminology can be introduced:
* Label is an object element. It is a Xamarin.Forms object expressed as an XML element.
* Text, VerticalOptions, FontAttributes and FontSize are property attributes. They are Xamarin.Forms properties expressed as XML attributes.
* In that final snippet, TextColor has become a property element. It is a Xamarin.Forms property but it is now an XML element.

The definition of property elements might at first seem to be a violation of XML syntax, but it’s not. The period has no special meaning in XML. To an XML decoder, Label.TextColor is simply a normal child element.

In XAML, however, this syntax is very special. One of the rules for property elements is that nothing else can appear in the Label.TextColor tag. The value of the property is always defined as content between the property-element start and end tags.

You can use property-element syntax on more than one property:
```XAML
<Label Text="Hello, XAML!"
       VerticalOptions="Center">
    <Label.FontAttributes>
        Bold
    </Label.FontAttributes>
    <Label.FontSize>
        Large
    </Label.FontSize>
    <Label.TextColor>
        Aqua
    </Label.TextColor>
</Label>
```

Or you can use property-element syntax for all the properties:
```XAML
<Label>
    <Label.Text>
        Hello, XAML!
    </Label.Text>
    <Label.FontAttributes>
        Bold
    </Label.FontAttributes>
    <Label.FontSize>
        Large
    </Label.FontSize>
    <Label.TextColor>
        Aqua
    </Label.TextColor>
    <Label.VerticalOptions>
        Center
    </Label.VerticalOptions>
</Label>
```

At first, property-element syntax might seem like an unnecessary long-winded replacement for something comparatively quite simple, and in these examples that is certainly the case.

However, property-element syntax becomes essential when the value of a property is too complex to be expressed as a simple string. Within the property-element tags you can instantiate another object and set its properties. For example, you can explicitly set a property such as VerticalOptions to a LayoutOptions value with property settings:
```XAML
<Label>
    ...
    <Label.VerticalOptions>
        <LayoutOptions Alignment="Center" />
    </Label.VerticalOptions>
</Label>
```

Another example: The Grid has two properties named RowDefinitions and ColumnDefinitions. These two properties are of type RowDefinitionCollection and ColumnDefinitionCollection, which are collections of RowDefinition and ColumnDefinition objects. You need to use property element syntax to set these collections.

Here’s the beginning of the XAML file for a GridDemoPage class, showing the property element tags for the RowDefinitions and ColumnDefinitions collections:
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="XamlSamples.GridDemoPage"
             Title="Grid Demo Page">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
            <RowDefinition Height="100" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="100" />
        </Grid.ColumnDefinitions>
        ...
    </Grid>
</ContentPage>
```
Notice the abbreviated syntax for defining auto-sized cells, cells of pixel widths and heights, and star settings.

# Attached Properties
You've just seen that the Grid requires property elements for the RowDefinitions and ColumnDefinitions collections to define the rows and columns. However, there must also be some way for the programmer to indicate the row and column where each child of the Grid resides.

Within the tag for each child of the Grid you specify the row and column of that child using the following attributes:

Grid.Row
Grid.Column
The default values of these attributes are 0. You can also indicate if a child spans more than one row or column with these attributes:

Grid.RowSpan
Grid.ColumnSpan
These two attributes have default values of 1.

Here’s the complete GridDemoPage.xaml file:
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="XamlSamples.GridDemoPage"
             Title="Grid Demo Page">

    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
            <RowDefinition Height="100" />
        </Grid.RowDefinitions>

        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="100" />
        </Grid.ColumnDefinitions>

        <Label Text="Autosized cell"
               Grid.Row="0" Grid.Column="0"
               TextColor="White"
               BackgroundColor="Blue" />

        <BoxView Color="Silver"
                 HeightRequest="0"
                 Grid.Row="0" Grid.Column="1" />

        <BoxView Color="Teal"
                 Grid.Row="1" Grid.Column="0" />

        <Label Text="Leftover space"
               Grid.Row="1" Grid.Column="1"
               TextColor="Purple"
               BackgroundColor="Aqua"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />

        <Label Text="Span two rows (or more if you want)"
               Grid.Row="0" Grid.Column="2" Grid.RowSpan="2"
               TextColor="Yellow"
               BackgroundColor="Blue"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />

        <Label Text="Span two columns"
               Grid.Row="2" Grid.Column="0" Grid.ColumnSpan="2"
               TextColor="Blue"
               BackgroundColor="Yellow"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />

        <Label Text="Fixed 100x100"
               Grid.Row="2" Grid.Column="2"
               TextColor="Aqua"
               BackgroundColor="Red"
               HorizontalTextAlignment="Center"
               VerticalTextAlignment="Center" />

    </Grid>
</ContentPage>

The Grid.Row and Grid.Column settings of 0 are not required but are generally included for purposes of clarity.

Here’s what it looks like:
![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/essential-xaml-syntax-images/griddemo.png)
## Data Binding
Data binding links the properties of two objects so that a change in one causes a change in the other.  While this can be done all in code, XAML conveniently has shortcuts to facilitate efficiency! Data binding is perhaps XAML's most important extension. 
 There's a 'source' and a target when discussing data binding. Within the code, the BindingContext prop of the TARGET object has to be set to the source object. Then SetBinding method is called on the target object to bind a prop of the SOURCE object. It becomes a sort of two-way road. Because the target prop needs to be a bindable property for any of this to happen, it must DERIVE from BindableObject. There's a list of bindable properties. The extensive list of the Bindable object's properties and methods can be found here: https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.bindableproperty?view=xamarin-forms

Similar changes are also required in markup, except that the binding markup extension takes the place of the SetBinding call and the Binding class.

Bindings most commonly used to connect the visuals of a program with the underlying data model. 

## Binding Modes:
 
Binding Modes allow your binding behavior to differ depending on the need and situation. This is configured using the `Mode` property and selecting a `BindingMode` enumeration. The `BindingMode` enumeration options are:
* Default: Uses the default binding mode. Generally, OneWay.
* OneWay: The values are transferred only from the binding source to the binding target.
* OneWayToSource: The values are transferred only from the target to the source.
* TwoWay: Values are transferred both ways, so that a change in source or target updates the other.
* OneTime: Only binds when the Binding Context changes. Values are not monitored for changes.

For more information, see [BindingMode Enum Documentation](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.bindingmode?view=xamarin-forms#Xamarin_Forms_BindingMode_Default)

### StringFormat
In Xamarin.Forms, bindings do not perform any implicit type conversions, and if you need to display a non-string object as a string you must provide a type converter or use StringFormat. That’s potentially a problem, because .NET formatting specifications involve curly braces, which are also used to delimit markup extensions. This creates a risk of confusing the XAML parser. To avoid that, put the entire formatting string in single quotation marks:
```XAML
   Text="{Binding Value, StringFormat='The angle is {0:F0} degrees'}"
```

## Data Binding Example
The following code uses data binding to change values in two fields using the value provided in another. The referenced variable is x:name. You may notice that one label has a name for the reference, and the other doesn't. This is because the Name field isn't required.
```XAML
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

## Data-Binding Example #2 - DateTime
In simple examples of MVVM (such as those shown here), often there is no Model at all, and the pattern involves just a View and ViewModel linked with data bindings.

Here’s a ViewModel for a clock with just a single property named DateTime, which updates that DateTime property every second:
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
A clock based on this ViewModel can be as simple as this:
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
Notice how the ClockViewModel is set to the BindingContext of the Label using property element tags. Alternatively, you can instantiate the ClockViewModel in a Resources collection and set it to the BindingContext via a StaticResource markup extension. Or, the code-behind file can instantiate the ViewModel.

# Bindings And Collections

Listview illustrates the power of XAML.

ListView defines an ItemsSource property of type IEnumerable, and it displays the items in that collection. These items can be objects of any type. By default, ListView uses the ToString method of each item to display that item. Sometimes this is just what you want, but in many cases, ToString returns only the fully-qualified class name of the object.

However, the items in the ListView collection can be displayed any way you want through the use of a template, which involves a class that derives from Cell.

Very often, you’ll want to create a custom cell for these items using the ViewCell class. This process is somewhat messy in code, but in XAML it becomes very straightforward.

Included in the XamlSamples project is a class called NamedColor. Each NamedColor object has Name and FriendlyName properties of type string, and a Color property of type Color. In addition, NamedColor has 141 static read-only fields of type Color corresponding to the colors defined in the Xamarin.Forms Color class. A static constructor creates an IEnumerable<NamedColor> collection that contains NamedColor objects corresponding to these static fields, and assigns it to its public static All property.

## XAML Examples
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:XamlSamples;assembly=XamlSamples"
             x:Class="XamlSamples.ListViewDemoPage"
             Title="ListView Demo Page">

    <ListView ItemsSource="{x:Static local:NamedColor.All}" />

</ContentPage>
```

In a typical Implementation, the  ViewModel implements the INotifyPropertyChanged Interface which means the class fires a PropertyChanged method event whenever one of its properties changes. The data binding mechanism in Xamarin.Forms attach a handler to this PropertyChanged event so it can be notified when a property changes on the target this is similar to the observer pattern.

Here is an example of the View model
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



## Commanding with ViewModels
In many cases, the MVVM pattern is restricted to the manipulation of data items: User-interface objects in the View parallel data objects in the ViewModel. Sometimes a user may need to use a button that will call several actions, instead of just one action being called. The commands allows you to make a method that will be called regardless of it being a button, text, search bar, etc, and will allow you to make methods that can disable a button when it's not needed.

The ViewModel can define properties of type ICommand. You can then bind these properties to the Command property of each Button or other element, or perhaps a custom view that implements this interface. You can optionally set the CommandParameter property to identify individual Button objects (or other elements) that are bound to this ViewModel property. Internally, the Button calls the Execute method whenever the user taps the Button, passing to the Execute method its CommandParameter.

The CanExecute method and CanExecuteChanged event are used for cases where a Button tap might be currently invalid, in which case the Button should disable itself. The Button calls CanExecute when the Command property is first set and whenever the CanExecuteChanged event is fired. If CanExecute returns false, the Button disables itself and doesn’t generate Execute calls.

For help with adding commanding to your ViewModels, Xamarin.Forms defines two classes that implement ICommand: Command and Command<T> where T is the type of the arguments to Execute and CanExecute. These two classes define several constructors plus a ChangeCanExecute method that the ViewModel can call to force the Command object to fire the CanExecuteChanged event.

## Benefits of MVVM
The benefits of using the MVVM pattern are as follows:

   * If there's an existing model implementation that encapsulates existing business logic, it can be difficult or risky to change it. In this scenario, the view model acts as an adapter for the model classes and enables you to avoid making any major changes to the model code.

   * Developers can create unit tests for the view model and the model, without using the view. The unit tests for the view model can exercise exactly the same functionality as used by the view.

   * The app UI can be redesigned without touching the code, provided that the view is implemented entirely in XAML. Therefore, a new version of the view should work with the existing view model.

   * Designers and developers can work independently and concurrently on their components during the development process. Designers can focus on the view, while developers can work on the view model and model components.


The key to using MVVM effectively lies in understanding how to factor app code into the correct classes, and in understanding how the classes interact. The following sections discuss the responsibilities of each of the classes in the MVVM pattern.

## Invoking Asynchronous Methods
You can also invoke asynchronous methods through Commands. This can be done by using async and await keywords when you specify the Execute method:

## A Simple ViewModel
As an introduction to ViewModels, let’s first look at a program without one. Earlier you saw how to define a new XML namespace declaration to allow a XAML file to reference classes in other assemblies. Here’s a program that defines an XML namespace declaration for the System namespace:

```C#
xmlns:sys="clr-namespace:System;assembly=mscorlib"
```

The program can use x:Static to obtain the current date and time from the static DateTime.Now property and set that DateTime value to the BindingContext on a StackLayout:

```XAML
<StackLayout BindingContext="{x:Static sys:DateTime.Now}" …>
```
BindingContext is a very special property: When you set the BindingContext on an element, it is inherited by all the children of that element. This means that all the children of the StackLayout have this same BindingContext, and they can contain simple bindings to properties of that object.
In the One-Shot DateTime program, two of the children contain bindings to properties of that DateTime value, but two other children contain bindings that seem to be missing a binding path. This means that the DateTime value itself is used for the StringFormat:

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
The problem is that the date and time are set once when the page is first built, and never change:

![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/data-bindings-to-mvvm-images/oneshotdatetime-large.png#lightbox)
A XAML file can display a clock that always shows the current time, but it needs some code to help out. When thinking in terms of MVVM, the Model and ViewModel are classes written entirely in code. The View is often a XAML file that references properties defined in the ViewModel through data bindings.

A proper Model is ignorant of the ViewModel, and a proper ViewModel is ignorant of the View. However, often a programmer tailors the data types exposed by the ViewModel to the data types associated with particular user interfaces. For example, if a Model accesses a database that contains 8-bit character ASCII strings, the ViewModel would need to convert between those strings to Unicode strings to accommodate the exclusive use of Unicode in the user interface.

In simple examples of MVVM (such as those shown here), often there is no Model at all, and the pattern involves just a View and ViewModel linked with data bindings.
# [XAML Namespaces in Xamarin.Forms](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/namespaces)
--or what those xmlns: and x: mean.
## [Overview](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/namespaces#overview)
There are two XAML namespace declarations that are always within the root element of a XAML file. 
* The first defines the default namespace. Elements in the XAML file with no prefix refer to Xamarin.Forms classes, such as [ContentPage](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.contentpage).
> xmlns="http://xamarin.com/schemas/2014/forms"
* The second says to use the x prefix. XAML uses prefixes to declare non-default namespaces (the prefix is used when referencing types within the namespace). This line says elements defined within the XAML code with a prefix of x are elements and attributes intrinsic to XAML (specifically the 2009 XAML specification).
> xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"

Example declaration:
```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:sys="clr-namespace:System;assembly=mscorlib"
             x:Class="XamlSamples.OneShotDateTimePage"
             Title="One-Shot DateTime Page">

</ContentPage>
```

### x namespace attributes supported by Xamarin.Forms:
Construct - Description
* [x:Arguments](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/passing-arguments) -	Constructor arguments for a non-default constructor, or for a factory method object declaration.
* x:Class	 - Namespace and class name for a class defined in XAML. The class name must match the class name of the code-behind file. Can only appear in the root element of a XAML file.
* [x:DataType](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/data-binding/compiled-bindings) -	The type of the object that the XAML element (and its children) will bind to.
* [x:FactoryMethod](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/passing-arguments) -	A factory method that can be used to initialize an object.
* [x:FieldModifier](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/field-modifiers) -	Access level for generated fields for named XAML elements.
* x:Key -	Unique user-defined key for each resource in a ResourceDictionary. Typically used as the argument for the StaticResource markup extension.
* x:Name -	Runtime object name for the XAML element. Like declaring a variable in code.
* [x:TypeArguments](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/passing-arguments) -	Generic type arguments for the constructor of a generic type.
* [X:static](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/xaml-markup-extensions) - is an intrinsic part of XAML and accesses one of the following: 
   a public static field
   a public static property
   a public constant field
   an enumeration member.
It is different form a StaticResource returns an object from a resource dictionary 



> In addition to the namespace attributes listed above, Xamarin.Forms also includes markup extensions that can be consumed through the x namespace prefix. For more information, see [Consuming XAML Markup Extensions](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/markup-extensions/consuming).

In XAML, namespace declarations inherit from parent element to child element. A namespace defined in the root element of a XAML file will be inherited by all elements within that file.

## [Declaring Namespaces for Types](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/namespaces#declaring-namespaces-for-types)

Types can be referenced in XAML by declaring a XAML namespace with a prefix, with the namespace declaration specifying the Common Language Runtime (CLR) namespace name and optionally an assembly name. This is achieved by defining values for the following keywords within the namespace declaration:

* clr-namespace: or using: – the CLR namespace declared within the assembly that contains the types to expose as XAML elements. (Example: xmlns:sys="clr-namespace:System;assembly=mscorlib" above.) This keyword is required.
* assembly= – the assembly that contains the referenced CLR namespace. This value is the name of the assembly, without the file extension. The path to the assembly should be established as a reference in the project file that contains the XAML file that will reference the assembly. This keyword can be omitted if the clr-namespace value is within the same assembly as the application code that's referencing the types.
**: vs = vs ; **
> The character separating the clr-namespace/using token from its value is a colon; the character separating the assembly token from its value is an equal sign; the character to use between the two tokens is a semicolon.

## Defining a custom namespace schema
The sample application contains a library that exposes some simple controls, such as CircleButton:
```C#
using Xamarin.Forms;

namespace MyCompany.Controls
{
    public class CircleButton : Button
    {
        ...
    }
}
```
All the controls in the library reside in the MyCompany.Controls namespace. These controls can be exposed to a calling assembly through a custom namespace schema.

A custom namespace schema is defined with the XmlnsDefinitionAttribute class, which specifies the mapping between a XAML namespace and one or more CLR namespaces. The XmlnsDefinitionAttribute takes two arguments: the XAML namespace name, and the CLR namespace name. The XAML namespace name is stored in the XmlnsDefinitionAttribute.XmlNamespace property, and the CLR namespace name is stored in the XmlnsDefinitionAttribute.ClrNamespace property.

## Adding a swipe gesture recognizer
To make a View recognize a swipe gesture, create a SwipeGestureRecognizer instance, set the Direction property to a SwipeDirection enumeration value (Left, Right, Up, or Down), optionally set the Threshold property, handle the Swiped event, and add the new gesture recognizer to the GestureRecognizers collection on the view. The following code example shows a SwipeGestureRecognizer attached to a BoxView:

```XAML

<BoxView Color="Teal" ...>
    <BoxView.GestureRecognizers>
        <SwipeGestureRecognizer Direction="Left" Swiped="OnSwiped"/>
    </BoxView.GestureRecognizers>
</BoxView>
```

Here is the equivalent C# code:

```C#
var boxView = new BoxView { Color = Color.Teal, ... };
var leftSwipeGesture = new SwipeGestureRecognizer { Direction = SwipeDirection.Left };
leftSwipeGesture.Swiped += OnSwiped;

boxView.GestureRecognizers.Add(leftSwipeGesture);
```
The SwipeGestureRecognizer class also includes a Threshold property, that can be optionally set to a uint value that represents the minimum swipe distance that must be achieved for a swipe to be recognized, in device-independent units. The default value of this property is 100, meaning that any swipes that are less than 100 device-independent units will be ignored.


...SwipeView defines the following properties:

    LeftItems, of type SwipeItems, which represents the swipe items that can be invoked when the control is swiped from the left side.
    RightItems, of type SwipeItems, which represents the swipe items that can be invoked when the control is swiped from the right side.
    TopItems, of type SwipeItems, which represents the swipe items that can be invoked when the control is swiped from the top down.
    BottomItems, of type SwipeItems, which represents the swipe items that can be invoked when the control is swiped from the bottom up.

a SwipeGestureRecognizer for each swipe direction can be created to recognize swipes in every direction:
``` Xaml

<BoxView Color="Teal" ...>
    <BoxView.GestureRecognizers>
        <SwipeGestureRecognizer Direction="Left" Swiped="OnSwiped"/>
        <SwipeGestureRecognizer Direction="Right" Swiped="OnSwiped"/>
        <SwipeGestureRecognizer Direction="Up" Swiped="OnSwiped"/>
        <SwipeGestureRecognizer Direction="Down" Swiped="OnSwiped"/>
    </BoxView.GestureRecognizers>
</BoxView>
```
## Creating a swipe container
The SwipeContainer class, which is shown in the following code example, is a generalized swipe recognition class that be wrapped around a View to perform swipe gesture recognition:
### C#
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

The SwipeContainer class creates SwipeGestureRecognizer objects for all four swipe directions, and attaches Swipe event handlers. These event handlers invoke the Swipe event defined by the SwipeContainer.

The following XAML code example shows the SwipeContainer class wrapping a BoxView:
### XAML
``` XAML
<ContentPage ...>
<StackLayout>
<local:SwipeContainer Swipe="OnSwiped" ...>
<BoxView Color="Teal" ... />
</local:SwipeContainer>
</StackLayout>
</ContentPage>
```
## Adding
 a Pinch Gesture Recognizer
XAML supports the creation of a PinchGestureRecognizer to support calling actions when users pinch a UI element. This is commonly used to zoom in on images or content in a view. The XAML for a Pinch Gesture Recognizer is as follows:
```XAML
<ExampleImage Source="exImage.jpg">
  <Image.GestureRecognizers>
    <PinchGestureRecognizer PinchUpdated="OnExampleImagePinch" />
  </Image.GestureRecognizers>
</Image>
```
In this example, the ```PinchGestureRecognizer``` is attached to an Image Element, and the ```OnPinchUpdated``` function will be called when the user pinches the image.
For more information see: [https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/gestures/pinch](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/gestures/pinch)

## Adding a tap gesture recognizer
Tap Gestures indicate that a user briefly touches the screen and lifts their finger without a dragging motion. The `TapGestureRecognizer` allows certain elements to recognize when the user taps on them a set amount of times, and can then perform an action.

A gesture recognizer can be added to a control in Xaml using attached properties. The syntax to add a TapGestureRecognizer to an image is shown below (in this case defining a double tap event):

``` Xaml
<Image Source="tapped.jpg">
    <Image.GestureRecognizers>
        <TapGestureRecognizer
                Tapped="OnTapGestureRecognizerTapped"
                NumberOfTapsRequired="2" />
  </Image.GestureRecognizers>
</Image>
```
The `NumberOfTapsRequired` property defines how many taps the user needs to perform on the element before the action is called. These taps must be called within a certain period of time of each other, or they are seen as separate taps and the count is reset. The amount of time allowed between taps is not configurable.





# Previewer
The Preview button is displayed on the editor when you open a XAML page. Show or hide the Previewer by pressing the Preview or Split buttons in the bottom-left of any XAML document window

## XAML previewer options
The options along the top of the preview pane are:

* Android – show the Android version of the screen
* iOS – show the iOS version of the screen (Note: If you're using Visual Studio on Windows, you must be paired to 
  a Mac to use this mode)
* Device - Drop-down list of Android or iOS devices including resolution and screen size
* Portrait (icon) – uses portrait orientation for the preview
* Landscape (icon) – uses landscape orientation for the preview

### Field Modifiers with XAML

The `x:FieldModifier` namespace attribute sets the access level for fields in XAML elements. The options are:
* private – specifies that the generated field for the XAML element is accessible only within the body of the class in which it is declared.
* public – specifies that the generated field for the XAML element has no access restrictions.
* protected – specifies that the generated field for the XAML element is accessible within its class and by derived class instances.
* internal – specifies that the generated field for the XAML element is accessible only within types in the same assembly.
* notpublic – specifies that the generated field for the XAML element is accessible only within types in the same assembly.
 It is set to private by default.
The following demonstrates example code for setting the field modifier of XAML content.
```C#
<Label x:Name="privateLabel" />
<Label x:Name="internalLabel" x:FieldModifier="internal" />
<Label x:Name="publicLabel" x:FieldModifier="public" />
```


# XAML Controls
Views are user-interface objects such as labels, buttons, and sliders that are commonly known as controls or widgets in other graphical programming environments. The views supported by Xamarin.Forms all derive from the View class.

All of the views that are defined in Xamarin.Forms can be referenced from XAML files.

## BoxView
Displays a rectangle of a particular color.

```C#
<BoxView Color="Accent"
         WidthRequest="150"
         HeightRequest="150"
         HorizontalOptions="Center">
```
## Image
Displays a bitmap.

```C#
<Image Source="https://aka.ms/campus.jpg"
       Aspect="AspectFit"
       HorizontalOptions="Center" />
```

## Label
Displays one or more lines of text.

```C#
<Label Text="Hello, Xamarin.Forms!"
       FontSize="Large"
       FontAttributes="Italic"
       HorizontalTextAlignment="Center" />
```

## Map
Displays a map.

```C#
<maps:Map ItemsSource="{Binding Locations}" />
```

## WebView
Displays Web pages or HTML content.

```C#
<WebView Source="https://docs.microsoft.com/xamarin/"
         VerticalOptions="FillAndExpand" />
```

## Button
Displays text in a rectangular object.
```C#
<Button Text="Click Me!"
        Font="Large"
        BorderWidth="1"
        HorizontalOptions="Center"
        VerticalOptions="CenterAndExpand"
        Clicked="OnButtonClicked" />
```

## ImageButton
Displays an image in a rectangular object.
```C#
<ImageButton Source="XamarinLogo.png"
             HorizontalOptions="Center"
             VerticalOptions="CenterAndExpand"
             Clicked="OnImageButtonClicked" />
```

## RefreshView
Provides pull-to-refresh functionality for scrollable content.
```C#
<RefreshView IsRefreshing="{Binding IsRefreshing}"
             Command="{Binding RefreshCommand}" >
    <!-- Scrollable control goes here -->
</RefreshView>
```

## CarouselView
Displays a scrollable list of data items.

```C#
<CarouselView ItemsSource="{Binding Monkeys}">
              ItemTemplate="{StaticResource MonkeyTemplate}" />
```

## CollectionView
Displays a scrollable list of selectable data items, using different layout specifications.

```C#
<CollectionView ItemsSource="{Binding Monkeys}">
                ItemTemplate="{StaticResource MonkeyTemplate}"
    <CollectionView.ItemsLayout>
       <GridItemsLayout Orientation="Vertical"
                        Span="2" />
    </CollectionView.ItemsLayout>
</CollectionView/>
```
## Stepper
Allows the selection of a double value from an incremental range.
```C#
<Stepper Minimum="0"
         Maximum="10"
         Increment="0.1"
         HorizontalOptions="Center"
         VerticalOptions="CenterAndExpand" />
```
### Switch
Allows the selection of a boolean value.
```C#
<Switch IsToggled="false"
        HorizontalOptions="Center"
        VerticalOptions="CenterAndExpand" />
```
## DatePicker
Allows the selection of a date.
```C#
<DatePicker Format="D"
            VerticalOptions="CenterAndExpand" />
```
## TimePicker
Allows the selection of a time
``` C#
<TimePicker Format="T"
            VerticalOptions="CenterAndExpand" />
```
## Entry
Allows a single line of text to be entered and edited.
``` C#
<Entry Keyboard="Email"
       Placeholder="Enter email address"
       VerticalOptions="CenterAndExpand" />
```
## Editor
Allows multiple lines of text to be entered and edited.
``` C#
<Editor VerticalOptions="FillAndExpand" />
```