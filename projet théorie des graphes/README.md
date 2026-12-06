# Optimizing waste collection with graph theory

A Java project for a graph theory course. It models a town as a graph to optimize waste collection routes, manage pickup points, and schedule collections by district.

## Project objectives

The program applies several classic graph theory problems to municipal waste collection:

- Representing a road network as a weighted graph
- Finding collection routes
- Studying Eulerian tours for different street configurations
- Optimizing routes between collection points
- Scheduling collection days using graph coloring

## Main features

### Part 1 — Routes and tours

- Load a road network from test files.
- Calculate collection routes.
- Explore undirected, directed, and mixed networks.
- Apply algorithms based on Eulerian graphs.

### Part 2 — Optimizing visits to collection points

- Use a nearest-neighbor approach.
- Apply a minimum spanning tree (MST) approach.
- Split tours according to capacity constraints.

### Part 3 — District scheduling

- Model municipal districts.
- Apply graph coloring.
- Schedule collections so neighboring districts have different collection days.

## Technologies and methods

- Java
- Object-oriented programming
- Java console interface
- Graph algorithms

## Project structure

```text
collecte-dechets-graphes-java/
├── data/                  # Test files and program input
├── docs/                  # Additional notes
├── src/main/java/         # Java source code
│   ├── graphe/            # Core graph classes
│   ├── theme1/            # Routes and tours
│   ├── theme2/            # MST and nearest neighbor
│   ├── theme3/            # Graph coloring and districts
│   ├── Scenario/          # Menus and run scenarios
│   ├── UtilisateurP/      # User operations
│   └── Main.java          # Program entry point
├── .gitignore
├── compile_and_run.bat    # Windows quick start
├── compile_and_run.sh     # Linux/macOS quick start
└── README.md
```

## Run the project

### Quick start on Windows

Double-click the following file:

```text
compile_and_run.bat
```

Or run it from a terminal:

```bash
compile_and_run.bat
```

### Manual build and launch

From the project directory, run:

```bash
javac -encoding UTF-8 -d out $(find src/main/java -name "*.java")
java -cp out Main
```

In Windows PowerShell, run:

```powershell
Get-ChildItem -Recurse src/main/java -Filter *.java | ForEach-Object { $_.FullName } > sources.txt
javac -encoding UTF-8 -d out @sources.txt
java -cp out Main
Remove-Item sources.txt
```

## Test data

The `data/` directory contains the program’s input files, including:

- Streets and distances
- Collection points
- Capacities
- Test tours
- Towns and districts used for scheduling

## Skills demonstrated

- Modeling a real-world problem as a graph
- Implementing algorithms in Java
- Working with data files
- Object-oriented programming
- Analyzing complexity and comparing algorithms
- Structuring a console application with multiple scenarios

## Sample résumé entry

**Java project — Optimizing waste collection with graph theory**
Modeled a road network as a weighted graph and calculated collection tours using Eulerian algorithms, minimum spanning trees, and nearest-neighbor methods. Used graph coloring to schedule pickups.
