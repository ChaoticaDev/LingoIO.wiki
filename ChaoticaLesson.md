# Class:ChaoticaLesson
-----

Variable Type | Variable Name | Description
------------ | ------------- | -------------
String | Title | Lesson title
String | Description | Lesson Description
String | ImageSource | /Assets/{source}.png, Loads lesson image
ObservableCollection<ChaoticaQuestion> | Questions | Questions assigned to lesson

# ChaoticaLesson
-----
`ChaoticaLesson(String __Title, String __Description)`

`private void NotifyPropertyChanged(String propertyName = "") //Allows app to recognize changes in ObservableCollection`