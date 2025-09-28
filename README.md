# Neo4j Learning Journey: Introduction to Neo4j

![Neo4j_AIM](https://github.com/user-attachments/assets/88a440d4-8d06-4188-accf-5638f4826876)



This repository contains my personal notes, key takeaways, and code snippets from completing the **"Introduction to Neo4j"** course on LinkedIn Learning, instructed by Ljubica Lazarevic.

The notes are structured for clarity and easy revision, focusing on the core concepts of graph databases and the Cypher query language. They are written in a format suitable for [Obsidian](https://obsidian.md/) but are universally readable.

## 📖 Overview

As part of my university's Database Systems 3 curriculum, we explored database technologies beyond the traditional relational model. This course provided a deep dive into **graph databases**, teaching me how to model, query, and manage highly connected data using **Neo4j**.

## 🗂️ Contents

The notes are organized by course chapters and cover the following key areas:

*   **Graph Database Fundamentals:** What they are, why they are different, and when to use them.
*   **The Cypher Query Language:** From basic `MATCH` and `RETURN` statements to complex multi-hop traversals and aggregations.
*   **Data Operations:** How to `CREATE`, `SET`, `REMOVE`, and `DELETE` nodes and relationships.
*   **Practical Application:** Hands-on experience querying the "Roux Academy" dataset to solve connected data problems.

### Course Chapter Notes

- **Chapter 2: Getting Started**
  - Hello, World! in Cypher
  - Basic data creation and exploration

- **Chapter 3: Reading Data**
  - `MATCH`ing nodes and relationships
  - Counting and aggregating data with `COUNT`, `COLLECT`
  - Traversing paths "Beyond One Hop"
  - Using `WHERE` and `ORDER BY` for filtering and sorting

- **Chapter 4: Writing Data**
  - `CREATE`ing new nodes and relationships
  - `SET`ting properties and labels
  - `REMOVE`ing properties and labels
  - `DELETE`ing data with `DETACH DELETE`

## 🚀 How to Use This Repository

1.  **Browse the Notes:** The main notes are in the root directory. Each file corresponds to a major topic from the course.
2.  **Review Code Snippets:** All Cypher queries are formatted in code blocks for easy copying and pasting into the Neo4j Browser.
3.  **Learn the Concepts:** The notes explain not just the "how" but also the "why" behind each concept, making them beginner-friendly.

## 🔗 Course & Data

- **Official Course Link:** [Introduction to Neo4j on LinkedIn Learning](https://www.linkedin.com/learning/introduction-to-neo4j)
- **Instructor:** [Ljubica Lazarevic](https://www.linkedin.com/learning/instructors/ljubica-lazarevic)
- **Course Dataset:** The "Roux Academy" dataset, used throughout the course, is available via the [Neo4j Sandbox](https://neo4j.com/sandbox/).

## 📈 Key Learnings

- The power of **"Joins on Write"** in graph databases for high-performance relationship traversal.
- How to identify **"graphy questions"** that are ideal for a graph database.
- The ability to model real-world domains intuitively using nodes, relationships, and properties.
- The importance of **labels and relationship types** for performance and query accuracy.

---

# Cypher Query Reference

### Block 1: Creating Nodes and a Relationship

```cypher
CREATE (learner:Learner {name:'Lju'}),
       (hello:Greeting {message:'Hello, World!'}),
       (learner)-[r:SAYS]->(hello)
```

### Block 2: Matching and Returning a Node

```cypher
MATCH (me:Learner)
RETURN me
```

### Block 3: Matching a Pattern and Using Wildcards

```cypher
MATCH (learner:Learner)-[rel]-(greeting:Greeting)
RETURN *
```

### Block 4: Returning All Nodes with a Limit

```cypher
MATCH (n)
RETURN n LIMIT 10
```

### Block 5: Filtering by Label

```cypher
MATCH (n:Student)
RETURN n LIMIT 10
```

### Block 6: Filtering by Property (Without a Label)

```cypher
MATCH (n {first:'Alia'})
RETURN n
```

### Block 7: Combined Label and Property Filter

```cypher
MATCH (n:Student {first:'Alia'})
RETURN n
```

### Block 8: Using the WHERE Clause

```cypher
MATCH (n:Student)
WHERE n.first = 'Alia'
RETURN n
```

### Block 9: Using a Comparison Operator in WHERE

```cypher
MATCH (n:Year)
WHERE n.value > 2006
RETURN n
```

### Block 10: Basic Relationship Pattern Matching

```cypher
MATCH (s:Student {first:'Alia'})--(c:Country)
RETURN *
```

### Block 11: Specific Relationship Type and Direction

```cypher
MATCH (s:Student {first:'Alia'})-[:STUDIED_ABROAD_IN]->(c:Country)
RETURN *
```

### Block 12: Filtering on Relationship Properties

```cypher
MATCH (s:Student)-[r:OBTAINED]->()
WHERE r.gpa >3.98
RETURN s.first, s.last, r.gpa
```

### Block 13: Combining Filters with AND

```cypher
MATCH (s:Student)-[r:OBTAINED]->()
WHERE r.gpa >3.0 AND s.first = 'Alia'
RETURN s.first, s.last, r.gpa
```

### Block 14: Aliasing Return Values with AS

```cypher
MATCH (s:Student)-[r:OBTAINED]->()
WHERE r.gpa >3.0 AND s.first = 'Alia'
RETURN s.first AS Name, s.last AS `Family Name`, r.gpa AS GPA
```

### Block 15: Using the COUNT() Function

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
RETURN count(s) AS `Students Abroad`
```

### Block 16: Using OR and COLLECT() with String Concatenation

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WHERE s.first = 'Alia' OR s.first = 'Colleen'
RETURN collect(s.first + ' ' + s.last) AS Name, c.name AS Country
```

### Block 17: Using the WITH Clause

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WITH collect(s) AS students, c
RETURN size(students) AS `Number of Students`, c.name AS Country
```

### Block 18: Using ORDER BY for Sorting

```cypher
MATCH (s:Student)
RETURN s.first, s.last ORDER BY s.first LIMIT 10
```

### Block 19: Sorting in DESCending Order

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WITH collect(s) AS students, c
RETURN size(students) AS Students, c.name AS Country ORDER BY Students DESC
```

### Block 20: Using WHERE with WITH

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WITH collect(s) AS students, c WHERE size(students) >= 150
RETURN size(students) AS `Number of Students`, c.name AS Country
```

### Block 21: Multiple Match Patterns with Anonymous Nodes

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(:Country {name:"Greece"}),
      (s)-[:GRADUATED_IN]->(:Year {value:2011})
RETURN s.first, s.last
```

### Block 22: Complex Single-Line Pattern

```cypher
MATCH (:Year {value:2011})<-[:GRADUATED_IN]-(s:Student)-[:STUDIED_ABROAD_IN]->(:Country {name:"Greece"})
RETURN s.first, s.last
```

### Block 23: Variable-Length Relationships

```cypher
MATCH (s1:Student {first:"Ardella", last:"Eaton"})-[*0..2]-(s2:Student)
RETURN DISTINCT s2.first, s2.last
```

### Block 24: Typed Variable-Length Relationships

```cypher
MATCH (s1:Student {first:"Ardella", last:"Eaton"})-[:STUDIED *0..2]-(s2:Student)
RETURN s2.first, s2.last
```

### Block 25: Finding Shortest Path

```cypher
MATCH (s1:Student {first:'Ardella', last:'Eaton'}),
      (s2:Student {first:'Christiana', last:'Boone'}),
      p=shortestpath((s1)-[*]-(s2))
RETURN p
```

### Block 26: Creating a Node with Label and Properties

```cypher
CREATE (:Learner {name:'Lju'})
```

### Block 27: Creating Multiple Nodes Sequentially

```cypher
CREATE (:Learner {name:'Alia'})
```

### Block 28: Creating Relationships Between Existing Nodes

```cypher
MATCH (lju:Learner {name:'Lju'})
MATCH (alia:Learner {name:'Alia'})
CREATE (lju)-[:KNOWS {since:20210101}]->(alia)
```

### Block 29: Creating Nodes and Relationship in One Statement

```cypher
CREATE (:Learner {name:'Jo'})-[:KNOWS]->(:Learner {name:'Su'})
```

### Block 30: Verifying the Created Data

```cypher
MATCH (l:Learner)
RETURN l
```

### Block 31: Updating Relationship Properties with SET

```cypher
MATCH (:Learner {name:'Lju'})-[r:KNOWS]->(:Learner {name:'Alia'})
SET r.since = 19990101
```

### Block 32: Adding New Node Properties

```cypher
MATCH (lju:Learner {name:'Lju'})
SET lju.twitter = 'ellazal'
```

### Block 33: Adding Labels to Nodes

```cypher
MATCH (alia:Learner {name:'Alia'})
SET alia:OffCampus
```

### Block 34: Verifying the Changes

```cypher
MATCH (l:Learner)
WHERE l.name = 'Alia' or l.name = 'Lju'
RETURN l
```

### Block 35: Removing Properties with REMOVE

```cypher
MATCH (lju:Learner {name:'Lju'})
REMOVE lju.twitter
```

### Block 36: Removing Labels from Nodes

```cypher
MATCH (alia:Learner {name:'Alia'})
REMOVE alia:OffCampus
```

### Block 37: Final Verification

```cypher
MATCH (l:Learner)
WHERE l.name = 'Alia' or l.name = 'Lju'
RETURN l
```

### Block 38: Creating Initial Test Data

```cypher
CREATE (:Learner {name:'Lju'})-[:KNOWS {since:20210101}]->(alia:Learner {name:'Alia'})
CREATE (:Learner {name:'Jo'})-[:KNOWS]->(:Learner {name:'Su'})
```

### Block 39: Deleting a Node and Its Relationships

```cypher
MATCH (l:Learner {name:'Lju'})
DETACH DELETE l
```

### Block 40: Deleting Only a Relationship

```cypher
MATCH (:Learner {name:'Jo'})-[r:KNOWS]->(:Learner {name:'Su'})
DELETE r
```

### Block 41: Deleting All Nodes of a Type

```cypher
MATCH (l:Learner)
DETACH DELETE l
```

### Block 42: Recreating Test Data

```cypher
CREATE (:Learner {name:'Jo'})-[:KNOWS]->(:Learner {name:'Su'})
```

### Block 43: Changing Relationship Type

```cypher
MATCH (l1:Learner {name:'Jo'})-[r:KNOWS]->(l2:Learner {name:'Su'})
CREATE (l1)-[:FRIEND]->(l2)
DELETE r
```

### Block 44: Inspecting Relationships Without Type Filter

```cypher
MATCH (l1:Learner {name:'Jo'})-[r]->(l2:Learner {name:'Su'})
RETURN *
```

> This repository represents my personal consolidation of knowledge from the course and is not an official resource from LinkedIn Learning or Neo4j.
