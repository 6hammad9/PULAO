# PULAO

[English](README.md) · **Deutsch**

Zutrittskontrolle für Veranstaltungen und temporäre Orte.

Mit PULAO legt man eine Veranstaltung an, registriert Personen, weist ihnen erlaubte Kontrollpunkte zu und sieht Zutrittsentscheidungen live. Als Kontrollpunkt dienen feste Kameras oder der Browser eines Smartphones.

## Aufbau

- `pulao/`: Oberfläche (React)
- `pulao_backend/`: API (Node.js, Express, MongoDB)
- `pulao_vision/`: Bildverarbeitung (Python, ONNX Runtime): Personen erkennen, verfolgen und mit registrierten Gesichtern vergleichen

## Lokal einrichten

Einstellungen aus den Beispielen anlegen:

```bash
cp pulao/.env.example pulao/.env
cp pulao_backend/.env.example pulao_backend/.env
cp pulao_vision/.env.example pulao_vision/.env
```

Oberfläche starten:

```bash
cd pulao
npm install
npm run dev
```

Backend starten:

```bash
cd pulao_backend
npm install
npm run dev
```

Bildverarbeitung starten:

```powershell
cd pulao_vision
.\start_vision_service.ps1
```

## Datenschutz

PULAO verarbeitet Gesichtsbilder, also biometrische Daten. In der EU sind sie besonders geschützt. Vor einem echten Einsatz braucht es eine Rechtsgrundlage, in der Regel eine ausdrückliche Einwilligung, und klare Löschfristen.

`.env`, hochgeladene Bilder, Erkennungen, Protokolle und Gesichtsdaten gehören nicht in Git und werden absichtlich ignoriert.
