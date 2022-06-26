
## Users
* GET /api/users/:userId/notebooks - read all notebooks for a specific user
* GET /api/users/:userId/notes - read all notes for a specific user

## Notebooks
* GET /api/notebookstebookId - read a single notebook 
* GET /api/notebookstebookId/notes - read all notes of a single notebook 
* POST /api/notebooks - create a new notebook
* PUT /api/notebookstebookId  - edit a notebook
* DELETE /api/notebookstebookId - delete a notebook

## Notes
* GET /api/noteId - read a single note 
* PPST /api/notes - create a new note
* PUT /api/notesteId  - edit a note
* DELETE /api/notesteId - delete a note