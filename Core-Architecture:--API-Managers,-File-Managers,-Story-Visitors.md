#API Managers
* Each Translator has its own API Manager.
* The purpose of the API Managers is to provide access points to the various information found in the API Dictionary:
    * `TypeManager`: manages the Types referenced by a String keyword
    * `SlotManager`: manages the Slots referenced by a String keyword
    * `DoItManager`: manages the DoIts referenced by a String keyword
* Each manager provides various functions to access data without the need to store the objects in memory. It does this via the retrieve method, which gets the desired Type, Slot or DoIt from `apidictionary.xml`

#File Manager

`FileManager` is a singleton class that handles all file operations related to module, story, and library files.
 * Save, load, delete, etc. over multiple files.
 * Keeps mappings of `File`s to their `FileChannel`, and `File`s to their `StoryModel`, and uses these to route user commands to the appropriate target, even with many files open at once.