# TOPOLOGICAL_SORT

🚀 NetworkX Dependency Resolution Graph
A lightweight Python implementation using NetworkX to build, validate, and resolve execution orders for an audio processing pipeline. This script models tasks as a Directed Acyclic Graph (DAG) to ensure dependencies are executed in the correct linear sequence without circular loops.

🛠️ Features
DAG Construction: Maps out complex task dependencies.

Cycle Detection: Automatically flags illegal circular dependencies (loops) before execution.

Topological Sorting: Outputs the exact linear order required to execute tasks safely.

📊 Pipeline Flow
The execution graph maps the following workflow:

Load_Audio ──> Filter_Noise ──> Plot_Graph ──> Nerd_Detect
                     │                                │
                     └────────────────────────────────┴──> Works
