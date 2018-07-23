Welcome to the CodingTeacher wiki!

# Project design and ideas

## Milestone #3

### Notebook side

Write (extend) jupyter extension to add a help attached panel to cell. Attached panel could display a book-cell related help article (retrieved from web API) and allow to student to ask for help from teacher (create a question).

### Server side

Extend help retrieving API from `get(page_name)` to `get/post(page_name, cell_data, WL_user)`. Questions queue for assigning teachers. Commenting-answering for comments. Upload content (ipynb, html pages) with team moderation.

### Milestone plan

1. Extension
  1.1. Create a clear extension for cell help box
  1.2. Detecting for Windows.Live account from Jupyter
1.3. Extend the help page request
1.4. More stable notebook update
1.5. Testing coverage?
2. Server
2.1. Sessions (client and server side) for store Windows.Live sessions
2.2. Database migrations
2.3. Extend help retrieving API from `get(page_name)` to `get/post(page_name, cell_data, WL_user)`.
2.4. Questions queue for assigning teachers. Commenting-answering for comments.
2.5. Upload content (ipynb, html pages) with team moderation. Use git? How to be with html-reach contetn?
2.6. Testing coverage?