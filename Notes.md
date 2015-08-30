My notes. Not supposed to make sense to anyone else.

Snippet Prototype Based on Oblitum Fork
====

* [X] Make completion suggestions return all overloads
 * [X] Revert the change which removes the parameter list from the completion suggestion
 * [ ] Test that this is sensible in the case of _loads_ of overloads

* [ ] Supply placeholder information back to the client

* [ ] Have the client generate UtliSnips compatible snippet and call `UltiSnips_Manager.expand_anon`

* [ ] Re-test oblitum changes with objective-c. Currently they don't make too much sense