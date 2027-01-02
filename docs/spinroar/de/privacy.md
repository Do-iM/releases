---
lang: de
title: Datenschutzerklärung für Spinroar
---

# Datenschutzerklärung für Spinroar

[한국어](/spinroar/ko/privacy) · [English](/spinroar/privacy) · [日本語](/spinroar/ja/privacy) · [繁體中文](/spinroar/zh-Hant/privacy) · [Español](/spinroar/es/privacy) · [Português](/spinroar/pt-BR/privacy) · **Deutsch** · [Français](/spinroar/fr/privacy)

- Gültig ab: 12. Januar 2027
- Version: 3

Spinroar (im Folgenden „Spiel“) verarbeitet nur die zum Spielen erforderlichen Daten. Eine Registrierung ist nicht nötig. Wir erheben weder E-Mail-Adresse noch Telefonnummer, Standort oder Kontakte. Wenn du in den Optionen ein Google- oder Apple-Konto verknüpfst, erhalten wir die E-Mail-Adresse, den Namen und die Adresse des Profilbilds, die Google oder Apple bereitstellt.

## 1. Verarbeitete Daten und Zwecke

| Daten | Zeitpunkt | Zweck | Speicherort oder Empfänger |
|---|---|---|---|
| Anonyme Konto-ID (automatisch erstellt) | Beim ersten Start | Spieler unterscheiden und Verbindungen für Partien herstellen | Supabase (Authentifizierung) |
| Daten des verknüpften Kontos (Kontokennung, E-Mail-Adresse, Name und Adresse des Profilbilds, die Google oder Apple bereitstellt) | Beim Verknüpfen eines Kontos in den Optionen (freiwillig) | Anmeldung mit dem verknüpften Konto, Weiterspielen auf einem anderen Gerät. E-Mail-Adresse, Name und Bildadresse erhalten wir nur, wenn sie bereitgestellt werden | Supabase (Authentifizierung) |
| Öffentliche ID (`#` und 6 Zeichen, aus der Konto-ID berechnet) | Beim ersten Start | Für andere Spieler sichtbares Namensschild | Gerät und Gegner |
| Spitzname, Anzahl und Zeitpunkte der Änderungen | Beim Ändern des Spitznamens | Anzeige in Partien und bei der Gegnersuche, Begrenzung der Änderungen | Supabase (Kontodaten) |
| Gegnersuche: Konto-ID, öffentliche ID, Spitzname, Liga, Stärke des Kreisels und Zeitzone des Geräts | Während der Gegnersuche | Gegner aus derselben Liga und einer nahen Zeitzone finden | Supabase Realtime und Spieler im selben Warteraum |
| Verbindungsdaten: IP-Adresse und mögliche Netzwerkadressen (ICE) | Beim Verbindungsaufbau für eine Partie | Direkte Verbindung der Geräte (WebRTC) | Gegner und Relay-Server (TURN) |
| Spieldaten (Eingaben und Zustand des Kreisels) | Während der Partie | Echtzeitduell | Gegner (direkt oder über Relay-Server) |
| Zugriffsprotokolle (IP-Adresse und Zeitpunkt) | Beim Serverzugriff | Betrieb und Sicherheit des Dienstes | Serverprotokolle von Supabase und dem TURN-Anbieter |
| Spielstand: Teile, Spielwährungen, Truhen, Missionen und Transaktionsnummern ausgelieferter Käufe | Beim Spielen (alle 10 Sekunden und nach jeder Partie) | Spielstand speichern und auf einem anderen Gerät oder nach Neuinstallation weiterspielen | Supabase |
| Fehlerprotokolle: Fehlerstelle und Beschreibung, App-Version, Name des Gerätebetriebssystems und Häufigkeit | Bei einem Fehler | Fehler beheben | Supabase |
| Missbrauchsprüfung: unstimmige Währungs- und Kaufwerte | Bei unplausiblen Speicherwerten | Missbrauch verhindern | Supabase |
| Kaufdaten: Produkt, Transaktionsnummer des Stores, Betrag und Land | Beim Kauf | Produkte bereitstellen, doppelte Auslieferung vermeiden und Erstattungen abwickeln | Apple / Google, Supabase |
| Nutzungsstatistiken: Art der Partie (1-gegen-1, Alle gegen alle, Freundschaftsspiel), ob der Gegner ein Mensch war, Ergebnis und Aufgabe, App-Version, Gerätetyp (Android, iOS), Sprache | Beim Spielen | Nutzungsanalyse. Speicherung nicht zusammen mit Konto oder IP-Adresse, sondern mit der unten genannten Installationsnummer | Supabase |
| Datum der ersten Nutzung wichtiger Funktionen: erste Partie, erster Sieg, erstes Freundschaftsspiel, erste geöffnete Truhe, erste Verbesserung, erster Kauf | Bei der ersten Nutzung | Nutzungsanalyse. Gespeichert wird nur das Datum, zusammen mit Konto und Installationsnummer | Supabase |
| Installationsdaten: zufällige Installationsnummer, Installationsquelle (Installationsdaten von Google Play, vom Betreiber erstellte Links), Gerätedaten (Betriebssystemversion, Modell, Sprache, Zeitzone), Tage, an denen das Spiel geöffnet wurde | Beim ersten Start, danach einmal an jedem Tag, an dem du das Spiel öffnest | Analyse der Installationsquellen und der Wiederkehr. Werbe-IDs (Android-Werbe-ID, iOS IDFA) lesen wir nicht aus | Supabase |
| Mitteilungsdaten (freiwillig): Mitteilungs-Token (die Adresse des Geräts, das die Mitteilung erhält), Aufzeichnung über das Ein- und Ausschalten von News und nächtlichen Mitteilungen, Sprache, Zeitzone | Wenn du im Fenster für Kisten-Mitteilungen oder unter Optionen > Mitteilungen Werbung (News) zustimmst | News und Events senden, Nachtzeiten einhalten, Einwilligung nachweisen | Supabase; Apple und Google, die die Mitteilungen zustellen |

