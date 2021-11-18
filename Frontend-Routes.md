* `/`
    - `Splash`
* `/login`
    - `SessionForm`
* `/signup`
    - `SessionForm`
* `/notes` (`/notebooks/:id` for accessing notes filtered by notebook)
    - `NavBarContainer`
        * `TagContainer` (hidden)
    - `NotePageContainer`
        * `NoteIndex`
            - `NoteIndexItem`
        * `NoteForm`
            - `NotebookChooser`
            - `TextEditingBar`
            - `NoteBody`
* `/notebooks`
    - `NotebookIndex`
    - `NotebookIndexItem`




