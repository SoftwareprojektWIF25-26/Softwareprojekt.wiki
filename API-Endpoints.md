

## Startpage (3 Endpunkte): Hauptseite laden und alle Projekte anzeigen bzw. auflisten

* GET /api/startpage - Projektliste mit Filtern
* GET /api/startpage/statistics - Statistiken
* GET /api/startpage/recent-projects - Zuletzt bearbeitet

## Dashboard (6 Endpunkte):

* GET /api/dashboard/:projectId - Projekt-Dashboard
* GET /api/dashboard/:projectId/timeline - Timeline/Gantt
* PATCH /api/dashboard/tasks/:taskId/status - Task-Status
* PATCH /api/dashboard/:projectId/status - Projekt-Status
* PATCH /api/dashboard/:projectId/template-phase/:phase/status - Template-Phase
* POST /api/dashboard/:projectId/evaluations - Evaluierung