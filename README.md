# ha_link2home (korrigierte Version)

Link2Home-Steckdosen in Home Assistant. Kopie von
[ReneNulschDE/ha_link2home](https://github.com/ReneNulschDE/ha_link2home) v0.2.2 (MIT-Lizenz, siehe LICENSE).

## Änderungen gegenüber dem Original

- `udpapi.py`: lauscht auf allen Adressen, damit auch Rundruf-Antworten ankommen, und sendet vom festen Port 35932.
- `udpapi.py`: ignoriert die eigenen Rundrufe; kein Folgefehler mehr bei Netzwerkfehlern.
- `coordinator.py`: wartet nach der ersten Suche eine Sekunde auf späte Antworten.