Der Spielstand wird auf dem Server (Supabase) gespeichert. Für Verbindungsabbrüche bleibt eine Kopie auf dem Gerät. Das Spiel benötigt daher eine Internetverbindung. Das Gastkonto existiert nur auf diesem Gerät. Wenn du die App löschst, kannst du auch nach einer Neuinstallation nicht mit deinem Spielstand weiterspielen. Wenn du unter Optionen > Konto ein Google- oder Apple-Konto verknüpfst, kannst du auf einem anderen Gerät oder nach einer Neuinstallation weiterspielen.

### Was dein Gegner sieht

- Für Partien verbinden sich die Geräte direkt miteinander (WebRTC), ohne Umweg über einen Server. Dabei **kann deine IP-Adresse an das Gerät deines Gegners übermittelt werden.** Aus der IP-Adresse lassen sich unter Umständen deine ungefähre Region oder dein Internetanbieter ableiten.
- Scheitert die direkte Verbindung, läuft die Partie über einen Relay-Server (TURN). Dieser sieht die IP-Adresse, der Inhalt der Partie wird jedoch verschlüsselt übertragen (DTLS).
- Dein Gegner und die anderen Spieler im Warteraum der Gegnersuche sehen deinen Spitznamen und deine öffentliche ID.
- Die Partie wird auf den Geräten der Spieler berechnet und richtet sich nach dem Ergebnis des Geräts des Hosts.

## 2. Auftragsverarbeitung und Übermittlung ins Ausland

| Empfänger | Aufgabe | Land | Speicherdauer |
|---|---|---|---|
| Supabase, Inc. | Anonyme Authentifizierung, Kontodaten (Spitzname), Signale zur Gegnersuche (Realtime) und Serverfunktionen | Republik Korea (AWS-Region Seoul). Mitarbeitende in den USA und Singapur können für den Support zugreifen | Bis zur Kontolöschung |
| Cloudflare, Inc. | Weiterleitung der Spieldaten bei gescheiterter Direktverbindung und STUN | Das Land, in dem der dir nächste Cloudflare-Server steht (USA usw.) | Keine Speicherung (nur während der Weiterleitung) |
| Apple, Google | App-Vertrieb, Zahlungen und Anmeldung mit verknüpftem Konto, Zustellung von Mitteilungen | USA und weitere Länder | Nach den Richtlinien des jeweiligen Unternehmens |
| Google LLC | Zustellung von Mitteilungen auf Android (Firebase Cloud Messaging): Mitteilungs-Token des Geräts, Firebase-Installations-ID, Titel und Inhalt der Mitteilung | Länder, in denen Google Einrichtungen betreibt (USA usw.) | Mitteilungen: bis zur Zustellung (höchstens 28 Tage). Die Installations-ID wird nach 270 Tagen ohne Nutzung oder nach einem Löschauftrag innerhalb von 180 Tagen gelöscht |

Wir verkaufen keine Daten. Nur wer News zugestimmt hat, erhält Neuigkeiten und Events des Spiels (Werbung) als Mitteilung. Im Spiel selbst gibt es keine Werbung und keine Werbe- oder Analyse-SDKs anderer Unternehmen. Unter Android werden Mitteilungen mit Google Firebase Cloud Messaging zugestellt. Nutzungsstatistiken speichern wir nur auf dem Server des Betreibers (Supabase).

## 3. Speicherdauer und Löschung

