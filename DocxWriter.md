## `class` DocxWriter(data)

* **data : dict**
*The JSON data found in `topics.json`.*

This class handles:
* Creation of `ProcedurePDF` Objects
* Creation of `Topic` Objects
* Writing the data into a Word document (.docx)

### 🔸 .doc
```py
DocxWriter.doc -> Document()
```

The document object from the `docx` module that will handle writing the document into a word file.

### 🔸 .doc_title
```py
DocxWriter.doc_title -> str
```

The title that the document will be saved as. Reference from the `topics.json` file using the key `doc_title`.
