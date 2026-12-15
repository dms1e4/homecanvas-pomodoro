# homecanvas-pomodoro

Widget **Pomodoro** in Dart per [HomeCanvas](https://github.com/vwillcox/HomeCanvas): un timer di focus con pause brevi, pausa lunga e comandi a tocco, pensato per il pannello.

![Anteprima](widgets/pomodoro/screenshot.png)

## Cosa fa

- Sessioni di focus (default 25 minuti), pausa breve (5 minuti) e pausa lunga (15 minuti) ogni 4 sessioni.
- Durate e numero di sessioni configurabili dalle impostazioni del widget.
- Avvio automatico della fase successiva oppure attesa del tocco, a scelta.
- Anello del tempo, fase corrente, un pallino per sessione del giro e tre comandi: ricomincia, avvia/pausa, salta.
- Si adatta alla dimensione del tile e disegna con il tema del pannello (`w.theme`).
- Nessuna rete né dati esterni: è un timer locale, `permissions: []`.

Lo stato del timer vive in memoria per tutta la durata dell'app e si recupera al ritorno sulla pagina (o dopo che lo schermo è stato spento); si azzera al riavvio del pannello.

## Installazione

### Come Custom widget (singolo file)

1. Nell'editor di HomeCanvas apri **Widget personalizzati → ＋ Carica un widget** e carica `widgets/pomodoro/pomodoro.dart`.
2. Attendi la compilazione e il riavvio del pannello; poi aggiungi **Pomodoro** da **Aggiungi un widget → Ora e giorno**.

Serve l'interruttore **Widget scritti in Dart** acceso sul pannello.

### Dal catalogo

Il widget è proposto al catalogo ufficiale con la pull request [vwillcox/HomeCanvas-Widgets#8](https://github.com/vwillcox/HomeCanvas-Widgets/pull/8). Dopo il merge si installa dalla pagina **Estensioni** dell'editor.

## Struttura

```
widgets/pomodoro/
  addon.json               descrizione dell'add-on
  pomodoro.dart            widget, logica del timer e descriptor
  screenshot.png           anteprima generata dal preview
  test/pomodoro_test.dart  test del timer e del widget
```

## Sviluppo e test

Servono un checkout di HomeCanvas (branch `main`) e Flutter stable. Con questo repository accanto a HomeCanvas:

```bash
# dalla radice di HomeCanvas
HOMECANVAS_ADDONS="$PWD/../homecanvas-pomodoro/widgets" HOMECANVAS_ADDON_TESTS=1 \
  bash scripts/widget-build.sh generate
flutter pub get
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings \
  lib/dashboard/widgets/custom/addons/pomodoro test/addons/pomodoro
flutter test --no-pub test/addons/pomodoro/pomodoro_test.dart
```

I 22 test coprono la logica del timer (fasi, pause, recupero del tempo trascorso, impostazioni) e il widget (comandi, opzioni, layout).

## Licenza

MIT — vedi [LICENSE](LICENSE).
