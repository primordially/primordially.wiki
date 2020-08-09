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
    public class ExampleView : Control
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

#### [ViewFor(typeof(ExampleViewModel))]
This attribute declares what model type this view is expecting to be rendering, for more information, see (ViewModel Binding)[#View-Model-Binding]. It is required for all view types in our application.

### View Model
The view model consists of a single file, ExampleViewModel.cs.

#### ExampleViewModel.cs
```csharp
[ModelFor(typeof(ExampleView))]
public class ExampleViewModel : ObservableViewModel<ExampleModel>
{
    public ExampleViewModel() : this(DesignTimeData.Get()) { }
    public ExampleViewModel(BehaviorSubject<ExampleModel> example) : base(example)
    {
        SomeOtherThing = Helpers.GetOtherThingViewModelFrom(example);
        TrackDisposable(SomeOtherThing)
    }

    protected override void RegisterModelUpdates()
    {
        this.ToModel(m => m.MyText, (ExampleModel x, string v) => x.WithText(v));
    }
    
    protected override void ModelUpdatedImpl(Character character)
    {
        MyText = character.Text;
    }


    private string _myText;
    public string MyText
    {
        get => _myText;
        set => this.RaiseAndSetIfChanged(ref _name, value);
    }

    public SomeOtherThingViewModel SomeOtherThing { get; }
}
```
#### [ModelFor(typeof(ExampleView))]
This attribute declares this object is a ViewModel object, and should be rendered by the ExampleView view. See (ViewModel Binding)[#View-Model-Binding]

#### ObservableViewModel<ExampleModel>
The ObservableViewModel is used to have view models that handle binding to immutable model objects. (For non plugin views, the base type is ViewModelBase, which behaves identically, but is not exposed to plugins.  For mutable object views, use PluginViewModelBase). See (ObservableViewModel)[#ObservableViewModel]

#### MyText
This is a [ReactiveUI writable property](https://www.reactiveui.net/docs/handbook/view-models/#creating-a-viewmodel-class).  PluginViewModelBase inherits from ReactiveObject, and the setter is important because it triggers a change notification so the view knows to update anything bound to this property.

#### SomeOtherThing
This is a read-only property that is pointing to another ViewModel class.  Views should always bind this with a Content binding, so that the appropriate view will be chosen to render it. See (ViewModel Binding)[#View-Model-Binding]

#### TrackDisposable
Because the SomeOtherThingViewModel is disposable, this will track that instance and dispose it when this model is disposed

#### RegisterModelUpdates
This method is where all setup is done to that when a value in this class, the ViewModel is updated, a corresponding change is pushed to the backing Model.  The first parameter should be a simple property accessor that points to a writable Reactive UI property (one with RaiseAndSetIfChanged). The second is the called with the new value, and should return a new copy of the model object with the appropriate change made.  In this case it's saying that whenever MyText is change, that value should be sent to "WithText", and the new example model is returned.

This will cause the change to get pushed to all other view models pointing to the same BehaviorSubject<Example>

#### ModelUpdatedImpl
This method is the reverse of RegisterModelUpdates, it is called when the model has changed, and all properties of this view model need to be updated to reflect the new value.  This will always be called once when the view model is initialized, and again whenever a new model value is provided to the BehaviorSubject<Example> (usually because of a ToModel registration).