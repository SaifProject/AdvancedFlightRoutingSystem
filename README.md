
# Advanced Flight Routing System

## Project Description
A C++ project that finds the shortest
routes between all pairs of airports
using the Floyd-Warshall algorithm.

## Algorithm
Floyd-Warshall Algorithm

## Data Structure
Graph using Adjacency Matrix

## Dataset
Airport information stored in CSV format.

## Features
1. Display all airports.
2. Find shortest route between airports.
3. Display all-pairs shortest distance matrix.
4. Calculate routes using Floyd-Warshall.

## Complexity
Time Complexity: O(V^3)
Space Complexity: O(V^2)

## How to Run
Compile all source files and run
the generated executable.

Example:

g++ -std=c++11 -Iinclude src/main.cpp src/FlightGraph.cpp -o FlightSystem

./FlightSystem
