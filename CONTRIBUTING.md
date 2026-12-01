# Mitwirken

Danke, dass du mithelfen willst! Diese Regeln gelten für alle Repositories der Organisation, sofern ein Repository keine eigene `CONTRIBUTING.md` hat.

## Arbeitsablauf

1. Lege für jede Änderung ein Issue an oder verweise auf ein bestehendes.
2. Erstelle einen Branch von `main`. Benenne ihn nach dem Schema `typ/kurzbeschreibung`, z. B. `feat/punkte-einloesen` oder `fix/login-timeout`.
3. Committe in kleinen, nachvollziehbaren Schritten.
4. Öffne einen Pull Request gegen `main` und fülle die Vorlage aus.
5. Jeder PR braucht vor dem Merge ein Review und grüne Checks.
6. Gemerged wird per **Squash-Merge**. Der Branch wird danach automatisch gelöscht.

## Commit-Nachrichten

Wir verwenden [Conventional Commits](https://www.conventionalcommits.org/de/):

```
feat: Punkte-Einlösung im Checkout
fix: Timeout beim Login behoben
docs: README um Setup-Schritte ergänzt
chore(deps): Abhängigkeiten aktualisiert
```

Gängige Typen: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

## Grundregeln

- Committe niemals Zugangsdaten, Tokens oder `.env`-Dateien. Secrets gehören in GitHub Secrets oder einen Secret Manager.
- Direkte Pushes auf `main` sind tabu. Änderungen laufen immer über Pull Requests.
- Neue Abhängigkeiten sprichst du vorher im PR an.
- Sicherheitslücken meldest du nach der [Sicherheitsrichtlinie](SECURITY.md), nicht als öffentliches Issue.

## Verhalten

Für alle Beteiligten gilt unser [Verhaltenskodex](CODE_OF_CONDUCT.md).
