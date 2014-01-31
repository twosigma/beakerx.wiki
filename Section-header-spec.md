I'm writing this down because nobody can remember what we decided last time, and we're confused about why headers behave the way they do. Here's the desired behavior:

* Any level of header can be inserted anywhere into the document. For example, I can insert an H4 directly under an H1 or insert an H3 with no parent.
* Nesting is determined by scanning down the notebook. Each section contains all leaf cells (code, text) and lower-level sections below it until another section of the same or higher level is reached. For example, all code, text, H3, and H4 cells below an H2 will be considered children of that H2. The H2 will end when an H1 or another H2 is reached.
* When a section header is inserted or deleted, the nesting is recalculated. There are no changes to the level of any other header. Nesting is simply redetermined for the new structure using the same rules as above.
* There should be a UI element to change the level of any header to any other level.