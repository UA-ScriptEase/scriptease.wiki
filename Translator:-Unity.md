#ScriptEase to Unity Conceptual Dictionary

|ScriptEase |Unity|
|-----------|-----|
|GameModule|Project|
|Area	|Scene|
|Game Object|
|Game Object|
|Script|Component (Script subtype) |

#File Format
Unity has two different styles of scene file formats. Its default setting is to use a binary proprietary format and the other (currently pro-version-only) is in YAML. The latter format is called the "Textual scene file format". A description of it can be read here: http://unity3d.com/support/documentation/Manual/FormatDescription.html. 

Since the file format is YAML, we use SnakeYAML for input: http://code.google.com/p/snakeyaml/. YAML is a language for data description (sort of like XML), and is fully described at http://www.yaml.org/spec/1.2/spec.html. There's a handy YAML reference card here: http://www.yaml.org/refcard.html.

##Configure Unity to save in YAML format
1. Go to Edit -> Project Settings -> Editor
2. In the Inspector window, find the Version Control dropdown. Select Metafiles as its value. This will enable "External Version Control support".
3. The .unity files should now be in YAML format.
4. If your assets were saved in the old format, you may need to set Asset Serialization mode to Force Text in the same editor window as the previous setting. (I had to do this. -kschenk)

An example of unity YAML file format can be found here: http://unity3d.com/support/documentation/Manual/YAMLSceneExample.html.

##Scripting
Unity accepts three scripting languages: Javascript, C# and something called Boo. There is a scripting reference at http://unity3d.com/support/documentation/ScriptReference/index.html. 
So far, we have done everything in Javascript, and we will continue to do so until another one becomes necessary. Hopefully not, though.

##Compilation
Everything is compiled to .NET DLLs that get JIT compiled to assembler when run. Compilation in Unity happens in three stages, and those stages affects the compile time and accessilibily of some things. Likely it won't be a problem for us, as I suspect we can dump everything in Group 3 and be done with it. The compilation process reference is here: http://unity3d.com/support/documentation/ScriptReference/index.Script_compilation_28Advanced29.html. 

#Tags in YAML Scene Files
The Unity scene files make use of Tags.

Tags are in format:
```yaml
!u!typeId &XX
```
XX is the file ID. This is a unique ID (UID) that references that component throughout the file.

If a tag is giving you a "Invalid tag" exception, this might actually be just because it doesn't know how to resolve that tag, not that it's incorrectly formatted. This, for example, showed up when I was writing the I/O stuff for the first time and it didn't have anything registered yet.

#Resources
Any resources that may be used in Scripts should be in a "Resources" folder. This is required by Unity to let us use the Resources.load command to load resources dynamically.