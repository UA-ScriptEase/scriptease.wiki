#Summary
 * Code Generation generates game code based on the specified Translator and the constructed Story.
 * It is multi threaded, so you cannot use anything static in any of the classes.
 * Here are some of the biggest subsystems and a brief explanation of their purpose in Code Generation:
Language Dictionary: defines the language specific format of the code which should be output by code gen
    * **API Dictionary** : provides resolution values to ScriptEase constructs. Things like Types, DoIt code, and Slots are taken from here.
    * **Context System** : the context system provides code gen with a reference point to requests in Language Dictionary and DoIt code. For example: a request for a "name" or "children" mean something different depending on the context (scope) of the call.
    * **Fragments** : pieces of formatted code to be resolved and inserted into the outputted game code. Code Generation breaks down Language Dictionary into these format fragments based on context (scope), lines, indents and other keywords.
    * **Game Module** : specifies how to deal with the outputted game code (where to write it, save it, ...) among other things.

# How It Works
1. **Start** Code Generation is started by calling `generateScriptFile(Set rootBag, Translator translator)` which grabs all of the `CodeBlocks(subject, slot, code)` from the model tree and the selected Translator.
1. **Semantic Check** `SemanticAnalyzer` then processes the Story Roots with a `StoryVisitor`, and determines any errors within the Story Tree. If this succeeds then code generation continues.
1. **Setup** `generateScript(Context context)` is then called with the initial Context created by `SemanticAnalyzer`. This starts the initial format resolution on the Language Dictionary defined "File" format which will recursively resolve until the code for the File has been generated.
1. **Format Resolution**  `FormatFragment`'s `resolveFormat(Collection format, Context context)` and `resolve(Context context)` methods are called recursively until there are all fragments have been resolved. This resolution is determined by the type of `Fragment` (eg. `SimpleFragment`, `ScopeFragment`, `SeriesFragment`, `LiteralFragment`, ...), the context in which the fragment resides, and the dataLabel (desired information) requested by the Language Dictionary author in that Fragment.
1. **Compile and Save** Upon completion of Fragment resolution, If the `CodeGeneration` had any errors, the compilation step is skipped and the user is informed. 
The module is then saved with the optional compile step.