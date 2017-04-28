# Model-View-ViewModel (MVVM) pattern

![alt text](https://img.shields.io/badge/C%23-Xamarin-blue.svg)
![alt text](https://img.shields.io/github/license/mashape/apistatus.svg)
![alt text](https://img.shields.io/badge/progress-25%25-orange.svg)

The purpose of this post is to provide an introduction to the Model-View-ViewModel (MVVM) pattern with Xamarin.It was created in 2005 by Ken Cooper y Ted Peters, two architects of software in Microsoft.


**The main players in the MVVM pattern are:**

* **The View** .... Where the users see our app and interact with it. The responsibility of the view are to define the layout, appearance and behaviour of the screen. The view communicates with the ViewModels through _data_ _bindings_ (data link).
The view if depends on 100% of the platform, you can not implement the view Android in iOS ... unless you are using Xamarin.Forms

* **The ViewModel** ....  Is an intermediary between view and model, encapsulates the presentation logic of the information in the view. The ViewModel have three responsibility:

   1.  Notify the view of changes that occur in it and its properties.
   2.  To control the interactions that happen in the view and to link them to actions in the model as click a   button using _commands_.
   3. The one of recovering and "transforming" the information produced in the model and linking it with the view as for date or boolean (yes or no).

* **The Model** .... The model abstracts the data source and logic of the application. Here you can observe the access to database, connection with web services or validations associated with logic. Do not forget, our model must be independent of the platform where our application is running (_platform agnostic_). We must not worry how the data are presented to the user. 


### References: 

[MVVM & Data Binding with Xamarin.Forms](https://channel9.msdn.com/Shows/XamarinShow/Introduction-to-MVVM)

[The MVVM Pattern](https://msdn.microsoft.com/en-us/library/hh848246.aspx)

[Model View Viewmodel](https://en.wikipedia.org/wiki/Model–view–viewmodel)
