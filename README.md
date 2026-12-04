# Legibility annotation

A static page to compare two explanations of the same solved math problem. For each pair, the annotator:

- rates which explanation is easier to understand, on a five-point scale;
- highlights text and gives each highlight a tag: Confusing, Clear / helpful, Missing step or reason, Jargon / notation, or Unnecessary;
- writes comments on a highlight or on a full explanation.

The browser keeps the progress. The button "Download annotations" makes a JSON file, and the annotator sends it to us. The page has no server.

Open the page: https://stellalisy.github.io/legibility-annotation/

URL parameters: `?batch=<id>` selects `data/<id>.js` (the default is `batch`). `?annotator=<name>` or `?PROLIFIC_PID=<id>` sets the annotator ID.
