Welcome to the CodingTeacher wiki!

# Project design and ideas

## Milestone #3

### Notebook side

Write (extend) jupyter extension to add a help attached panel to cell. Attached panel could display a book-cell related help article (retrieved from web API) and allow to student to ask for help from teacher (create a question).

### Server side

Extend help retrieving API from `get(page_name)` to `get/post(page_name, cell_data, WL_user)`. Questions queue for assigning teachers. Commenting-answering for comments. Upload content (ipynb, html pages) with team moderation.

### Milestone plan

* Extension
1. Create a clear extension for cell help box
2. Detecting for Windows.Live account from Jupyter
3. Extend the help page web request
4. More stable notebook update mechanism
5. Testing coverage
* Server
1. Sessions (client and server side) for store Windows.Live sessions
2. Database migrations #21
3. Extend help retrieving API from `get(page_name)` to `get/post(page_name, cell_data, WL_user)`.
4. Questions queue for assigning teachers. Commenting-answering for comments.
5. Upload content (ipynb, html pages) with team moderation. Use git? How to be with html-reach content?
6. Testing coverage
* Project support