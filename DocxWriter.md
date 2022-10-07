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

### 🔸 .doc_data
```py
DocxWriter.doc_data -> dict
```

The dictionary of all the topics and their respective sections and subsections that should be extracted for this document.

```py
dict({
     "Topic 1" : dict({
          "title": : "",
          "sections": : dict({
               "[section]" : [subsections]
               .
               .
               .
          })
     })
     .
     .
     .
})
```

### 🔸 .topics
```py
DocxWriter.topics -> List[Topic]
```

List of Topic objects for the document.

### 🔸 .pdfs
```py
DocxWriter.pdfs -> List[ProcedurePDF]
```

List of ProcedurePDF objects that are required for the document.

### 🔹 .createDocument()
```py
DocxWriter.createDocument() -> int
```

Creates the word file document (.docx) and saves it in the `output` folder. Returns an integer that signifies the return code on whether the code ran successfully or if any errors are present.

### 🔹 ._writeTopicData()
```py
DocxWriter._writeTopicData(
     topic : Topic

) -> int
```

* **topic : Topic**
*The Topic object created from `topics.json`.*

Writes the data of the topic to the document.

### 🔹 ._getTopicsAndPDFs()
```py
DocxWriter._getTopicsAndPDFs() -> int
```

Gets an array of Topic and ProcedurePDF objects to fill the pdfs and topics property of this class.

### 🔹 ._getPDFObjects()
```py
DocxWriter._getPDFObjects() -> int
```

Gets an array of ProcedurePDF objects to fill the pdfs property of this class.
