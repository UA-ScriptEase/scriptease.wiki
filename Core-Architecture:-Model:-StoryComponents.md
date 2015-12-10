#Atomic
Atomic Story Components are the simplest form of Story Component. They do not contain any children, and represent a simple piece of a function like a function call or variable.

#CodeBlocks
`Codeblock`s contain the actual code with attached format tags that is then used to add code to scripts. In addition to code, a `CodeBlock` can have *parameters*, *types*, *required include files*, *a subject and slot*, and *implicits*. Implicits are a set of `KnowIt`s that are known by the code block. For example, a Cause for "When door opens" may have the person who opened the door as an implicit. This implicit would be stored in the `CodeBlock`.

We have two different classes of `CodeBlocks`: `CodeBlockSource` and `CodeBlockReference`.

`CodeBlockSource` is only present in the APIDictionary. We save a `CodeBlockReference` to the story file. When a person loads the story file, ScriptEase finds the `CodeBlockSource` that it belongs to by using the unique "ID". Make sure the IDs are unique if you are editing the APIDictionary by hand! 

The reason we separate these is so that we do not save any code in the saved story file. All code stays in the APIDictionary. This way, we can update the `CodeBlockSource` with improved code in case something is wrong with it, and the user won't have to do anything.