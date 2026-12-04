---
paths:
  - "src/pages/ScheduleBoard.tsx"
  - "src/pages/Calendar.tsx"
  - "src/components/schedule/**"
  - "src/components/calendar/**"
  - "src/components/admin/GoogleCalendarSettings.tsx"
  - "src/hooks/useCalendarSync.ts"
  - "src/lib/calendarCategories.ts"
  - "supabase/functions/google-calendar-sync/**"
  - "supabase/functions/calendar-auto-sync/**"
  - "supabase/functions/sync-assignment-to-calendar/**"
---
# Plantafel und Google-Kalender

- Plantafel im PlanCraft-Stil (Teams, Einsätze, drei Bereiche; April 2026), Ansichten 2 Wochen/Monat/Jahr,
  Drag & Drop für Projekt-Balken (Mai/Juni), **Doppelklickschutz** beim Speichern (`setSaving(true)` sofort).
- Fremdfirmen/Subfirmen als eigene Zeilen in Plantafel und Plankalender (06.07.).
- Farben je Mitarbeiter aus dem Admin (`employee_schedule_colors` nutzt `employee_id`, Anzeige über Mapping in
  `useScheduleData.ts`); Lieblingsfarben für neue Projekte mit wählbarer Textfarbe/Auto-Kontrast (06.07.).
- **Google-Kalender beidseitig** über Service-Account (`…@epowergmbh.iam.gserviceaccount.com`); Christoph will „100%
  synchron in beide Richtungen“ und mehrere Kalender (Kalender = Geschäftsbereich; im App-Kalender sichtbar, in welchem
  Kalender ein Termin liegt; Ziel-Kalender beim neuen Termin wählbar).
- Bekannter Fallstrick: Plantafel-Einsätze erschienen 3- bis 5-fach im Google-Kalender, weil der Rückimport sie erneut
  einlas. Gegenmittel: Marker `[montipro-plantafel]` in den Sync-Functions, Update statt Neuanlage über vorhandene
  `google_event_id`, App-Kalender filtert Events mit gleicher `google_event_id`. Bei Änderungen am Sync immer auf
  Dubletten testen.
- Wechselt der Geschäftsbereich eines Projekts, muss der Termin im Google-Kalender mitwandern (April 2026, Projekt
  „Portas/Hobinger Pottendorf“).
- **Plantafel-Rechte kommen aus `user_roles`** (07.11.2026): `useSchedulePermissions` las `employees.kategorie`, die Spalte gab es nie – die Abfrage scheiterte still (Fehlerprotokoll: „column employees.kategorie does not exist“) und Vorarbeiter flogen trotz Recht aufs Dashboard. Zum Stand 07.11. hat niemand live die Rolle Vorarbeiter. Test: `tests/roboter/2026-11-07-plantafel-rechte.spec.ts`.
- **Mitarbeiter löschen → 38× `uuid: "null"` + Kalender-500er** (03.12.2026): `delete-user` setzt `einsaetze.user_id` NULL (+ `archived_user_id`), der Trigger ruft je Einsatz zweimal `sync-assignment-to-calendar` gleichzeitig auf. Die Funktion fragte `profiles?id=eq.null` ab – jetzt Name aus `deleted_users_archive` (`workerNameFor`). Offen, nicht App-Code: Die Google-Kalender BKS, Gartenmacher und Portas (`app_settings.google_calendar_id_*`) antworten beim Anlegen mit 404 (gelöscht oder nicht mehr mit dem Dienstkonto geteilt); dazu „Rate Limit Exceeded“ bei so vielen gleichzeitigen Aufrufen.
- Fehlerprotokoll 03.12.2026 01:23 UTC („relation worker_assignments does not exist“, „column fremdfirma_id does not exist“ auf `einsaetze`): beides `application_name = mgmt-api` – KI-Suchabfragen beim uuid-null-Auftrag, kein App-Fehler (`worker_assignments` heißt seit April `worker_assignments_legacy`; nur das nirgends eingebundene `WeeklyAssignmentWidget` liest noch den alten Namen). (04.12.2026)
