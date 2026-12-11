# Use Cases – Evento Portal

Dieses Dokument beschreibt die fachlichen Anwendungsfälle (Use Cases) des _Evento Portal_. Das Portal integriert verschiedene Schulverwaltungs-Applikationen (_Apps_) in einem einheitlichen Web-Portal (Single Sign-On, Navigation, Mehrsprachigkeit). Die fachliche Logik der _Apps_ selbst (z. B. Präsenzkontrolle, Notenerfassung) liegt **ausserhalb** dieses Systems; das Portal ist für Authentifizierung, rollenbasierte Navigation, Einbettung und Portal-Funktionen (Stellvertretung, Benachrichtigungen, Sprache) zuständig.

Zu jedem Use Case gibt es ein Use-Case-Diagramm (Mermaid): 👤 = primärer Akteur, ⚙️ = sekundärer Akteur/Fremdsystem, Ellipse = Use Case, gestrichelte Pfeile = `include`/`extend`-Beziehungen (Pfeil zeigt vom Basis-Use-Case zum eingebundenen bzw. erweiternden Use Case).

Die Use Cases wurden aus dem Quellcode abgeleitet (`src/utils/auth.ts`, `src/utils/token*.ts`, `src/state/*`, `src/utils/navigation.ts`, `src/settings.ts`, `src/components/**`, `public/scripts/iframe.js`, siehe auch `doc/`).

## Inhaltsverzeichnis

