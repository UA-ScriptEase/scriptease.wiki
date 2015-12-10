#API Managers
* Each Translator has its own API Manager.
* The purpose of the API Managers is to provide access points to the various information found in the API Dictionary:
    * `TypeManager`: manages the Types referenced by a String keyword
    * `SlotManager`: manages the Slots referenced by a String keyword
    * `DoItManager`: manages the DoIts referenced by a String keyword
* Each manager provides various functions to access data without the need to store the objects in memory. It does this via the retrieve method, which gets the desired Type, Slot or DoIt from `apidictionary.xml`