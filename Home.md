
## Nutzung in der ****

Beim Kommando git clone muss der Proxy gesetzt sein.

> git clone <repo> --config "http.proxy=127.0.0.1:8888"

Die Proxy-Einstellung wird in das `.git/config` übernommen und muss dann beim Arbeiten mit dem Projekt nicht wieder gesetzt werden.
