# A-singly-linked-list-driven-by-a-fuzzy-evolutionary-algorithm
Generic Singly Linked List paired with a bounded Fuzzy Evolutionary Algorithm in Java (GPL-3.0) for dynamic membership mutation and heuristic state modeling.

# Fuzzy Evolutionary Singly Linked List

**Author:** Ayumi Kiyomizu  
**Language:** Java  
**License:** GNU General Public License v3.0 (`GPL-3.0`)  
**Package:** `dva.lpi`

---

## Overview
A clean, open-source proof of concept combining a generic **Singly Linked List** with a bounded **Fuzzy Evolutionary Algorithm** in Java. Rather than storing static scalar values, each node encapsulates a labeled fuzzy state (`FuzzyOutput`) whose degree of membership mutates and adapts across evolutionary passes while remaining strictly clamped within valid probability/membership bounds (\([0.0, 1.0]\)).

This repository demonstrates custom generic data-structure engineering, bounded type parameters (`<T extends FuzzyOutput>`), and stochastic state mutation without external dependencies.

---

## Project Architecture (`package dva.lpi`)

| File / Class | Responsibility |
| :--- | :--- |
| **`FuzzyOutput.java`** | Models a linguistic state (`label`) paired with a continuous `degreeOfMembership` value in \([0.0, 1.0]\). |
| **`Node.java` (`Node<T>`)** | Generic linked-list node holding a payload `data` and a pointer reference to `next`. |
| **`SinglyLinkedList.java` (`SinglyLinkedList<T>`)** | Custom generic singly linked list supporting sequential insertion (`add`), console traversal (`display`), and reset (`clear`). |
| **`FuzzyEvolutionaryAlgorithm.java`** | Traverses the linked list and applies bounded stochastic mutations (\(\Delta \in [-0.05, +0.05]\)) to each node's degree of membership, clamping results to \([0.0, 1.0]\). |
| **`Main.java`** | Entry-point demonstration initializing linguistic states (`Low`, `Medium`, `High`), running an evolutionary generation, and printing pre- and post-mutation states. |

---

## Quick Start

### Prerequisites
* **Java Development Kit (JDK) 11+**

### Compile & Run from Terminal
From the root directory of the repository:

```bash
javac -d . *.java
java dva.lpi.Main
```

### Sample Output
```text
Initial List:
Label: Low, Degree of Membership: 0.2
Label: Medium, Degree of Membership: 0.5
Label: High, Degree of Membership: 0.8

Evolved List:
Label: Low, Degree of Membership: 0.1842...
Label: Medium, Degree of Membership: 0.5319...
Label: High, Degree of Membership: 0.7764...
```

---

## Roadmap & Future Extensions
* [ ] Add multi-generation evolution loops with configurable fitness selection and pruning thresholds.
* [ ] Implement JUnit 5 unit tests verifying boundary clamping at $0.0$ and $1.0$.
* [ ] Port the linked structure and mutation engine to **Rust** (`Option<Box<Node<T>>>`) to compare memory layout and zero-cost abstractions against JVM execution.

---

## License
This project is licensed under the **GNU General Public License v3.0** — see the [`LICENSE`](LICENSE) file for full terms.
