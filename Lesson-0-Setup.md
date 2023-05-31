Before we begin, you have the option to download a sample or create your own.

To create a new WPF project with a default MainWindow, follow these steps:

Open Visual Studio or any other integrated development environment that supports WPF development.
Select "Create a new project".
In the project templates, choose either "WPF App (.NET Framework)" or "WPF App (.NET Core)" based on your requirements.
Give your project a name and choose a location to save it.
After creating the project, a default MainWindow.xaml file will be automatically created.
In the Solution Explorer of the project file, you can see the newly created project and file structure.
Next, to emphasize on the binding between the ViewModel and View, let's create two folders: Model and ViewModel. The Model folder will focus on classes related to data models, while the ViewModel folder will focus on ViewModel-related classes.

Inside the ViewModel folder, add a ViewModelBase class. This class will serve as the base for other ViewModels and can implement shared functionalities and properties.

This basic structure can be further expanded and modified according to your needs. Remember to use the corresponding ViewModel when performing binding in the View.

I hope this information is helpful! If you have any further questions, feel free to ask.