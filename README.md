# AlgoTrade

![Java](https://img.shields.io/badge/Java-10%2B%20(JDK%2021%20configured)-ED8B00?logo=openjdk&logoColor=white)
![Dependencies](https://img.shields.io/badge/External%20Dependencies-None-brightgreen)
![Domain](https://img.shields.io/badge/Domain-DSA%20%26%20Console%20Simulation-0A66C2)

AlgoTrade is a zero-dependency Java console trading simulator built to demonstrate custom data structures, classical algorithms, basic portfolio/risk calculations, and a from-scratch PDF 1.4 report writer. All market operations, broker connectivity, and analytics run locally using standard JDK APIs and a synthetic 1,000-stock CSV dataset.

---

## Key Features

The interactive CLI (`src/Main.java`) exposes eight operational desks:

1. **Market Desk (`StockManager`, `DatasetGenerator`):** Loads `stocks_dataset.csv` (1,000 synthetic stocks), indexes tickers in a custom `AVLTree` for alphabetical display (top 30 rows printed), supports adding stocks, regenerates synthetic CSVs, and benchmarks **Merge Sort**, **Quick Sort**, and **Heap Sort** across Price, Volume, and Market Cap using `System.nanoTime()`.
2. **Trading Desk (`TradingEngine`):** Queues BUY/SELL orders in a FIFO `LinkedList` and processes pending orders in batch, updating trader cash balance, stock volume/price/market cap, holdings, and transaction ledger.
3. **Portfolio Panel (`PortfolioManager`, `PdfHelper`, `PdfReportGenerator`):** Displays holdings, average cost, unrealized P&L ($ / %), and net worth, and exports `portfolio_report.pdf` via a custom pure-Java PDF 1.4 writer (no external PDF libraries).
4. **Ledger Center (`TransactionHistory`):** Lists chronological executed transactions and supports transaction ID lookup via a custom `BTree` *(see known bug below)*.
5. **Market Analytics (`MarketAnalytics`):** Runs **Longest Increasing Subsequence (LIS)** DP trend analysis and range queries using a **Segment Tree** (range maximum price) and **Fenwick Tree / BIT** (range sum volume) over randomly generated price/volume series.
6. **Portfolio Risk (`RiskManager`):** Computes Herfindahl-Hirschman Index (HHI) concentration, simplified parametric VaR (fixed daily volatility `0.02`, confidence factor `1.65`), and three fixed stress scenarios (`-20%`, `+15%`, `-7%`).
7. **Quant Algorithms (`Main.java`):** Demonstrates **Bellman-Ford** negative-cycle FX arbitrage detection (`-Math.log(rate)` weights on a 5-currency graph), **0/1 Knapsack** budget allocation DP, and **Dijkstra's Algorithm** correlation shortest path on a 5-stock graph.
8. **JWC Connectivity (`JwcConnectionManager`):** Console menu simulating broker connection states and tick updates using `Thread.sleep()` and `Random` *(mocked — no real network/WebSocket/TLS connection)*.

---

## Technology Stack

- **Language:** Java (`.idea/misc.xml` targets **JDK 21**; `src/managers/TradingEngine.java:90` uses `var`, so **JDK 10+ minimum** — correcting the previous README claim of Java 8+)
- **Libraries:** Pure JDK standard library only (`java.io`, `java.nio.charset`, `java.text`, `java.util`)
- **Dataset:** `stocks_dataset.csv` (1,001 lines: header + 1,000 synthetic rows with `StockID,Symbol,Price,Volume,MarketCap,Sector`)

---

## System Architecture

```mermaid
flowchart TD
    Main["src/Main.java (CLI Menu & Demo Graphs)"]
    Models["models/ (Stock, Order, Trader, Portfolio, Transaction)"]
    DS["datastructures/ (AVLTree, BTree, SegmentTree, FenwickTree, MarketGraph)"]
    Algs["algorithms/ (Merge/Quick/HeapSort, LIS, Knapsack, BellmanFord, Dijkstra, FloydWarshall*)"]
    Mgrs["managers/ (Stock, Trading, Portfolio, TransactionHistory, MarketAnalytics, Risk, JwcConnection*)"]
    Utils["utils/ (InputHelper, DatasetGenerator, PdfHelper, PdfReportGenerator)"]
    CSV[("stocks_dataset.csv")]
    PDF["portfolio_report.pdf"]

    Main --> Mgrs
    Main --> Algs
    Mgrs --> Models
    Mgrs --> DS
    Mgrs --> Utils
    Mgrs --> CSV
    Utils --> PDF
```

*\*`FloydWarshall.java` is implemented but unused. `JwcConnectionManager` is a local simulation.*

---

## Implemented Data Structures & Algorithms

| Component | Implementation Notes |
|---|---|
| `AVLTree` | Self-balancing BST with LL/RR/LR/RL rotations keyed by uppercase symbol |
| `BTree` | Order-3 (`M = 3`) B-Tree keyed by `transactionId` *(contains split bug — see limitations)* |
| `SegmentTree` | `4N` array range-maximum query tree |
| `FenwickTree` | 1-indexed Binary Indexed Tree (`update`, `query`, `queryRange`) |
| `MarketGraph` | Dense `double[n][n]` adjacency matrix with node labels |
| `MergeSort`, `QuickSort`, `HeapSort` | Generic `Comparator<Stock>` sorts (`QuickSort` uses Lomuto last-element pivot) |
| `LIS` | `O(n²)` bottom-up DP (strictly increasing subsequence, not contiguous run) |
| `Knapsack` | `O(n * W)` 2D DP table (memory scales with integer budget) |
| `BellmanFord` | Negative-cycle detection via `-Math.log(rate)` (starts from node `0` only) |
| `DijkstraAlgorithm` | `PriorityQueue`-based shortest path on adjacency matrix |
| `FloydWarshall` | `O(n³)` all-pairs shortest path (implemented, not wired into menus) |

---

## Project Structure

```text
AlgoTrade/
├── src/
│   ├── algorithms/            # BellmanFord, DijkstraAlgorithm, FloydWarshall, HeapSort, Knapsack, LIS, MergeSort, QuickSort
│   ├── datastructures/        # AVLTree, BTree, FenwickTree, MarketGraph, SegmentTree
│   ├── managers/              # JwcConnectionManager, MarketAnalytics, PortfolioManager, RiskManager, StockManager, TradingEngine, TransactionHistory
│   ├── models/                # Order, Portfolio, Stock, Trader, Transaction
│   ├── utils/                 # DatasetGenerator, InputHelper, PdfHelper, PdfReportGenerator
│   └── Main.java
├── stocks_dataset.csv
├── Algo_Trade.iml
└── README.md
```

---

## Prerequisites

- **JDK 10+** (JDK 21 recommended; tested compilation with JDK 25.0.3)

---

## Installation and Setup

```bash
git clone https://github.com/tarunkartikeya/AlgoTrade.git
cd AlgoTrade
javac -d out src/models/*.java src/datastructures/*.java src/algorithms/*.java src/utils/*.java src/managers/*.java src/Main.java
java -cp out Main
```

To regenerate the synthetic dataset:

```bash
java -cp out utils.DatasetGenerator
```

---

## Environment Variables

None required.

---

## Testing and Validation

- **Automated Tests:** None (no JUnit, Maven, or Gradle configuration).
- **Audit Execution Check (Windows, JDK 25.0.3):**
  - Compilation command above exited with code **`0`** (no errors).
  - Non-interactive smoke launch piping menu option `9` (Exit) printed the full menu board and exited cleanly with code **`0`**.
  - Observation: on default Windows PowerShell console encoding, Unicode block characters in the ASCII startup banner rendered as `?`. Individual desk workflows (trading, PDF generation, quant menus) were verified by source-code inspection rather than interactive runtime testing.

---

## Known Bugs and Limitations

1. **B-Tree split bug (`src/datastructures/BTree.java`):** With order `M = 3`, `splitChild` duplicates the promoted median key into both the right child and the parent and leaves the left internal child with mismatched child/key counts.
2. **Division-by-zero in execution (`src/managers/TradingEngine.java`):** When `qty == marketStock.getVolume()`, volume drops to `0` before computing `qty / marketStock.getVolume()`, setting stock price and market cap to `Infinity`.
3. **Limit orders not enforced:** `TradingEngine.processOrders()` executes orders directly at the user-entered price without checking against market price.
4. **ID collision risk:** `TradingEngine` resets `transactionIdCounter` with `5001 + Math.random() * 1000` per batch; `Main.java` passes `orderIdCounter` by value and adds a fixed `+10` offset.
5. **Knapsack memory risk & synthetic returns:** `Knapsack.java` allocates `int[n + 1][W + 1]` (large heap allocation for budgets up to `100,000` and `n = 1,000`) and computes deterministic modulo expected returns.
6. **Simulated/Hardcoded Modules:** `JwcConnectionManager` contains no networking (uses `Thread.sleep()`, `Random`, and a placeholder unsigned JWT string). `BellmanFord` and `DijkstraAlgorithm` run on hardcoded 5-node demo graphs. `MarketAnalytics` generates random price/volume series on each call.
7. **Unused code & PDF alignment:** `FloydWarshall.java` and stub methods (`analyzeMarket`, `analyzeRisk`, `viewPortfolio`) are unused. `PdfHelper.java` writes space-padded tables using proportional `Helvetica`, causing misaligned columns. `StockManager` ignores the CSV `Sector` column.

---

## Future Improvements

- Fix `BTree.splitChild` invariants and add JUnit 5 tests covering all custom data structures and algorithms.
- Guard zero-volume trades and validate limit-order execution prices in `TradingEngine`.
- Replace `int[n+1][W+1]` with scaled or 1D DP in `Knapsack`, and allow loading custom CSV graphs for Bellman-Ford/Dijkstra.
- Switch `PdfHelper` to a monospace font (`Courier`) for aligned tabular output.
- Migrate build to Maven or Gradle and remove tracked `.idea/` metadata from git.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (2 commits).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
