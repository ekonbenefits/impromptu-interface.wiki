
# Usage #
Just subclass `ImpromptuViewModel` and set your properties in your View Model using `Dynamic.PropertyName`. Your commands need the signature `void CommandName(object parameter)` and then they can be bound with the path `Command.CommandName` and optionally have a method `bool CanCommandName(object parameter)`.  


## XAML ##

Note: the below example is using WPF, for Silverlights with version 4.0 it doesn't support dynamic properties. So instead use indexers when binding, e.g. `{Binding [Progress]}` or `{Binding Command[Search]}`. In Silverlight 5 and using ImpromptuInterface.MVVM v4.0beta or later does support dynamic properties.

```

     <StackPanel DockPanel.Dock="Top" Orientation="Horizontal">
            <DatePicker SelectedDate="{Binding StartDate, Mode=TwoWay}" ></DatePicker>
            <Label>-</Label>
            <DatePicker SelectedDate="{Binding EndDate, Mode=TwoWay}"></DatePicker>
            <Label>Threshold:</Label>
            <TextBox Text="{Binding Limit, Mode=TwoWay}"></TextBox>
            <Button Command="{Binding Command.Search}">Search</Button>
            <ProgressBar Value="{Binding Progress}" Visibility="{Binding ProgressVisibility}" Width="100" Height="20" ></ProgressBar>
     </StackPanel>

```

## Window ##
```

  public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            DataContext = new MainWindowVM();
        }
    }

```
##`ViewModel`##
### Option A: Pure Dynamic ###

```

 public class MainWindowVM:ImpromptuViewModel
    {
        public MainWindowVM()
        {
            Dynamic.StartDate = DateTime.Today.AddMonths(-3);
            Dynamic.EndDate = DateTime.Today;
            Dynamic.Limit = 4;
            Dynamic.Progress = 100d;
            Dynamic.Data = null;

            //Raise CanExecuteChanged on property changes
	    PropertyChanged += (sender, e) => Command.Search.RaiseCanExecuteChanged();

            //ProgressVisibility is dependent on Progress
            Dependencies.ProgressVisibility.Progress.Link();


            var tBackgroundWorker = new BackgroundWorker();
            Dynamic.BackgroundWorker = tBackgroundWorker;

            tBackgroundWorker.WorkerReportsProgress = true;
            tBackgroundWorker.DoWork += DoWork;
            tBackgroundWorker.ProgressChanged += (sender, e) => Dynamic.Progress = (double)e.ProgressPercentage;
            tBackgroundWorker.RunWorkerCompleted += (sender, e) =>  Dynamic.Data = e.Result;
        }  

        //only show progress when it's running.
         public Visibility ProgressVisibility
        {
            get { return Dynamic.Progress < 100d ? Visibility.Visible : Visibility.Hidden; }
        }


	public void Search(object parameter)
        {

            Dynamic.Data = null; 
            Dynamic.Progress = 0d;
            Dynamic.BackgroundWorker.RunWorkerAsync(new { Dynamic.StartDate, Dynamic.EndDate, Dynamic.Limit });
        }

        public bool CanSearch(object parameter)
        {
            return !Dynamic.BackgroundWorker.IsBusy;
        }

	private static void DoWork(dynamic sender, DoWorkEventArgs e){ ... }
  }

```


###  Option B: Static Contract###

By subclassing `ImpromptuViewModel<TContract>` you can have intellisense support for your dynamic properties accessing them with `Contract` instead of `Dynamic`.  

```



public class MainWindowVM : ImpromptuViewModel<MainWindowVM.IContract>
    {
        //Interface will be contract for Dynamic Properties
        public interface IContract
        {
            DateTime StartDate { get; set; }
            DateTime EndDate { get; set; }
            int Limit { get; set; }
            double Progress { get; set; }
            BackgroundWorker BackgroundWorker { get; set; }
        }

        public MainWindowVM()
        {
            Contract.StartDate = DateTime.Today.AddMonths(-3);
            Contract.EndDate = DateTime.Today;
            Contract.Limit = 4;
            Contract.Progress = 100d;
            Dynamic.Data = null;

            //ProgressVisibility is dependent on Progress
            Dependencies.ProgressVisibility.Progress.Link();

            //Raise CanExecuteChanged on property changes
            PropertyChanged += (sender, e) => Command.Search.RaiseCanExecuteChanged();


            Contract.BackgroundWorker = new BackgroundWorker { WorkerReportsProgress = true };
            Contract.BackgroundWorker.DoWork += DoWork;
            Contract.BackgroundWorker.ProgressChanged += (sender, e) => Contract.Progress = e.ProgressPercentage;
            Contract.BackgroundWorker.RunWorkerCompleted += (sender, e) => Dynamic.Data = e.Result;
        }
           
        //only show progress when it's running.
        public Visibility ProgressVisibility
        {
            get { return Contract.Progress < 100d ? Visibility.Visible : Visibility.Hidden; }
        }

        public void Search(object parameter)
        {
          
            Dynamic.Data = null;
            Contract.Progress = 0d;
            Contract.BackgroundWorker.RunWorkerAsync(new { Contract.StartDate, Contract.EndDate, Contract.Limit });
        }

        public bool CanSearch(object parameter)
        {
            return !Contract.BackgroundWorker.IsBusy;
        }

	private static void DoWork(dynamic sender, DoWorkEventArgs e){ ... }


```

# Sample #
There is a MVVM sample code demonstrating a simple calculator that can be found in the [https://code.google.com/p/impromptu-interface/source/checkout?repo=sample sample repository]. Implemented for both WPF and Silverlight and uses the exact same !ViewModel [https://code.google.com/p/impromptu-interface/source/browse/DynamicCalc/DynamicCalc/CalcViewModel.cs?repo=sample code] line for line. View the end result [http://sample.impromptu-interface.googlecode.com/hg/DynamicCalc/DynamicCalc.Silverlight.Web/DynamicCalc.SilverlightTestPage.html here].