# Getting Started with Locult

This page lists a beginners "how to" for the first steps necessary to configure and use Locult.

## Login and User Account for Microsoft Translator

Locult automatically shows the current URI for the API of Microsoft Translator. But it is also necessary to enter  a user and password.

A new account can be created free of charge as described here: http://www.microsoft.com/en-us/translator/getstarted.aspx

<img src="https://github.com/Dirkster99/Docu/blob/master/Locult/GettingStarted/Locult_MS_Translator_Settings.png?raw=true"/>

* Obtain and enter a user token into the *user* and *password* section in the dialog shown above
* Click *Settings* to close this dialog and create a new *Locult Solution* via the *Getting Started* page

[image:GettingStarted_NewSolution.png]

The settings shown in the *New Solution* dialog shown above are just default values. You can go through them from to to bottom to adjust everything as you need it.

* Name your solution, for example *Edi*, if you were to localize files for a project called Edi [url:http://edi.codeplex.com/]
* Point the *Directory* in the *SOLUTION* section to a dedicated Locult folder

* Point the *String.resx* entry in the *PROJECT* section to an existing file that you want to translate

* Remove all entries in the *TARGET FILES* section and add at least 1 entry pointing to a file in the same folder as the file in the *PROJECT* section but using a different suffix to indicate your target language for translation (e.g.: *.de-DE.resx* indicates translation to German)

[image:Step2_NewSolution.png]

* Click the *New...* button to create the new Locult solutiion
----

[image:Step3.png]

* The program shows by default the *Project* page of the solution if the source RESX file exists but the target RESX file does not exist, yet.
----

[image:Step4.png]

* Click the target RESX file in the left treeview. Select entries in the Main Grid View and click the Translate button.
----

[image:Step5.png]

* The application should now show a progress indicator and retrieve strings for the target language in this example German).

! Edit Translations Manually

You can edit a string translation by selecting an entry in the list and pressing the F2 key on the keyboard

[image:Step6.png]

[image:Step6_1.png]

[image:Step6_2.png]

* Click the *Save* button and the 'Save Solution' button to save your changes.