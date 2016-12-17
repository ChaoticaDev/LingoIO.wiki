# Class:ChaoticaQuestion
-----

Variable Type | Variable Name | Description
------------ | ------------- | -------------
String | Title | Question text
ObservableCollection<ChaoticaTarget> | PossibleAnswers | Possible answers assigned to question
ChaoticaLanguage | LanguageFrom | Language from
ChaoticaLanguage | LanguageTo | Language to


# ChaoticaQuestion
-----
`ChaoticaQuestion(String __Title, ChaoticaLanguage __LanguageFrom = ChaoticaLanguage.English, ChaoticaLanguage __LanguageTo = ChaoticaLanguage.Spanish)`

`private void NotifyPropertyChanged(String propertyName = "") //Allows app to recognize changes in ObservableCollection`