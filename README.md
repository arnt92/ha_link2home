# ha_link2home (korrigierte Version)

Link2Home-Steckdosen in Home Assistant. Kopie von
[ReneNulschDE/ha_link2home](https://github.com/ReneNulschDE/ha_link2home) v0.2.2 (MIT-Lizenz, siehe LICENSE).

## Änderungen gegenüber dem Original

- `udpapi.py`: lauscht auf allen Adressen, damit auch Rundruf-Antworten ankommen, und sendet vom festen Port 35932.
- `udpapi.py`: ignoriert die eigenen Rundrufe; kein Folgefehler mehr bei Netzwerkfehlern.
- `coordinator.py`: fragt beim Start mehrfach und danach alle 2 Minuten nach, weil einzelne Antworten verloren gehen.
- `switch.py`: legt Schalter auch dann an, wenn eine Steckdose erst später antwortet.
