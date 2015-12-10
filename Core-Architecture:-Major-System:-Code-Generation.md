#Summary
 * Code Generation generates game code based on the specified Translator and the constructed Story.
 * It is multi threaded, so you cannot use anything static in any of the classes.
 * Here are some of the biggest subsystems and a brief explanation of their purpose in Code Generation:
Language Dictionary: defines the language specific format of the code which should be output by code gen
    * **API Dictionary** : provides resolution values to ScriptEase constructs. Things like Types, DoIt code, and Slots are taken from here.
    * **Context System** : the context system provides code gen with a reference point to requests in Language Dictionary and DoIt code. For example: a request for a "name" or "children" mean something different depending on the context (scope) of the call.
    * **Fragments** : pieces of formatted code to be resolved and inserted into the outputted game code. Code Generation breaks down Language Dictionary into these format fragments based on context (scope), lines, indents and other keywords.
    * **Game Module** : specifies how to deal with the outputted game code (where to write it, save it, ...) among other things.