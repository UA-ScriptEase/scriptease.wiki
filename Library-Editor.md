Unlike ScriptEase, the Library Editor can be dangerous to use if you have no idea what you are doing. There is a chance that you will destroy a library when you use the Library Editor. Thus, you should take care and follow these instructions before attempting anything.

#General
The Library Editor is run by going to "Tools>Library Editor>Translator", where Translator is the name of the Translator whose Library you wish to edit. The Library Editor will load up as a tab.

The Library Editor can be saved by going to "File>Save" or pressing Ctrl+S. 

Stories saved on different versions of a Library may not work with a new Library. They might not load properly, or parts may be removed. If you are working on a Library, do not expect old stories to work.

Sometimes a component may not update correctly when another component is adjusted. Update it by clicking on the Story Component again in the Library Pane.

#Adding a New Story Component
A new story component can be added by going to "File>New>Story Component", where Story Component is the new Story Component. It will appear in the appropriate category. Right now, only new Causes and Effects may be added.

New Causes will start with a default CodeBlock added, with a default Subject and Slot. A new Effect will have nothing attached to it.

#Deleting a Story Component
Click on a Story Component and either use *Edit* > *Delete*, or hit the Delete key on your keyboard.

#Editing a Story Component
When any Component is clicked, the Component Descriptors will update. They perform the following functions:

| Field|Description|
|------|-----------|
|Visible|	Deselecting this will make the component not show up in the Library Pane when editing a story. This is especially useful for creating descriptions because they use effects; the effects are usually not used as actual effects, so they can then be hidden.

It would also be useful to hide components that do not currently work correctly without completely deleting them.|
|Name	|This is the name of the Story Component.

To create a parameter binding, write the parameter name in <equality signs>. This will cause the binding to show up as a red box in the finished panel, and allow the user to drag in parameters.

To create an implicit, write the implicit name in <equality signs> just like parameters. This will cause the implicit to show up as a green tube, which can be used by the user.|
|Labels	|Labels show up beside the story component panel. Commonly used labels for effects are "NOW" or "TODO". Multiple labels can be added by separating them with commas.|