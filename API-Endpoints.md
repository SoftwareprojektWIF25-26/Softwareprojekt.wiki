

## Startpage (3 Endpunkte): Hauptseite laden und alle Projekte anzeigen bzw. auflisten

* GET /api/startpage - Projektliste mit Filtern
* GET /api/startpage/statistics - Statistiken --> Use Case: Dashboard-Widget das zeigt "5 von 10 Projekten in Bearbeitung"
* GET /api/startpage/recent-projects - Zuletzt bearbeitet --> Use Case: Zeigt die 5 zuletzt bearbeiteten Projekte

## Dashboard (6 Endpunkte):

* GET /api/dashboard/:projectId - Projekt-Dashboard
* GET /api/dashboard/:projectId/timeline - Timeline/Gantt
* PATCH /api/dashboard/tasks/:taskId/status - Task-Status anpassen
* PATCH /api/dashboard/:projectId/status - Projekt-Status anpassen
* PATCH /api/dashboard/:projectId/template-phase/:phase/status - Template-Phase --> Ändert nur den **STATUS** (Zustand) einer Phase
* POST /api/dashboard/:projectId/evaluations - Evaluierung