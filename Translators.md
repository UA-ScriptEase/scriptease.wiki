> I am C-3PO, human-cyborg relations. 
>
> -- C-3PO

Translators are one of the core features of ScriptEase II - a modular system for generating code for any game and then writing the compiled code to the game data directly. Translators are composed of the following:
 * Translator Description File named `translator.ini`
 * API Dictionary file
 * Language Dictionary file
 * Implementation of the `GameModule` interface for IO
 * Optional relevant data
Translators are stored in a subdirectory of the `translators/` directory. Specific translator directory names must be lower-case. Each sub-component is detailed in its own section on this page. See the page for each specific translator for details. 