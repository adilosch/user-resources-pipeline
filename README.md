# user-resources-pipeline

Dieses Verzeichnis repraesentiert das separate Paket-Repo.

- Hier liegen die deploybaren Artefakte.
- Dieses Repo wird ueber Git-Tags versioniert, zum Beispiel `v1.2.3`.
- Die Overlays beschreiben nur die technische Zielstruktur je Plattform, Stage und Cluster.

Wichtig:

- Keine Promotion-Logik in diesem Repo
- Kein neuer Tag, wenn dieselbe Version nur in eine weitere Stage ausgerollt wird
# user-resources-pipeline
