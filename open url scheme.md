| param | example |
| ------------- | ------------- |
| uri  | `file:/path/to/notebook.bkr`, `http://foo.io/bar.bkr`  |
| type  | `file`, `http`  (if this is omitted then guess from uri) |
| readOnly  | `true`, `false`  |
| format  | `bkr`, `ipynb`  |

So for example,

    #/open?uri=file:config%2Ftutorials%2Fipython-examples.bkr&readOnly=true