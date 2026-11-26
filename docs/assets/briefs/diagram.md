# Brief: README diagram

Date: 2026-11-26. Mermaid diagram written by hand from the repo's own code and docs (GitHub renders Mermaid natively). No AI image was generated: labels must be exact, and Mermaid keeps the diagram editable.

## References
- [adaltof/disaster_relief_pipeline](https://github.com/adaltof/disaster_relief_pipeline) (opened): one command and one paragraph per stage, screenshots with alt text.
- [lizgarseeyah/Disaster-Response-Pipeline](https://github.com/lizgarseeyah/Disaster-Response-Pipeline) (opened): short description, file list, three run commands.
- [harryroper96/disaster_response_pipeline](https://github.com/harryroper96/disaster_response_pipeline/blob/master/README.md) (opened): no diagram, dense prose, and a file name that differs between the list and the run command. Avoided.
- [Mermaid README](https://github.com/mermaid-js/mermaid) (opened): tagline first, a plain `flowchart LR` below it. Taken: left-to-right flow, one node per stage.

Stages and file names are taken from the README's commands and `models/train_classifier.py` (CountVectorizer, TF-IDF, multi-output classifier, GridSearchCV). The existing `intro.png` is kept.
