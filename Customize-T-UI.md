You can customize T-UI by editing the **settings.txt** file, located in the "t-ui" folder in your internal storage. You can also use this shortcut:
```
>>tuisettings
```
which will open the default text editor and show you the file.

##Basic knowledge##
settings.txt contains many lines of text. Every line is like this
```
propertyName=propertyValue
```
In order to make a change, you will need to change the *propertyValue* only. NEVER (*never*) never touch *propertyName*, and never append random spaces (earthquake, hurricane and lightnings will hit you if you do not listen to me).

Said that, let's go on.

##settings.txt properties##
|         Property Name         | Value Kind | Description |
|:-----------------------------:|:----------:|:-----------:|
| settingsVersion               |integer|do not touch (ever) this one. otherwise your settings.txt file won't be updated|
| deviceColor                   |color|             |
| inputColor                    |color||
| outputColor                   |color|             |
| backgroundColor               |color|             |
| useSystemFont                 |boolean|             |
| fontSize                      |integer|             |
| ramColor                      |color|             |
| inputFieldBottom              |boolean|             |
| username                      |string|             |
| showUsername                  |boolean|             |
| showSubmit                    |boolean|             |
| deviceName                    |string|             |
| showRam                       |boolean|             |
| showDevice                    |boolean|             |
| suggestionTextColor           |color|             |
| transparentSuggestions        |boolean|             |
| multicolorSuggestions         |boolean|             |
| executeOnSuggestionClick      |boolean|             |
| aliasSuggestionBg             |color|             |
| appSuggestionBg               |color|             |
| commandSuggestionsBg          |color|             |
| songSuggestionBg              |color|             |
| contactSuggestionBg           |color|             |
| fileSuggestionBg              |color|             |
| defaultSuggestionBg           |color|             |
| useSystemWallpaper            |boolean|             |
| fullscreen                    |boolean|             |
| keepAliveWithNotification     |boolean|             |
| openKeyboardOnStart           |boolean|             |
| fromMediastore                |boolean|             |
| playRandom                    |boolean|             |
| songsFolder                   |path|             |
| closeOnDbTap                  |boolean|             |
| doubleTapSU                   |boolean|             |
| showSuggestions               |boolean|             |
| enableEnterInPhysicalKeyboard |boolean|[doesn't work anymore]|
| compareStringForApps          |boolean|             |
| showDonationMessage           |boolean|             |
| defaultSearch                 |parameter|             |