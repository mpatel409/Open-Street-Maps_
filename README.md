# Campus Route Navigation Tool

A C++ backend navigation system that computes optimal routes between campus 
locations using real-world OpenStreetMap data. The program builds a weighted 
graph from parsed JSON map data and applies Dijkstra's algorithm to determine 
the shortest path between any two nodes on campus. Geographic distances are 
calculated accurately to model real-world conditions, making the system both 
reliable and scalable. The project was built as part of a university programming 
course to apply graph data structures and algorithm design to a practical, 
real-world problem.

## Tools & Technologies
- C++
- OpenStreetMap API
- JSON parsing
- STL (vectors, maps, priority queues)

## How It Was Built
1. Pulled campus map data from the OpenStreetMap API in JSON format
2. Parsed JSON responses to extract nodes (locations) and edges (paths)
3. Constructed a weighted graph where edge weights represent real distances
4. Implemented Dijkstra's algorithm to compute shortest paths between nodes
5. Tested with real UIC campus coordinates and debugged JSON parsing errors
<img width="1180" height="784" alt="Screenshot 2026-02-18 at 8 14 20 PM" src="https://github.com/user-attachments/assets/c925093a-84ff-46a9-bf83-01927bed9644" />


