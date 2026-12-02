# markitdown-exe

Baut aus [microsoft/markitdown](https://github.com/microsoft/markitdown) eine portable `markitdown.exe` für Windows – inkl. Python und aller Abhängigkeiten, ohne Installation lauffähig.

Der Build läuft vollständig auf GitHub Actions (`windows-latest`), lokal wird nichts benötigt.

## Workflows

| Workflow | Dauer | Bemerkung |
|---|---|---|
| `build-exe-pyinstaller.yml` | ca. 5 Min. | schneller Build, Start etwas langsamer |
| `build-exe-nuitka.yml` | ca. 20–40 Min. | kompiliert nach C, schnellerer Start, seltener Virenscanner-Fehlalarme |

## Build starten

1. Tab **Actions** öffnen
2. Gewünschten Workflow wählen → **Run workflow**
3. Nach erfolgreichem Lauf unter **Artifacts** das ZIP mit der `markitdown.exe` herunterladen

Alternativ startet ein Tag `v*` (z. B. `v1.0.0`) beide Workflows.

## Verwendung

```powershell
markitdown.exe dokument.pdf -o dokument.md
markitdown.exe praesentation.pptx > praesentation.md
```

## Hinweise

- Die EXE ist mit allen Extras (`markitdown[all]`) ca. 150–250 MB gross.
- Audio-Transkription benötigt zusätzlich `ffmpeg` und funktioniert ohne dieses nicht.
- Die EXE ist nicht signiert; Virenscanner können vereinzelt Fehlalarme melden.
