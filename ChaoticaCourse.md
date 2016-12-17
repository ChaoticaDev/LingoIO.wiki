# Class:ChaoticaCourse
-----

Variable Type | Variable Name | Description
------------ | ------------- | -------------
String | Title | Course title
String | Description | Course Description
String | ImageSource | /Assets/{source}.png, Loads course image
ObservableCollection<ChaoticaLesson> | Lessons | Lessons assigned to course

# ChaoticaCourse
-----
`ChaoticaCourse(String __Title, String __Description)`

`private void NotifyPropertyChanged(String propertyName = "") //Allows app to recognize changes in ObservableCollection`