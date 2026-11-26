# Structure

```
tribunal-de-recurso/<ano>/<processo>.md     Tribunal de Recurso (court of appeal; constitutional review)
tribunais-distritais/<ano>/<processo>.md    district courts
```

Each file opens with the case number, the court and the day of the decision, and the index line describing it;
then the decision's text with the PDF's line breaks. Each commit: author the court, committer Lexifina, dated noon
in Dili on the day of the decision, with `Court:`, `Case:`, `Decided:`, `Source:` and `Source-sha256:` trailers.
The day is the one the collection's index gives, or else the date at the foot of the decision ("Díli, ...");
a decision with neither is held back.
