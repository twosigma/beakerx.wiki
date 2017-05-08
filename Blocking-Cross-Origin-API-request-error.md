If you get an error about blocking cross origin API request similar to this one:
```
[W 10:03:32.105 NotebookApp] Blocking Cross Origin API request.  Origin: , Host: localhost:8889
[W 10:03:32.121 NotebookApp] 404 GET /api/config/tree?_=1475589811942 (::1) 16.22ms referer=http://localhost:8889/tree
```

The problem is probably in one of your browser extensions. Audio EQ in particular has been known to cause this. Disabling the extension, running in incognito mode, or using a different browser might help.

Source: [Issue #1963](https://github.com/twosigma/beaker-notebook/issues/1963)