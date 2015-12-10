> Let's do the Time Warp again! 
>
> -- Transylvanians

#Overview
The Undo / Redo system is based on the usage of aspects and pointcuts to record undoable actions and their modifications to the model. These modifications are then stored on a stack associated to the appropriate StoryModel xor the Library depending on the focus on the program when the changes are made. The system was designed with the potential for limitless undo-ability, but we've capped it to avoid runaway memory use.

#UndoManager
The functionality of the system is handled by the `UndoManager` and calls to `startUndoableAction(String name)` and then `endUndoableAction()`. This signifies that the system should record any changes to the model (via `appendModification(Modification newChange)`) so that they may be undone. The system then notifies it's observers that the stack has changed, and updated the `UndoAction`/`RedoAction` to be enabled or disabled and with the correct action name.

The trick then becomes wrapping undoable actions properly to encompass the full extent of the changes made to the model. It is key that the `Undo.aj` catch all changes to the model if you wish each action to be fully undoable. If `Undo.aj` is not up to date with the model, undefined behavior may occur as a result of undoing and redoing.

A very tricky example of undoing/redoing is changes made to the model through Drag and Drop / `TransferHandlers`. These actions call a couple methods (`exportDone`, `import`, ...) in different orders depending on the action being preformed (copy, cut, drag, ...). This made it excruciatingly difficult to define when to start an undoable action and when to end it to properly record all changes.