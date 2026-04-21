# BambuRoad — Smart India Hackathon 2025

> **Subject:** Design and Analysis of Algorithms (DAA) — NMIMS MPSTME  
> **Hackathon:** Smart India Hackathon 2025  
> **Problem Domain:** Infrastructure & Rural Development — NER Modular Road Panels

---

## Problem Statement

Design and develop prefabricated modular road panels using **bamboo reinforcement** and **plastic waste-infused composites** to build durable, erosion-resistant roads in remote and hilly areas of Northeast India (NER).

Challenges addressed:
- Difficult hilly terrain with high erosion risk
- Extreme rainfall (up to 11,000 mm/year in parts of NER)
- Limited access to conventional construction materials
- Growing plastic waste crisis in urban/semi-urban NER

---

## My Solution — BambuRoad

An algorithm-driven modular road panel system that applies **four distinct DAA algorithms** to solve four real sub-problems within the hackathon challenge.

### Live Demo
Open `bamburoad.html` in any browser — no installation required.

---

## Algorithms Used

### 1. Greedy Algorithm — Panel Placement Priority
**Time Complexity: O(n log n)**

Each terrain segment is scored using `score = slope × 2.5 + elevation × 0.3`.  
Segments are sorted in descending order — hardest terrain gets reinforced bamboo-plastic panels first.  
Greedy is optimal here because panel placements are independent (no inter-segment dependency).

### 2. Kruskal's MST — Village Road Connectivity
**Time Complexity: O(E log E)**

Models NER villages as graph nodes and possible roads as weighted edges.  
Kruskal's algorithm with **Union-Find (Disjoint Set Union)** finds the minimum spanning tree — connecting all villages with minimum total road length, minimising panel usage.

### 3. 0/1 Knapsack — Material Optimiser
**Time Complexity: O(n · W)**

Selects the optimal combination of bamboo mesh, HDPE/LDPE plastic, cement, anti-slip coating, and drainage fibre to **maximise structural strength within a given cost budget W**.  
Greedy fails for 0/1 Knapsack — Dynamic Programming with optimal substructure is required.  
DP table has (n+1) × (W+1) cells, each computed in O(1).

### 4. Linear Scan — IoT Wear Detection
**Time Complexity: O(n)**

Embedded sensors stream wear-index readings from each panel.  
A single linear pass checks every reading against threshold τ = 70% — panels above threshold are flagged for maintenance.  
O(n) is the theoretical minimum for exhaustive sensor monitoring.

---

## Complexity Summary

| Algorithm | Problem Solved | Complexity | Paradigm |
|---|---|---|---|
| Greedy sort | Panel placement priority | O(n log n) | Greedy |
| Kruskal's MST + Union-Find | Village connectivity | O(E log E) | Greedy on edges |
| 0/1 Knapsack DP | Material selection | O(n · W) | Dynamic Programming |
| Linear threshold scan | IoT wear detection | O(n) | Linear scan |

---

## Expected Solution Coverage

| Requirement | Status |
|---|---|
| Modular panel system (bamboo + recycled plastic) | Implemented |
| Deployment guide for 100–200m stretch | Included |
| Cost-benefit analysis vs. conventional methods | Included (44% savings) |
| Environmental impact & scalability | Covered |
| IoT-based monitoring for wear and tear | Live simulation included |

---

## Tech Stack

- Pure HTML5, CSS3, JavaScript — zero dependencies, zero build step
- Chart.js for live IoT sensor visualisation
- Google Fonts (DM Serif Display, DM Mono, Outfit)
- Particle canvas animation for hero section

---

## How to Run

```bash
# Just open the file — no server needed
open bamburoad.html
```
Or double-click `bamburoad.html` in your file explorer.

---

## Subject Context

This project was submitted as part of the **Design and Analysis of Algorithms** internal assessment at NMIMS MPSTME.  
The Smart India Hackathon 2025 problem statement was selected as the real-world case study, with all four core algorithmic paradigms covered (Greedy, MST/Graph, DP, Linear).
