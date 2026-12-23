## Architecture

Serve the repository with python -m http.server 8000. Open each exercise from its own directory so relative asset paths resolve. The link check walks all nested HTML pages.

```mermaid
flowchart TD
    n0["Browser"] --> n1["Exercise page"] --> n2["Local stylesheet"]
    n1["Exercise page"] --> n3["JavaScript"]
```

### Local file checks

```sh
python -m unittest test_links.py
```
