# Data Flow
Primordial.ly Character Generator uses Avalonia's "MVVM" paradigm (Model, View, View Model) to manage and render it's data.  In this page, the examples will be about and "Example"

### View
The view is represented by a pair of files, ExampleView.xaml, and ExampleView.xaml.cs.  The important parts of these examples is outlines below

##### ExampleView.xaml
```xaml
<UserControl
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:Primordially.Examples.View"
    x:Class="Primordially.Examples.Views.ExampleView">
  <Design.DataContext>
    <local:ExampeViewModel />
  </Design.DataContext>
  <StackPanel>
    <TextBlock Text="{Binding MyText}" />
    <ScrollViewer Content="{Binding SomeOtherThing}" />
  </StackPanel>
</UserControl>
```
##### ExampleView.xaml.cs
```csharp
namespace Primordially.Examples.Views
{
    [ViewFor(typeof(ExampleViewModel))]
    public class ExampleView : PluginViewBase
    {
        public PathfinderClassControl()
        {
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);
        }
    }
}
```

#### x:Class
This attribute, in the xaml file, tells the Avalonia UI system that this xaml file is backed by the xaml.cs file, because that's where the class "Primordially.Examples.Views.ExampleView" is defined.

#### Design.DataContext
This attached property is optional. It defines a value for the data context so that when you are previewing the changes inside Visual Studio, the DataContext has interesting values rather than just being all null, so that you can see what modifications to the view will look like.  This is going to call the default constructor for ExampleViewModel, so make sure it has useful values.

#### {Binding MyText}
This is a standard [Avalonia Data Binding](https://avaloniaui.net/docs/binding/bindings).  Because we are using MVVM, the DataContext will usually be pointing to an ExampleViewModel, so this will look for the "MyText" property on the [View Model](#View-Model)

#### Content="{Binding SomeOtherThing}"
Because this is binding the Content, and the type is a View Model, see (ViewModel Binding)[#View-Model-Binding

### View Model