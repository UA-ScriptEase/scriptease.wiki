> The bureaucracy is expanding to meet the needs of the expanding bureaucracy. 
>
> - Unknown (but best read by Leonard Nimoy in Civilization IV.)

File I/O in ScriptEase II is a broad topic that interacts with several other concepts. That said, there are three major types of files that ScriptEase interacts with. 

1. ScriptEase data files
1. Game files
1. Miscellaneous resource files

The bulk of this document will be talking about ScriptEase files. For details on files from a particular game, see that game's specific translator page.

#ScriptEase Data
ScriptEase data includes Stories, Libraries, and two types of Dictionaries, detailed below. All ScriptEase data is written in XML and these methods are accessed through scriptease.controller.io.FileIO. Stories and Libraries both have XML Schema Documents (XSDs) that define the file format and those XSDs are stored in the resources directory.

##Stories (`.ses`)