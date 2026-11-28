# Fichada QR · Los Soles

Pantalla de fichada que se abre al escanear el QR de cada servicio. Los datos se guardan en el TABLERO MAESTRO (Google Sheets) a través del script del tablero.

- `index.html`: la pantalla (personal y supervisores).
- `config.js`: link `/exec` del script del tablero.
- `sw.js`: deja la pantalla guardada en el celular para que abra sin señal.

Link de cada QR: `https://<usuario>.github.io/fichada-qr/?servicio=<CÓDIGO>&token=<TOKEN>`
Ingreso de supervisores: `https://<usuario>.github.io/fichada-qr/?modo=supervisor`
