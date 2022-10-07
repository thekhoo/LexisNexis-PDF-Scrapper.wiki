## `class` ProcedurePDF(filename)
* **filename : `str`**, *the PDF filename*

A PDF file object with functions specific to the scrapping of Blackstone's Criminal 2022 - Part D Procedure.

### 🔸 .pdf_text
```py
ProcedurePDF.pdf_text : str
```

The raw text for the entire PDF file.

### 🔸 .pdf_dict
```py
ProcedurePDF.pdf_dict : dict
```

A dictionary of the PDF file separated by subsections as the keys.

```py
{
    "[subsection]": {
        "section_heading": "str",
        "section_subheading": "str",
        "section_text": [List[int]]
    }
}
```

### 🔸 .SECTION_MAIN_HEADING
```py
ProcedurePDF.SECTION_MAIN_HEADING : str
```

A string constant - "section_heading".


### 🔸 .SECTION_SUB_HEADING
```py
ProcedurePDF.SECTION_SUB_HEADING : str
```

A string constant - "section_subheading".


### 🔸 .SECTION_TEXT
```py
ProcedurePDF.SECTION_TEXT : str
```

A string constant - "section_text".


### 🔹 .getSections()
```py
ProcedurePDF.getSections(
     sections:List[int]
) : dict
```
* **sections : `List[int]`**
*List of subsections in int form.*

Returns a dictionary of the sections that are entered as a list of integers in this function.

```py
{
    "[subsection]": {
        "section_heading": "str",
        "section_subheading": "str",
        "section_text": [List[int]]
    },
    .
    .
    .
}
```

### 🔹 ._getPDFText()
```py
ProcedurePDF._getPDFText() : str
```
Get all the text from the PDF file in a single string.

### 🔹 ._getPDFDict()
```py
ProcedurePDF._getPDFDict() : dict
```
Splits the text by section to create a dictionary with each section as the key to another dictionary holding the main heading, subheading, and text.

```py
# Data in this format.
{
    "[subsection]": {
        "section_heading": "str",
        "section_subheading": "str",
        "section_text": [List[int]]
    }
}
```

### 🔹 ._getSectionDict()
```py
ProcedurePDF._getSectionDict(
     subsection:str,
     main_heading:str,
     sub_heading:str,
     subsection_text:List[str]
) : dict
```
* **subsection : `str`**
*The subsection that will be used as a key for the dictionary.*

* **main_heading : `str`**
*The main heading for this subsection.*

* **sub_heading : `str`**
*The subheading for this subsection.*

* **subsection_text : `List[str]`**
*The array of text that is contained under this subsection.*

Creates a dictionary with the data in the required format to be added to the final PDF dictionary. 

**Data Output Format:**
```py
# Data in this format.
{
    "[subsection]": {
        "section_heading": "str",
        "section_subheading": "str",
        "section_text": [List[int]]
    }
}
```

### 🔹 ._formatSectionText()
```py
ProcedurePDF._formatSectionText(
     text:str,
     page_heading:str
) : List[str]
```

* **text : `str`**
*Raw text for the subsection from the PDF before being cleaned.*

* **page_heading : `str`**
*The heading that's on the current page of the PDF file.*

Removes any occurrences of the page heading within the text and removes newline characters as deemed appropriate. For more information, look at the documentation for the function `ProcedurePDF._removePageHeadingInText()` and `General.removeNewLine()`.