- Anonymes Konto und Spitzname: bis zur Kontolöschung.
- Daten des verknüpften Kontos: bis du das gesamte Konto löschst. Die Apps des Betreibers nutzen ein gemeinsames Anmeldekonto.
- Daten zur Gegnersuche: Sie verschwinden sofort beim Verlassen des Warteraums (keine Speicherung).
- Verbindungsdaten: Das Spiel speichert sie nach der Partie nicht.
- Spielstand, Fehlerprotokolle und Aufzeichnungen zur Missbrauchsprüfung: bis zur Kontolöschung (dann sofortige Löschung).
- Zugriffsprotokolle: 3 Monate (koreanisches Gesetz zum Schutz des Kommunikationsgeheimnisses).
- Aufzeichnungen zu Verbraucherbeschwerden oder Streitfällen: 3 Jahre (koreanisches E-Commerce-Gesetz).
- Nutzungsstatistiken, Datum der ersten Nutzung und Installationsdaten: 13 Monate ab der Aufzeichnung. Wenn du dein Konto löschst, wird die Verknüpfung damit entfernt. Übrig bleiben nur Statistiken, die dich nicht identifizieren.
- Mitteilungsdaten: Das Token wird gelöscht, sobald du die News ausschaltest. Die Aufzeichnung über das Ein- und Ausschalten bewahren wir auf, bis du dein Konto löschst.
- Zahlungsdaten: Zur Umsatzermittlung speichern wir auch nach der Kontolöschung Daten ohne Personenbezug (Produkt, Betrag, Transaktionsnummer des Stores und Land) für 6 Jahre ab dem auf die Zahlung folgenden Kalenderjahr. Solange das Konto besteht, halten wir ausgelieferte Käufe fest, um doppelte Auslieferungen zu vermeiden.
- Gesetzlich vorgeschriebene Kaufbelege bewahren wir für die gesetzliche Frist auf (südkoreanisches Gesetz über den elektronischen Geschäftsverkehr: 5 Jahre für Zahlungs- und Liefernachweise).

## 4. Deine Rechte

- Du kannst deinen Spitznamen im Spiel unter Profil > Umbenennen ändern (nach der ersten Änderung einmal täglich).
- Kontolöschung: Im Spiel unter Optionen > Konto löschen > Spinroar-Konto löschen. Dabei werden das Gastkonto auf diesem Gerät sowie der gesamte Spielstand, der Spitzname und die Fehler- und Missbrauchsprotokolle auf dem Server unwiderruflich gelöscht. Auch übrige Diamanten und Münzen gehen verloren. Du kannst die Löschung auch über den unten genannten Kontakt beantragen. Wenn du ein Konto verknüpft hast, werden nur deine Spinroar-Daten gelöscht und das Anmeldekonto bleibt bestehen. Um das Anmeldekonto und deine Daten in allen Apps des Betreibers zu löschen, nutze Optionen > Konto löschen > Gesamtes Konto löschen oder https://apps.dee3.me/account/.
- Du kannst die News jederzeit unter Optionen > Mitteilungen ausschalten. Kisten-Mitteilungen werden nur auf dem Gerät geplant und senden nichts an den Server.
- Anfragen zu Auskunft, Berichtigung, Löschung oder Aussetzung der Verarbeitung richtest du bitte an den unten genannten Kontakt. Wir bearbeiten sie unverzüglich.

## 5. Kinder

Wir erheben wissentlich keine Daten von Kindern unter 14 Jahren. Wenn wir feststellen, dass wir Daten von Kindern verarbeitet haben, löschen wir diese.

## 6. Sicherheitsmaßnahmen

- Wir verschlüsseln die Kommunikation mit dem Server per HTTPS und die Partien zwischen Geräten per DTLS.
- Auf die Daten auf dem Server darf nur der jeweilige Kontoinhaber zugreifen.

## 7. Datenschutzverantwortlicher und Kontakt

- Datenschutzbeauftragter: Donghyun Kim (Geschäftsführer)
- E-Mail: contact@dee3.me
- Telefon: 050-5070-5030 (Republik Korea)
- Betreiber: DDD (502-1 Ho 37, 56 Yongho 1-ro, Gunpo-si, Gyeonggi-do, Republik Korea (Dang-dong, Daelim Plaza))

Wenn du eine Verletzung des Datenschutzes melden oder dich dazu beraten lassen möchtest, kannst du dich an die folgenden koreanischen Stellen wenden:

- Meldezentrum für Datenschutzverletzungen (개인정보침해신고센터): privacy.kisa.or.kr, 118 (innerhalb Koreas, ohne Vorwahl)
- Schlichtungsausschuss für Datenschutzstreitigkeiten (개인정보분쟁조정위원회): www.kopico.go.kr, 1833-6972
- Abteilung für Cyberermittlungen der Obersten Staatsanwaltschaft (대검찰청 사이버수사과): www.spo.go.kr, 1301 (innerhalb Koreas, ohne Vorwahl)
- Cyberbüro der Koreanischen Nationalpolizei (경찰청 사이버수사국): ecrm.police.go.kr, 182 (innerhalb Koreas, ohne Vorwahl)

## 8. Änderungsverlauf

Änderungen dieser Erklärung kündigen wir 7 Tage vor Inkrafttreten auf dieser Seite und im Spiel an.

| Datum | Inhalt |
|---|---|
| 25. Dezember 2026 | Erstveröffentlichung |
| 12. Januar 2027 | Zeitzone des Geräts bei der Gegnersuche ergänzt |
| 12. Januar 2027 | Mitteilungsdaten für News ergänzt |

Frühere Fassung (Version 1, auf Englisch): https://apps.dee3.me/spinroar/history/privacy/1
