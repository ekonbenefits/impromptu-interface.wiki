
## Marking Dependencies ##
 
In an `ImpromptuViewModel`, if you have a getter property that is based on a dynamic property, in the constructor you can link it so that change notifications propagate for it.

```
         public MyViewModel(){
              //Dependencies.Getter.DynamicProperty.Link();
             Dependencies.ProgressVisibility.Progress.Link();
         }

         public Visibility ProgressVisibility
        {
            get { return Dynamic.Progress < 100d ? Visibility.Visible : Visibility.Hidden; }
        }
```

## Property Change Subscriptions ##

If you want to subscribe to a specific property's `PropertyChanged` event. You can use the following syntax inside a `ImpromptuViewModel`.

```

     OnChanged.Prop1 += ChangedHandler((sender, e) => .../*DoSomething when Prop1 changes*/);

```

## Event Binding ##
The `ImpromptuViewModel` contains an event binding syntax to bind events that aren't commands straight to the view model

Include the `clr-namespace:ImpromptuInterface.MVVM;assembly=ImpromptuInterface.MVVM`
and then you can bind events with `MVVM:Event.Bind="{Binding Events.EventProperty.To[ModelViewMethod]}"`

```
 <Window x:Class="MyProject.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:MVVM="clr-namespace:ImpromptuInterface.MVVM;assembly=ImpromptuInterface.MVVM" Title="MainWindow" Height="600" Width="800">

  <DataGrid MVVM:Event.Bind="{Binding Events.AutoGeneratingColumn.To[AdjustDynamicColumns]}"   ItemsSource="{Binding BindingList}">
      ...
```

The targeted view model method only has to match up with the runtime types of the arguments being passed, rather than the delegate signature, so if you know the sender you can specify the type explicitly instead of `object`.

```
public class MyViewModel:ImpromptuViewModel{
 
...

      public void AdjustDynamicColumns(DataGrid sender, DataGridAutoGeneratingColumnEventArgs args)
      {
            Console.WriteLine("test");
            if ("Title" ##  args.Column.Header as String)
            {
                args.Cancel = true;
            } 
            if ("Something" ## args.Column.Header as String)
            {
                args.Cancel = true;
            }
          
     }
}
```

##Proxying `ToString`##

The class `ImpromptuToString<TTarget>` lets you replace the `ToString` method so that you can use model objects as the source of views without change. They can be created by using the extension method ` ImpromptuToString<T> ProxyToString<T>(this T target, Func<T,string> toStringDelegate)` use a lambda or delegate to replace the `ToString` value.  Then to return model to it's original type, and explict cast of that same type (TTarget) will restore it.

##`DataGrid` Auto Columns##

If you want an `ImpromptuObject` or many other `DynamicObjects` to produce auto generated columns on a `DataGrid` When binding list of objects they need to be inside an `ImpromptuBindingList`. It handles describing the metadata to the `DataGrid` It also has a function property `OverrideGettingItemMethodNames` that if set can provide the property names you want to generate auto columns for.