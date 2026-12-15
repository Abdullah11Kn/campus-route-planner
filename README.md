# Campus Route Planner

A JavaFX desktop app that turns a university term schedule into a walking route. Load the schedule from an Excel file, enter your course CRNs and pick a day. The app draws your path between campus buildings on a map and shows the total walking distance.

## Features

- **Excel import:** reads a full term schedule (`.xlsx`) with Apache POI.
- **Daily itinerary:** picks out your classes for the selected day and puts them in time order.
- **Route drawing:** draws each leg between buildings on a campus map using a JavaFX canvas.
- **Distance estimate:** converts map coordinates to meters using a known real-world distance between two buildings, then sums the legs of the route.
- **Input checks:** clear messages for missing data, unknown CRNs or a day with no classes.

## How it works

```
Excel file ──► ExcelScheduleRepository ──► TermSchedule (course offerings)
                                                   │
CRNs + day ──► ScheduleService ──► DailyItinerary ─┘
                                        │
                     RoutePlanningService + DistanceCalculator
                                        │
                  RouteVisualizationModel ──► MapCanvasPane (map + route)
```

The code is split into layers:

| Package | Role |
| --- | --- |
| `domain` | Course, offering, session, building, room and route models |
| `service` | Excel loading, schedule queries, route planning and distance |
| `infra` | Building registry and map coordinates (`buildings.csv`) |
| `ui` | JavaFX view, controller and map canvas |
| `app` | Entry point |

## Run it

Requirements: JDK 17+ and Gradle.

```bash
gradle run
```

Then:
1. Click **Load Excel** and choose the term schedule file.
2. Enter your CRNs, separated by commas.
3. Pick a weekday (Sunday to Thursday) and click **Visualize**.

### Excel format

The first sheet is read and its first row is treated as a header. Columns B to M are:

| B | C | D | E | F | G | H | I | J | K | L | M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CRN | Course | Department | Section | Title | Activity / mode | Days | Start | End | Building | Room | Instructor |

## Built with

Java 17 · JavaFX 21 · Apache POI · Gradle