- [Akteure](#akteure)
- [Sachgruppen](#sachgruppen)
- [UC-1 Authentifizierung & Sitzung](#uc-1-authentifizierung--sitzung)
- [UC-2 Navigation & Berechtigungen](#uc-2-navigation--berechtigungen)
- [UC-3 App-Integration](#uc-3-app-integration)
- [UC-4 Stellvertretung](#uc-4-stellvertretung)
- [UC-5 Benachrichtigungen](#uc-5-benachrichtigungen)
- [UC-6 Sprache & Benutzereinstellungen](#uc-6-sprache--benutzereinstellungen)
- [UC-7 Öffentliche Inhalte & Betrieb](#uc-7-öffentliche-inhalte--betrieb)
- [Anhang A: Rollen/Berechtigungen und Navigationseinträge](#anhang-a-rollenberechtigungen-und-navigationseinträge)
- [Anhang B: Hinweise zur Analyse](#anhang-b-hinweise-zur-analyse)

## Akteure

Akteure sind Personen oder Systeme **ausserhalb** des Portals.

### Primäre Akteure

| Akteur                       | Beschreibung                                                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Anonymer Besucher**        | Nicht angemeldete Person, die die öffentlichen Seiten (Kontakt, Rechtliche Hinweise, Impressum) aufruft.                                                                 |
| **Angemeldeter Benutzer**    | Authentifizierte Person der Schule (Oberbegriff für die Rollen unten).                                                                                                   |
| **Lehrperson**               | Rollen `TeacherRole`, `LessonTeacherRole`, `ClassTeacherRole`. Unterricht, Präsenzkontrolle, Absenzen, Noten.                                                            |
| **Lernende/r**               | Rolle `StudentRole`. Eigene Absenzen, Noten, Dossier.                                                                                                                    |
| **Stellvertretung (Person)** | Lehrperson, die für eine andere Lehrperson (Holder) die Stellvertretung ausübt.                                                                                          |
| **Administrator/Leitung**    | Rollen/Rechte wie `SubstituteAdministratorRole`, `AbsenceAdministratorRole`, `SchoolLeaderRole`, `DepartmentLeaderRole`, `PersonRight`, `Registration*`, `Reservations`. |

### Sekundäre (unterstützende) Akteure / Fremdsysteme

| Akteur                       | Beschreibung                                                                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Evento OAuth-Server**      | Identity Provider (Authorization Code Flow mit PKCE, Token-Refresh, Logout, Stellvertretungs-Token).                                                    |
| **Evento REST-API**          | Liefert Instanzinformation, Rollen/Berechtigungen, Stellvertretungen und Benachrichtigungen.                                                            |
| **Integrierte Apps**         | Micro-Frontends im iFrame (webapp-schulverwaltung, Fotoliste, Noteneingabe, Stellvertretung, Kursausschreibung, Raumreservation, Schulleiter-Personen). |
| **Browser / Service Worker** | Browser-Speicher (local-/sessionStorage), Web Locks API (Tab-Koordination), PWA/Service Worker, Online-Status.                                          |

## Sachgruppen

| Nr.  | Sachgruppe                      |
| ---- | ------------------------------- |
| UC-1 | Authentifizierung & Sitzung     |
| UC-2 | Navigation & Berechtigungen     |
| UC-3 | App-Integration                 |
| UC-4 | Stellvertretung                 |
| UC-5 | Benachrichtigungen              |
| UC-6 | Sprache & Benutzereinstellungen |
| UC-7 | Öffentliche Inhalte & Betrieb   |

---

## UC-1 Authentifizierung & Sitzung

### UC-1.01 Anmelden (OAuth 2.0 Authorization Code Flow mit PKCE)

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC101(["UC-1.01 Anmelden"])
    UC103(["UC-1.03 Token erneuern"])
  end
  B --- UC101
  O --- UC101
  UC101 -.->|extend| UC103
```

**Beschreibung:** Ein nicht angemeldeter Benutzer wird zum Evento-Login weitergeleitet und kehrt mit einem Autorisierungscode zurück, der gegen Access-/Refresh-Token getauscht wird.

**Akteure:** Primär: Angemeldeter Benutzer (zukünftig). Sekundär: Evento OAuth-Server.

**Auslöser:** Aufruf des Portals ohne gültiges Refresh-Token für den benötigten Scope, abgelaufenes oder nicht erneuerbares Token.

**Vorbedingungen:**

- `oAuthServer`, `oAuthPrefix`, `oAuthClientId` und `apiServer` sind in `settings.js` konfiguriert.
- Benutzer verfügt über einen gültigen Evento-Account.

**Invarianten:**

- Der `code_verifier` verlässt den Browser nie (nur sessionStorage; an den Server wird nur der `code_challenge` gesendet).
- Tokens sind nie in der URL sichtbar, nachdem die Weiterleitung verarbeitet wurde.

**Nachbedingung / Ergebnis:**

- Access- und Refresh-Token sind im `tokenState` gesetzt und gespeichert (Refresh-Token und Access-Token pro Scope in localStorage; aktuelles Access-Token in sessionStorage unter `CLX.LoginToken`).
- Die Instanz (`instance_id` aus dem Token) ist in localStorage gemerkt.
- Das Portal zeigt Header, Inhalt und Footer.

**Standardablauf:**

1. Das Portal bestimmt Scope (aus URL-Parameter `module` bzw. Home) und Sprache (siehe UC-6.03).
2. Es existiert kein gültiges Refresh-Token → Portal erzeugt `code_verifier`, speichert ihn mit der Redirect-URI im sessionStorage.
3. Portal leitet zum Authorization-Endpoint (instanzspezifisch, falls Instanz bekannt) mit `clientId`, `redirectUrl`, `culture_info`, `application_scope`, `code_challenge(_method)` weiter.
4. Benutzer authentifiziert sich beim OAuth-Server.
5. OAuth-Server leitet mit `code` zurück zum Portal.
6. Portal liest Login-State, tauscht `code` + `code_verifier` gegen Tokens.
7. Portal setzt Tokens, merkt die Instanz und navigiert auf die ursprüngliche Redirect-URI (Sprache, Modul, App-Pfad).

**Alternative Abläufe:**

- 2a. Gültiges Refresh-Token vorhanden, aber kein passendes Access-Token → siehe UC-1.03.
- 6a. Kein Login-State im sessionStorage oder kein `code` → kein Tausch; es wird mit UC-1.02/UC-1.03 fortgefahren.
- 6b. Tausch schlägt fehl (Fehler vom OAuth-Server) → Anmeldung ist nicht abgeschlossen; Portal rendert keine Inhalte (Fehlschlag).

---

### UC-1.02 Token für Scope/Sprache aktivieren

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC102(["UC-1.02 Token für Scope/Sprache aktivieren"])
    UC101(["UC-1.01 Anmelden"])
    UC103(["UC-1.03 Token erneuern"])
  end
  B --- UC102
  O --- UC102
  UC102 -.->|extend| UC103
  UC102 -.->|extend| UC101
```

**Beschreibung:** Beim Wechsel der App (anderer OAuth-Scope) oder der Sprache stellt das Portal sicher, dass ein passendes Access-Token als «aktuell» gesetzt ist.

**Akteure:** Angemeldeter Benutzer; sekundär: Evento OAuth-Server.

**Auslöser:** Start des Portals, Navigation zu einer App mit anderem Scope (`Tutoring`, `NG`, `Public`), Sprachwechsel.

**Vorbedingungen:** Benutzer ist angemeldet (sonst UC-1.01).

**Invarianten:** Refresh-Tokens anderer Scopes bleiben gültig/unverändert.

**Nachbedingung / Ergebnis:** `tokenState.accessToken` entspricht Scope und Sprache der aktuellen App.

**Standardablauf:**

1. Portal prüft, ob das aktuelle Access-Token (sessionStorage) zu Scope und Sprache passt und nicht abgelaufen ist → fertig.
2. Andernfalls sucht es das pro Scope zwischengespeicherte Access-Token (localStorage); passt es, wird es als aktuell gesetzt (inkl. zugehörigem Refresh-Token).
3. Andernfalls wird das Access-Token geleert und per UC-1.03 erneuert.

**Alternative Abläufe:**

- 1a. Refresh-Token für den Scope fehlt oder ist abgelaufen → Weiterleitung zum Login (UC-1.01).
- Solange der Token-Scope nicht zum App-Scope passt, rendert der Inhaltsbereich nichts (verhindert 403-Anfragen).
- Nach Initialisierung: stimmt der Token-Scope nicht mit dem Scope der aktuellen App überein (z. B. weil der Benutzer keinen Zugriff auf das Zielmodul hat und auf Home umgeleitet wurde), wird das passende Token aktiviert (Issue #106).

---

### UC-1.03 Token erneuern (Refresh)

```mermaid
flowchart LR
  Sys["👤 System (Portal-Timer)"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC103(["UC-1.03 Token erneuern"])
    UC101(["UC-1.01 Anmelden"])
  end
  Sys --- UC103
  O --- UC103
  UC103 -.->|extend: Erneuerung fehlgeschlagen| UC101
```

**Beschreibung:** Ein Refresh-/Access-Token-Paar wird mit dem Refresh-Token erneuert (Token Rotation).

**Akteure:** System (Portal-Timer); sekundär: Evento OAuth-Server.

**Auslöser:** Fehlendes Access-Token für Scope/Sprache, oder Ablauf-Timer eines Tokens.

**Vorbedingungen:** Instanz ist bekannt und ein Refresh-Token für den Scope existiert.

**Invarianten:** Altes Token-Paar wird durch Rotation ungültig, Tokens anderer Scopes bleiben gültig.

**Nachbedingung / Ergebnis:** Neue Tokens sind in `tokenState` und im Speicher abgelegt; Ablauf-Timer sind neu geplant.

**Standardablauf:**

1. Portal sendet `grant_type=refresh_token` mit Scope und Sprache an `/Authorization/{instance}/Token`.
2. Es empfängt neue Access-/Refresh-Token.
3. Portal setzt beide im `tokenState`; abhängige Logik (Navigation, Timer) wird benachrichtigt.

**Alternative Abläufe:**

- 1a. Kein Refresh-Token/keine Instanz vorhanden → Weiterleitung zum Login (UC-1.01).
- 2a. Erneuerung schlägt fehl → Weiterleitung zum Login (UC-1.01).

---

### UC-1.04 Token automatisch vor Ablauf erneuern (Multi-Tab)

```mermaid
flowchart LR
  Sys["👤 System"]
  Br["⚙️ Browser (Web Locks API)"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC104(["UC-1.04 Token automatisch erneuern"])
    UC103(["UC-1.03 Token erneuern"])
  end
  Sys --- UC104
  Br --- UC104
  O --- UC104
  UC104 -.->|include| UC103
```

**Beschreibung:** Portal erneuert Access- und Refresh-Token kurz vor Ablauf; bei mehreren Tabs erneuert nur ein Tab.

**Akteure:** System; sekundär: Browser (Web Locks API), Evento OAuth-Server.

**Auslöser:** Ein Timer läuft kurz (10 s) vor Ablauf des aktuellen Access- bzw. Refresh-Tokens ab.

**Vorbedingungen:** Gültiges, noch nicht abgelaufenes Token ist gesetzt.

**Invarianten:**

- Pro Scope wird ein Token nur von einem Tab gleichzeitig erneuert (Lock `bkdTokenRenewal_{scope}`).
- Kein Erneuerungs-Loop bei Tokens, die bereits fast abgelaufen empfangen werden (Timer wartet bis zum tatsächlichen Ablauf + 1 s).

**Nachbedingung / Ergebnis:** Alle Tabs verwenden das erneuerte Token.

**Standardablauf:**

1. Timer löst aus; der Tab erwirbt das Lock für den Scope.
2. Er liest das gespeicherte Token; ist es (fast) abgelaufen, erneuert er es (UC-1.03).
3. Der Timer wird mit dem neuen Token neu geplant.

**Alternative Abläufe:**

- 2a. Ein anderer Tab hat bereits erneuert (gespeichertes Token ist noch gültig) → Tab übernimmt das gespeicherte Token ohne Anfrage.
- Bereits abgelaufene Tokens werden nicht per Timer geplant (Behandlung in UC-1.02).

---

### UC-1.05 Abmelden

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC105(["UC-1.05 Abmelden"])
    UC101(["UC-1.01 Anmelden"])
  end
  B --- UC105
  O --- UC105
  UC105 -.->|include: Redirect zum Login| UC101
```

**Beschreibung:** Benutzer meldet sich ab; alle Tokens werden gelöscht und er wird zum Login weitergeleitet.

**Akteure:** Angemeldeter Benutzer; sekundär: Evento OAuth-Server.

**Auslöser:** Klick auf «Logout» im Benutzermenü (Desktop oder Mobile).

**Vorbedingungen:** Benutzer ist angemeldet, Instanz und aktuelles Token (inkl. Scope/Sprache) sind bekannt.

**Invarianten:** Nach dem Logout verbleiben keine Tokens im Browser-Speicher.

**Nachbedingung / Ergebnis:** Alle Access-/Refresh-Tokens (alle Scopes) und Ablauf-Timer sind entfernt; der Benutzer befindet sich im Login, der nach erneuter Anmeldung auf Home landet.

**Standardablauf:**

1. Portal sendet Logout-Request mit dem Access-Token an `/Authorization/{instance}/Logout`.
2. Portal löscht alle Tokens und stoppt Erneuerungs-Timer.
3. Portal leitet mit Scope/Sprache des letzten Tokens zum Login weiter; Redirect-Ziel ist Home.

**Alternative Abläufe:**

- 1a. Die API antwortet mit HTML (JSON-Syntaxfehler) → Fehler wird ignoriert, Ablauf wird fortgesetzt (Schritte 2–3).
- 1b. Anderer Fehler → Fehler wird weitergereicht; Tokens werden dennoch gelöscht (Schritte 2–3 im `finally`).
- Kein Token/Scope/Locale vorhanden → keine Aktion.

---

## UC-2 Navigation & Berechtigungen

### UC-2.01 Rollenbasierte Navigation anzeigen

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  API["⚙️ Evento REST-API"]
  subgraph S["Evento Portal"]
    UC201(["UC-2.01 Rollenbasierte Navigation anzeigen"])
    UC402(["UC-4.02 Stellvertretung starten"])
  end
  B --- UC201
  API --- UC201
  UC402 -.->|extend: Rollen der vertretenen Person| UC201
```

**Beschreibung:** Das Portal zeigt nur jene Navigationsgruppen und -einträge, für die der Benutzer die erforderlichen Rollen/Berechtigungen hat.

**Akteure:** Angemeldeter Benutzer; sekundär: Evento REST-API.

**Auslöser:** Portal-Initialisierung, Wechsel der Rollen/Sprache, Wechsel des Access-Tokens (z. B. Stellvertretung).

**Vorbedingungen:** Benutzer ist angemeldet; Instanz-ID im Token vorhanden.

**Invarianten:**

- Footer- und «ungruppierte» Einträge (Home, Mein Profil, Einstellungen, Fotoliste, Noteneingabe) werden bei der Auflösung nicht gefiltert.
- Gruppen ohne sichtbare Einträge werden nicht angezeigt.

**Nachbedingung / Ergebnis:** `portalState.navigation` enthält nur erlaubte Gruppen/Einträge (siehe Anhang A).

**Standardablauf:**

1. Portal lädt Rollen und Berechtigungen (`/UserSettings/?expand=AccessInfo`).
2. Pro Eintrag prüft es: Instanz-Einschränkung (`deniedInstanceIds`) und mind. eine passende Rolle/Berechtigung aus `allowedRolesOrPermissions` (`null` = für alle).
3. Erlaubte Einträge werden nach Gruppen (Unterricht, Absenzen, Aus-/Weiterbildung, Angebote, Administration) in der Navigation dargestellt (Desktop-Dropdowns, Mobile-Menü).

**Alternative Abläufe:**

- 1a. Während einer aktiven Stellvertretung werden anstelle der eigenen Rollen die `holder_roles` aus dem Token verwendet (siehe UC-4.02).
- 1b. Rollen-Laden schlägt fehl → keine Navigation (nicht dokumentierter Fehlerpfad).

---

### UC-2.02 Zu einem Navigationseintrag navigieren

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  subgraph S["Evento Portal"]
    UC202(["UC-2.02 Zu Navigationseintrag navigieren"])
    UC102(["UC-1.02 Token für Scope/Sprache aktivieren"])
    UC301(["UC-3.01 App im iFrame darstellen"])
  end
  B --- UC202
  UC202 -.->|include| UC301
  UC202 -.->|extend: Scope-Wechsel| UC102
```

**Beschreibung:** Benutzer wählt einen Eintrag; Portal aktualisiert URL, Titel, App und – falls nötig – Token-Scope.

**Akteure:** Angemeldeter Benutzer.

**Auslöser:** Klick auf Navigationseintrag, Logo (Home), Benutzermenü (Mein Profil, Einstellungen) oder Footer-Link.

**Vorbedingungen:** Benutzer ist angemeldet.

**Invarianten:** Navigation erfolgt ohne vollständigen Seitenreload; die Sprache bleibt erhalten.

**Nachbedingung / Ergebnis:** URL (`?locale=…&module=…#/pfad`), Dokumenttitel (`Eintrag ― Instanzname`) und eingebettete App entsprechen dem gewählten Eintrag.

**Standardablauf:**

1. Benutzer klickt einen Eintrag; `navigationItemKey` wird gesetzt.
2. Portal bestimmt Eintrag, Gruppe und App; setzt den App-Pfad (`appPath`) auf den Standardpfad des Eintrags, ausser der Benutzer befindet sich bereits innerhalb des Moduls.
3. Bei geändertem Scope wird das passende Token aktiviert (UC-1.02).
4. Der Dokumenttitel wird aktualisiert, die App wird geladen (UC-3.01).

**Alternative Abläufe:**

- 1a. Unbekannter oder nicht erlaubter `module`-Parameter → Umleitung auf Home.
- 1b. Direktaufruf mit App-Pfad im URL-Hash → Pfad wird als Start-Pfad übernommen, sofern er zum Eintrag passt.
- 2a. Der Eintrag wird über die am längsten passende `appPath` bestimmt (spezifischere Module gewinnen, z. B. `/events/study-courses` vor `/events`).

---

### UC-2.03 Deep-Link / Browser-Navigation nach Login

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC203(["UC-2.03 Deep-Link / Browser-Navigation"])
    UC101(["UC-1.01 Anmelden"])
  end
  B --- UC203
  O --- UC203
  UC203 -.->|include: Rückkehr nach Login| UC101
```

**Beschreibung:** Nach dem Login wird der Benutzer auf das ursprünglich angeforderte Modul (inkl. Sprache und App-Pfad) zurückgeführt.

**Akteure:** Angemeldeter Benutzer; sekundär: Evento OAuth-Server.

**Auslöser:** Rückkehr vom OAuth-Server (UC-1.01), URL-Hash-Änderung (Back/Forward).

**Vorbedingungen:** Redirect-URI im Login-State oder geänderter URL-Hash.

**Invarianten:** Nicht verwendete Query-Parameter werden aus der URL entfernt (nur `locale`, `module` bleiben).

**Nachbedingung / Ergebnis:** Portal-State (Sprache, Modul, App-Pfad) entspricht der Ziel-URL.

**Standardablauf:**

1. Portal wartet, bis die Initialisierung abgeschlossen ist.
2. Es entfernt unbenutzte Query-Parameter und setzt Sprache, Modul, App-Pfad aus der URL.
3. Bei Hash-Änderung im Browser wird der App-Pfad im iFrame aktualisiert.

**Alternative Abläufe:**

- 2a. Kein `module`-Parameter → Home.
- 2b. Hash ist leer (`#`, `#/`) oder passt nicht zum Eintrag → Standardpfad des Eintrags.

---

## UC-3 App-Integration

### UC-3.01 Fachapplikation im iFrame darstellen

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  App["⚙️ Integrierte App"]
  subgraph S["Evento Portal"]
    UC301(["UC-3.01 App im iFrame darstellen"])
    UC704(["UC-7.04 Offline-Hinweis"])
  end
  B --- UC301
  App --- UC301
  UC301 -.->|extend: offline| UC704
```

**Beschreibung:** Die zum Navigationseintrag gehörende App wird in einem iFrame geladen; das Portal liefert Überschrift und Layout.

**Akteure:** Angemeldeter Benutzer; sekundär: Integrierte Apps.

**Auslöser:** Auswahl eines Navigationseintrags (UC-2.02) oder Portalstart.

**Vorbedingungen:**

- Das aktive Token hat den Scope der App.
- Das Gerät ist online.

**Invarianten:** Beim App-Wechsel wird das iFrame samt Skripten vollständig ersetzt (`keyed`).

**Nachbedingung / Ergebnis:** Die App läuft im iFrame (`/{root}{appPath}`) mit Portal-Padding; je nach App rendert das Portal einen H1 mit dem Eintragsnamen.

**Standardablauf:**

1. Portal prüft Scope des Tokens gegen den App-Scope.
2. Es rendert optional die H1-Überschrift (Apps mit `heading: true`).
3. Es rendert das iFrame und injiziert horizontales/unteres Padding in das App-Dokument.
4. Die App liest das Access-Token aus dem sessionStorage (`CLX.LoginToken`) und ruft die Evento-API auf.

**Alternative Abläufe:**

- 1a. Scope passt nicht → leerer Inhalt, bis das richtige Token aktiviert wurde.
- 1b. Offline → siehe UC-7.04.
- Footer-Einträge (App `footer`) werden nicht im iFrame, sondern als Portal-Komponenten gerendert.

---

### UC-3.02 URL-Synchronisation zwischen Portal und App

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  App["⚙️ Integrierte App"]
  subgraph S["Evento Portal"]
    UC302(["UC-3.02 URL-Synchronisation"])
  end
  B --- UC302
  App --- UC302
```

**Beschreibung:** Hash-Routing der App und URL des Portals werden bidirektional synchronisiert.

**Akteure:** Integrierte App; Angemeldeter Benutzer.

**Auslöser:** `pushState`, `replaceState` oder `hashchange` in der App; Hash-Änderung im Portal.

**Vorbedingungen:** Die App bindet `iframe.js` ein; Nachrichten stammen vom gleichen Origin.

**Invarianten:** Nachrichten anderer Origins werden ignoriert.

**Nachbedingung / Ergebnis:** Browser-URL-Hash und Navigationszustand spiegeln den App-Zustand.

**Standardablauf:**

1. `iframe.js` meldet `bkdAppPushState` / `bkdAppReplaceState` / `bkdAppHashChange` an das Portal.
2. Portal aktualisiert den URL-Hash (push bzw. replace).
3. Wechselt die App in ein Modul eines anderen Navigationseintrags, wird der aktive Eintrag angepasst, ohne die App neu zu laden.

**Alternative Abläufe:**

- 3a. Gleicher Eintrag → nur der `appPath` wird aktualisiert.
- Benutzer ändert den Hash im Browser → Portal aktualisiert den iFrame-Pfad.

---

### UC-3.03 iFrame-Grösse anpassen

```mermaid
flowchart LR
  App["⚙️ Integrierte App"]
  subgraph S["Evento Portal"]
    UC303(["UC-3.03 iFrame-Grösse anpassen"])
  end
  App --- UC303
```

**Beschreibung:** Die iFrame-Höhe folgt dem Inhalt der App, damit kein innerer Scrollbalken entsteht.

**Akteure:** Integrierte App.

**Auslöser:** Höhenänderung des App-Dokuments (inkl. absolut positionierter Elemente).

**Vorbedingungen:** App bindet `iframe.js` ein.

**Invarianten:** Programmatisches Scrollen der App wirkt auf das Portal-Fenster.

**Nachbedingung / Ergebnis:** Das iFrame hat die Höhe des App-Inhalts.

**Standardablauf:**

1. `iframe.js` erkennt Höhenänderungen (ResizeObserver/MutationObserver).
2. Es sendet `bkdAppResize` mit der neuen Höhe.
3. Portal setzt die Höhe des iFrames.

**Alternative Abläufe:** keine (Nachrichten fremder Origins werden verworfen).

---

## UC-4 Stellvertretung

### UC-4.01 Verfügbare Stellvertretungen anzeigen

```mermaid
flowchart LR
  L["👤 Lehrperson"]
  API["⚙️ Evento REST-API"]
  subgraph S["Evento Portal"]
    UC401(["UC-4.01 Verfügbare Stellvertretungen anzeigen"])
  end
  L --- UC401
  API --- UC401
```

**Beschreibung:** Eine Lehrperson sieht im Header, für welche Lehrpersonen sie aktuell eine Stellvertretung ausüben darf.

**Akteure:** Lehrperson; sekundär: Evento REST-API.

**Auslöser:** Anzeige des Headers (Service-Navigation).

**Vorbedingungen:**

- Benutzer ist angemeldet.
- Aktuelle App hat den Scope `Tutoring` (Restriktion von SLH, Issue #206).
- Es existiert mindestens eine aktuelle Stellvertretung.

**Invarianten:** Stellvertretungen mit Beginn in der Zukunft werden nie angeboten.

**Nachbedingung / Ergebnis:** Der Schalter «Stellvertretung ausüben» (bzw. Name des vertretenen Lehrers) ist sichtbar, die Liste ist nach Name der vertretenen Person sortiert.

**Standardablauf:**

1. Portal lädt `/TeacherSubstitutions/current`.
2. Es filtert Einträge mit `DateFrom` in der Zukunft aus und sortiert nach `Holder`.
3. Es bestimmt anhand des Token-Claims `substitution_id` die aktive Stellvertretung und markiert sie.

**Alternative Abläufe:**

- 1a. Scope ≠ `Tutoring` oder keine Stellvertretungen → Schalter wird nicht angezeigt.

---

### UC-4.02 Stellvertretung starten

```mermaid
flowchart LR
  V["👤 Stellvertretung (Person)"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC402(["UC-4.02 Stellvertretung starten"])
    UC401(["UC-4.01 Verfügbare Stellvertretungen anzeigen"])
    UC201(["UC-2.01 Rollenbasierte Navigation anzeigen"])
  end
  V --- UC402
  O --- UC402
  UC402 -.->|include| UC401
  UC402 -.->|include: Navigation neu aufbauen| UC201
```

**Beschreibung:** Die Lehrperson übernimmt die Rolle einer vertretenen Person und erhält dafür ein Token mit deren Rollen/Berechtigungen.

**Akteure:** Stellvertretung (Person); sekundär: Evento OAuth-Server.

**Auslöser:** Auswahl einer Person im Dropdown «Stellvertretung ausüben».

**Vorbedingungen:** UC-4.01 erfüllt; keine Stellvertretung aktiv.

**Invarianten:** Es kann nur eine Stellvertretung gleichzeitig aktiv sein.

**Nachbedingung / Ergebnis:** Portal arbeitet mit einem Token mit `substitution_id` und `holder_roles`; Navigation zeigt die Einträge der vertretenen Person; der Schalter ist rot hervorgehoben und zeigt deren Namen.

**Standardablauf:**

1. Benutzer wählt eine Person; Dropdown schliesst.
2. Portal sendet per Formular-POST an `/Authorization/Substitutions/{id}/start` das Access-Token und die Home-URL als `redirect_uri`.
3. OAuth-Server leitet mit `access_token`, `expires_in`, `refresh_token` in der URL zurück.
4. Portal übernimmt die Tokens und entfernt sie aus der URL (im iFrame-Fall wird die Eltern-URL ersetzt).
5. Navigation wird aus den `holder_roles` neu aufgebaut.

**Alternative Abläufe:**

- 1a. Es ist bereits eine Stellvertretung aktiv → keine Aktion.

---

### UC-4.03 Stellvertretung beenden

```mermaid
flowchart LR
  V["👤 Stellvertretung (Person)"]
  O["⚙️ Evento OAuth-Server"]
  subgraph S["Evento Portal"]
    UC403(["UC-4.03 Stellvertretung beenden"])
    UC201(["UC-2.01 Rollenbasierte Navigation anzeigen"])
  end
  V --- UC403
  O --- UC403
  UC403 -.->|include: eigene Rollen wiederherstellen| UC201
```

**Beschreibung:** Die Lehrperson beendet die Stellvertretung und arbeitet wieder mit eigenen Rollen.

**Akteure:** Stellvertretung (Person); sekundär: Evento OAuth-Server.

**Auslöser:** Klick auf den aktiven Stellvertretungs-Schalter (Desktop) bzw. «beenden» im Dropdown (kleine Bildschirme).

**Vorbedingungen:** Eine Stellvertretung ist aktiv.

**Invarianten:** Eigene Rollen/Berechtigungen werden wiederhergestellt.

**Nachbedingung / Ergebnis:** Token ohne Substitutionsdaten; Navigation zeigt wieder die eigenen Einträge.

**Standardablauf:**

1. Benutzer löst «Beenden» aus.
2. Portal sendet POST an `/Authorization/Substitutions/{id}/stop` mit Access-Token und Home-URL.
3. Rücksprung und Token-Übernahme wie in UC-4.02 (Schritte 3–5).

**Alternative Abläufe:**

- 1a. Keine Stellvertretung aktiv → keine Aktion.
- Auf grossen Bildschirmen beendet der Klick auf den Schalter direkt; sonst öffnet er das Dropdown.

---

## UC-5 Benachrichtigungen

### UC-5.01 Benachrichtigungen anzeigen

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  API["⚙️ Evento REST-API"]
  subgraph S["Evento Portal"]
    UC501(["UC-5.01 Benachrichtigungen anzeigen"])
  end
  B --- UC501
  API --- UC501
```

**Beschreibung:** Das Portal zeigt die Anzahl und den Inhalt der Benachrichtigungen im Header und aktualisiert sie periodisch.

**Akteure:** Angemeldeter Benutzer; sekundär: Evento REST-API (z. B. Systeme, die Benachrichtigungen in die User-Settings schreiben).

**Auslöser:** Anzeige des Headers; Ablauf des Refresh-Intervalls (`notificationRefreshTime`, Standard 30 s).

**Vorbedingungen:** Benutzer ist angemeldet.

**Invarianten:** HTML in Betreff/Text wird bereinigt (DOMPurify-Whitelist: `br, div, span, a, ul, ol, li, sup, sub, code, cite`; Attribute `style`, `href`).

**Nachbedingung / Ergebnis:** Zähler (rotes Badge) und Liste entsprechen den gespeicherten Benachrichtigungen.

**Standardablauf:**

1. Portal lädt `/UserSettings/Cst` und liest den Eintrag `notificationData` (JSON-Liste aus `id`, `subject`, `body`).
2. Es zeigt die Anzahl als Badge.
3. Benutzer öffnet das Dropdown und sieht die bereinigten Benachrichtigungen.

**Alternative Abläufe:**

- 1a. Ladefehler → Dropdown zeigt «Fehler beim Laden der Benachrichtigungen».
- 1b. Ladevorgang läuft → Lade-Indikator.
- 3a. Keine Einträge → «Keine Benachrichtigungen».
- Ungültige Konfiguration von `notificationRefreshTime` → Standardwert 30 s.

---

### UC-5.02 Benachrichtigung löschen

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  API["⚙️ Evento REST-API"]
  subgraph S["Evento Portal"]
    UC502(["UC-5.02 Benachrichtigung löschen"])
    UC501(["UC-5.01 Benachrichtigungen anzeigen"])
  end
  B --- UC502
  API --- UC502
  UC502 -.->|include| UC501
```

**Beschreibung:** Eine einzelne Benachrichtigung oder alle werden entfernt.

**Akteure:** Angemeldeter Benutzer; sekundär: Evento REST-API.

**Auslöser:** Klick auf «Löschen» bei einer Benachrichtigung bzw. «Alle löschen».

**Vorbedingungen:** Benachrichtigungen sind geladen.

**Invarianten:** Nicht gelöschte Benachrichtigungen bleiben unverändert.

**Nachbedingung / Ergebnis:** Die verbleibende Liste ist per `PATCH /UserSettings/Cst` gespeichert und in der Anzeige aktualisiert.

**Standardablauf:**

1. Benutzer löscht eine (oder alle) Benachrichtigung(en).
2. Portal filtert die Liste lokal und aktualisiert die Anzeige.
3. Portal sendet die verbleibende Liste an die API.

**Alternative Abläufe:** Die Anzeige wird optimistisch aktualisiert; ein Fehler beim Speichern wird nicht behandelt (siehe Anhang B).

---

## UC-6 Sprache & Benutzereinstellungen

### UC-6.01 Sprache wechseln

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  A["👤 Anonymer Besucher"]
  subgraph S["Evento Portal"]
    UC601(["UC-6.01 Sprache wechseln"])
    UC602(["UC-6.02 Erlaubte Sprachen berücksichtigen"])
    UC102(["UC-1.02 Token für Scope/Sprache aktivieren"])
  end
  B --- UC601
  A --- UC601
  UC601 -.->|include| UC602
  UC601 -.->|include| UC102
```

**Beschreibung:** Benutzer wechselt die Oberflächensprache (de-CH, fr-CH).

**Akteure:** Angemeldeter Benutzer / Anonymer Besucher.

**Auslöser:** Klick auf Sprachumschalter (DE/FR).

**Vorbedingungen:** Sprache ist in der Instanz erlaubt (UC-6.02).

**Invarianten:** Das aktuelle Modul bleibt erhalten.

**Nachbedingung / Ergebnis:** Portal-Texte, `<html lang>`, URL-Parameter `locale` und gespeicherte Sprache (`uiCulture`) sind aktualisiert; ein Token in der neuen Sprache ist aktiv.

**Standardablauf:**

1. Benutzer wählt die Sprache.
2. Portal lädt die Übersetzungen, setzt `lang` und URL-Parameter.
3. Es speichert die Sprache für Legacy-Apps und aktiviert ein Token mit der neuen `culture_info` (UC-1.02).
4. Die App im iFrame übernimmt die Sprache (`iframe.js`).

**Alternative Abläufe:**

- 3a. Kein Token in der neuen Sprache und kein Refresh möglich → Login mit der neuen Sprache (UC-1.01).
- 2a. Laden der Übersetzung wird durch einen Redirect unterbrochen → Warnung, kein Abbruch.

---

### UC-6.02 Erlaubte Sprachen der Instanz berücksichtigen

```mermaid
flowchart LR
  Sys["👤 System"]
  API["⚙️ Evento REST-API"]
  subgraph S["Evento Portal"]
    UC602(["UC-6.02 Erlaubte Sprachen berücksichtigen"])
  end
  Sys --- UC602
  API --- UC602
```

**Beschreibung:** Unterstützt eine Instanz nur bestimmte Sprachen, fällt das Portal auf eine erlaubte Sprache zurück.

**Akteure:** System; sekundär: Evento REST-API.

**Auslöser:** Portal-Initialisierung / Sprachänderung.

**Vorbedingungen:** Benutzer ist angemeldet.

**Invarianten:** Die Sprache bleibt immer eine der unterstützten Locales.

**Nachbedingung / Ergebnis:** Aktive Sprache ∈ `allowedLocales`; Instanzname (`Evento | {Instanzname}`) wird als Titel angezeigt.

**Standardablauf:**

1. Portal lädt `/Configurations/SchoolAppNavigation` (`instanceName`, `guiLanguage`).
2. Ist die aktive Sprache nicht erlaubt, wird die erste erlaubte Sprache gesetzt.

**Alternative Abläufe:**

- 1a. Laden schlägt fehl → Warnung, Standardverhalten (alle Sprachen).

---

### UC-6.03 Initiale Sprache ermitteln

```mermaid
flowchart LR
  A["👤 Anonymer Besucher"]
  B["👤 Angemeldeter Benutzer"]
  Br["⚙️ Browser"]
  subgraph S["Evento Portal"]
    UC603(["UC-6.03 Initiale Sprache ermitteln"])
  end
  A --- UC603
  B --- UC603
  Br --- UC603
```

**Beschreibung:** Beim Start wird die Sprache nach definierter Priorität bestimmt.

**Akteure:** Anonymer Besucher / Angemeldeter Benutzer; Browser.

**Auslöser:** Portalstart.

**Vorbedingungen:** keine

**Invarianten:** Es wird nur eine unterstützte Sprache gewählt.

**Nachbedingung / Ergebnis:** Initiale Sprache steht fest.

**Standardablauf:**

1. Prüfe URL-Parameter `locale`.
2. Sonst: Redirect-URI aus dem Login-State (Rückkehr vom OAuth-Login).
3. Sonst: Sprache des zuletzt verwendeten Access-Tokens.
4. Sonst: Browser-Sprache; sonst Quellsprache `de-CH`.

**Alternative Abläufe:** Ungültige Werte werden übersprungen (weiter beim nächsten Schritt).

---

### UC-6.04 Benutzermenü verwenden

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  subgraph S["Evento Portal"]
    UC604(["UC-6.04 Benutzermenü verwenden"])
    UC202(["UC-2.02 Zu Navigationseintrag navigieren"])
    UC105(["UC-1.05 Abmelden"])
  end
  B --- UC604
  UC604 -.->|extend: Profil/Einstellungen| UC202
  UC604 -.->|extend: Logout| UC105
```

**Beschreibung:** Das Benutzermenü bietet Zugriff auf Profil, Einstellungen, Video-Tutorials und Logout.

**Akteure:** Angemeldeter Benutzer.

**Auslöser:** Klick auf das Einstellungs-Symbol (Desktop) oder das Mobile-Menü.

**Vorbedingungen:** Benutzer ist angemeldet.

**Invarianten:** Menü ist per Tastatur bedienbar (Dropdown-Controller).

**Nachbedingung / Ergebnis:** Ziel wurde aufgerufen.

**Standardablauf:**

1. Benutzer öffnet das Menü.
2. Wählt «Mein Profil» / «Einstellungen» → Navigation (UC-2.02).
3. «Video-Tutorials» öffnet die sprachabhängige YouTube-Playlist (de/fr) in neuem Tab.
4. «Logout» → UC-1.05.

**Alternative Abläufe:** Schliessen per Klick ausserhalb/Escape bricht ab.

---

### UC-6.05 Mobile Navigation verwenden

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  subgraph S["Evento Portal"]
    UC605(["UC-6.05 Mobile Navigation verwenden"])
    UC202(["UC-2.02 Zu Navigationseintrag navigieren"])
    UC604(["UC-6.04 Benutzermenü verwenden"])
    UC601(["UC-6.01 Sprache wechseln"])
  end
  B --- UC605
  UC605 -.->|extend| UC202
  UC605 -.->|extend| UC604
  UC605 -.->|extend| UC601
```

**Beschreibung:** Auf kleinen Bildschirmen sind Navigation, Sprache und Benutzermenü in einem Hamburger-Menü gebündelt.

**Akteure:** Angemeldeter Benutzer.

**Auslöser:** Klick auf Hamburger-Symbol.

**Vorbedingungen:** Bildschirmbreite ≤ 1200 px.

**Invarianten:** Es werden dieselben (gefilterten) Einträge wie auf Desktop angezeigt.

**Nachbedingung / Ergebnis:** Gewählter Eintrag ist geöffnet, Menü geschlossen.

**Standardablauf:**

1. Benutzer öffnet das Menü und klappt Gruppen auf.
2. Wählt einen Eintrag, einen Benutzermenü-Eintrag oder eine Sprache → entsprechende UCs (UC-2.02, UC-6.04, UC-6.01).

**Alternative Abläufe:** Menü wird ohne Auswahl geschlossen.

---

## UC-7 Öffentliche Inhalte & Betrieb

### UC-7.01 Öffentliche Seiten ohne Login anzeigen

```mermaid
flowchart LR
  A["👤 Anonymer Besucher"]
  O["⚙️ Evento OAuth-Server (verlinkt)"]
  subgraph S["Evento Portal"]
    UC701(["UC-7.01 Öffentliche Seiten ohne Login anzeigen"])
    UC603(["UC-6.03 Initiale Sprache ermitteln"])
  end
  A --- UC701
  O --- UC701
  UC701 -.->|include| UC603
```

**Beschreibung:** Kontakt, Rechtliche Hinweise und Impressum sind unter `/unrestricted/` ohne Anmeldung abrufbar (z. B. vom Footer der OAuth-Login-Seite).

**Akteure:** Anonymer Besucher; sekundär: Evento OAuth-Server (verlinkt).

**Auslöser:** Aufruf von `/unrestricted/?locale=…&module=contact|legal|imprint`.

**Vorbedingungen:** keine

**Invarianten:** Es wird weder ein Login gestartet noch Token-Erneuerung ausgeführt; keine Navigation/Service-Menü.

**Nachbedingung / Ergebnis:** Statischer, übersetzter Inhalt ist sichtbar.

**Standardablauf:**

1. Besucher ruft die URL auf.
2. Portal (unrestricted) bestimmt die Sprache und rendert Header, Inhalt und Footer.

**Alternative Abläufe:** Unbekanntes Modul → leerer Inhalt.

---

### UC-7.02 Footer-Seiten im Portal aufrufen

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  subgraph S["Evento Portal"]
    UC702(["UC-7.02 Footer-Seiten aufrufen"])
    UC202(["UC-2.02 Zu Navigationseintrag navigieren"])
  end
  B --- UC702
  UC702 -.->|include| UC202
```

**Beschreibung:** Angemeldete Benutzer rufen Kontakt, Rechtliche Hinweise oder Impressum im Portal (nicht im iFrame) auf.

**Akteure:** Angemeldeter Benutzer.

**Auslöser:** Klick auf Footer-Link.

**Vorbedingungen:** Benutzer ist angemeldet.

**Invarianten:** Footer-Einträge sind immer sichtbar (nicht rollenabhängig; Scope `Public`).

**Nachbedingung / Ergebnis:** Der Inhalt wird als Portal-Komponente dargestellt.

**Standardablauf:**

1. Benutzer klickt Footer-Link → Navigation (UC-2.02) mit `module=contact|legal|imprint`.
2. Inhaltsbereich rendert die zugehörige Komponente.

**Alternative Abläufe:** Keine.

---

### UC-7.03 Portal als Progressive Web App installieren

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  SW["⚙️ Browser / Service Worker"]
  subgraph S["Evento Portal"]
    UC703(["UC-7.03 Als PWA installieren"])
  end
  B --- UC703
  SW --- UC703
```

**Beschreibung:** Das Portal ist installierbar; der Service Worker cached die Portal-Shell (nicht die Apps).

**Akteure:** Angemeldeter Benutzer; Browser/Service Worker.

**Auslöser:** Installation durch Benutzer / Aufruf des Portals.

**Vorbedingungen:** Auslieferung über HTTPS.

**Invarianten:** App-Dateien in `public/apps` werden nicht vorgecacht.

**Nachbedingung / Ergebnis:** Portal ist als App startbar.

**Standardablauf:**

1. Browser lädt Web-Manifest und Service Worker.
2. Service Worker cached Shell-Assets.
3. Benutzer installiert das Portal.

**Alternative Abläufe:** Keine Unterstützung durch Browser → normale Webnutzung.

---

### UC-7.04 Offline-Hinweis und automatischer Reload

```mermaid
flowchart LR
  B["👤 Angemeldeter Benutzer"]
  Br["⚙️ Browser (Online-Status)"]
  subgraph S["Evento Portal"]
    UC704(["UC-7.04 Offline-Hinweis und Reload"])
  end
  B --- UC704
  Br --- UC704
```

**Beschreibung:** Ohne Internetverbindung zeigt das Portal einen Hinweis statt der App und lädt bei Rückkehr der Verbindung neu.

**Akteure:** Angemeldeter Benutzer; Browser.

**Auslöser:** `navigator.onLine = false` bzw. `online`-Ereignis.

**Vorbedingungen:** Portal-Shell ist geladen.

**Invarianten:** Es werden keine App-Inhalte offline angezeigt.

**Nachbedingung / Ergebnis:** Online: App wird geladen.

**Standardablauf:**

1. Portal erkennt Offline-Status und zeigt «Offline – Keine Verbindung vorhanden.».
2. Verbindung kehrt zurück → Portal lädt die Seite neu.

**Alternative Abläufe:** Wurde offline nicht gerendert, erfolgt kein Reload.

---

## Anhang A: Rollen/Berechtigungen und Navigationseinträge

Alle Einträge haben `deniedInstanceIds: null` (keine Instanz-Einschränkung konfiguriert). «alle» = `allowedRolesOrPermissions: null`.

| Gruppe             | Schlüssel                     | Bezeichnung                             | App (Scope)                      | Erforderliche Rolle/Berechtigung (eine davon)                                                                 |
| ------------------ | ----------------------------- | --------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| –                  | `home`                        | Home                                    | schulverwaltung (Tutoring)       | alle                                                                                                          |
| –                  | `myProfile`                   | Mein Profil                             | schulverwaltung (Tutoring)       | alle                                                                                                          |
| –                  | `mySettings`                  | Einstellungen                           | schulverwaltung (Tutoring)       | alle                                                                                                          |
| –                  | `photoList`                   | Fotoliste                               | fotoliste (Tutoring)             | TeacherRole                                                                                                   |
| –                  | `inputGrades`                 | Noteneingabe                            | noteneingabe (Tutoring)          | TeacherRole                                                                                                   |
| Unterricht         | `presenceControl`             | Präsenzkontrolle                        | schulverwaltung (Tutoring)       | TeacherRole, LessonTeacherRole                                                                                |
| Unterricht         | `currentEvents`               | Aktuelle Fächer                         | schulverwaltung (Tutoring)       | TeacherRole, LessonTeacherRole, ClassTeacherRole                                                              |
| Unterricht         | `tests`                       | Tests und Bewertung                     | schulverwaltung (Tutoring)       | TeacherRole, LessonTeacherRole                                                                                |
| Unterricht         | `substitutionsAssign`         | Stellvertretung erfassen                | stellvertretung (Tutoring)       | TeacherRole, LessonTeacherRole                                                                                |
| Unterricht         | `substitutionsExecute`        | Stellvertretung ausüben                 | stellvertretung (Tutoring)       | TeacherRole, LessonTeacherRole                                                                                |
| Absenzen           | `openAbsences`                | Offene Absenzen entschuldigen           | schulverwaltung (Tutoring)       | TeacherRole, LessonTeacherRole, ClassTeacherRole                                                              |
| Absenzen           | `editAbsences`                | Absenzen bearbeiten                     | schulverwaltung (Tutoring)       | Teacher-/LessonTeacher-/ClassTeacherRole, AbsenceAdministratorRole, SchoolLeaderRole, DepartmentLeaderRole    |
| Absenzen           | `evaluateAbsences`            | Absenzen auswerten                      | schulverwaltung (Tutoring)       | wie `editAbsences`                                                                                            |
| Aus-/Weiterbildung | `myAbsences`                  | Absenzen                                | schulverwaltung (Tutoring)       | StudentRole                                                                                                   |
| Aus-/Weiterbildung | `myGrades`                    | Noten                                   | schulverwaltung (Tutoring)       | StudentRole                                                                                                   |
| Aus-/Weiterbildung | `myDossier`                   | Dossier                                 | schulverwaltung (Tutoring)       | StudentRole                                                                                                   |
| Angebote           | `coursesAndEvents`            | Kurse und Veranstaltungen               | kursausschreibung (Public)       | alle                                                                                                          |
| Angebote           | `internalTraining`            | Schulinterne Weiterbildung              | kursausschreibungIntern (Public) | Teacher-/LessonTeacher-/ClassTeacherRole, AbsenceAdministratorRole, SubstituteAdministratorRole, Reservations |
| Angebote           | `reservations`                | Räume und Geräte reservieren            | reservation (NG)                 | Reservations                                                                                                  |
| Administration     | `substitutionsAdmin`          | Stellvertretungen administrieren        | stellvertretung (Tutoring)       | SubstituteAdministratorRole                                                                                   |
| Administration     | `personSearch`                | Personen und Institutionen suchen       | schulleiterPersonen (NG)         | PersonRight                                                                                                   |
| Administration     | `studyCourses`                | Aufnahmeverfahren                       | schulverwaltungScopeNg (NG)      | RegistrationRightWeiterbildungMAS, RegistrationRightAusbildungStudiengang                                     |
| Administration     | `import`                      | Daten einlesen                          | schulverwaltungScopeNg (NG)      | PersonRight oder eine der `RegistrationRight*`-Berechtigungen (Aus-/Weiterbildung)                            |
| Footer             | `contact`, `legal`, `imprint` | Kontakt, Rechtliche Hinweise, Impressum | footer (Public)                  | alle                                                                                                          |

## Anhang B: Hinweise zur Analyse

Beim Ableiten der Use Cases sind folgende Auffälligkeiten im Code aufgefallen (nicht verändert):

- `allowedInstance` in `src/utils/navigation.ts` gibt `true` zurück, wenn die Instanz-ID in `deniedInstanceIds` **enthalten** ist. Das widerspricht der Dokumentation («hidden if on any of these instances»). Da aktuell alle Einträge `deniedInstanceIds: null` haben, ist dies ohne Auswirkung.
- `updateNotifications` (UC-5.02) behandelt Fehler beim Speichern nicht; die Anzeige wird unabhängig vom Ergebnis aktualisiert.
- Das Verhalten bei fehlgeschlagenem Laden der Rollen/Berechtigungen (`loadRolesAndPermissions`) ist nicht explizit behandelt.
