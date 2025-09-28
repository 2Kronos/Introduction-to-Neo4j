# Hello world 

### Block 1: Creating Nodes and a Relationship

```cypher
CREATE (learner:Learner {name:'Lju'}),
       (hello:Greeting {message:'Hello, World!'}),
       (learner)-[r:SAYS]->(hello)
```

This block is for creating the graph structure. Since it's our first code block, the table will be comprehensive.

| Syntax          | Meaning                                                                               |
| --------------- | ------------------------------------------------------------------------------------- |
| `CREATE`        | Clause used to create nodes, relationships, or patterns in the database.              |
| `( )`           | Parentheses are used to define a node.                                                |
| `learner`       | A variable assigned to the node for later reference.                                  |
| `:Learner`      | A label applied to the node, classifying it as part of a group.                       |
| `{ }`           | Curly braces define the properties (key-value pairs) of a node or relationship.       |
| `name:'Lju'`    | A property where the key is `name` and the value is the string `'Lju'`.               |
| `,`             | A comma is used to separate multiple items in a list (nodes, relationships, etc.).    |
| `[ ]`           | Square brackets are used to define a relationship.                                    |
| `r`             | A variable assigned to the relationship for later reference.                          |
| `:SAYS`         | The type of the relationship.                                                         |
| `->`            | The arrowhead defines the direction of the relationship (from `learner` to `hello`).  |
| `-`             | A single dash (without an arrowhead) is part of the pattern syntax for relationships. |



### Block 2: Matching and Returning a Node

```cypher
MATCH (me:Learner)
RETURN me
```

This block introduces two new keywords for reading data from the graph.

| Syntax   | Meaning                                                                          |
| -------- | -------------------------------------------------------------------------------- |
| `MATCH`  | Clause used to search for patterns that exist in the graph.                      |
| `RETURN` | Clause used to specify which nodes, relationships, or properties to display.     |



### Block 3: Matching a Pattern and Using Wildcards

```cypher
MATCH (learner:Learner)-[rel]-(greeting:Greeting)
RETURN *
```

This block introduces new syntax for flexible pattern matching and returning all variables.

| Syntax                | Meaning                                                                                             |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| `[rel]`               | Defines a relationship variable `rel` without specifying its type or direction.                     |
| `-` (at the end)      | A dash without an arrowhead defines a relationship with no specified direction (i.e., bidirectional). |
| `*`                   | The asterisk wildcard in the `RETURN` clause means "return all variables that are in scope."        |

---
# Matching nodes

### Block 4: Returning All Nodes with a Limit

```cypher
MATCH (n)
RETURN n LIMIT 10
```

This block introduces a new function for controlling the size of your result set.

| Syntax      | Meaning                                                                  |
| ----------- | ------------------------------------------------------------------------ |
| `n`         | A single-letter variable for a node, commonly used when no label is specified. |
| `LIMIT`     | A clause used to restrict the number of records in the result.           |
| `10`        | An integer value specifying the maximum number of records to return.     |



### Block 5: Filtering by Label

```cypher
MATCH (n:Student)
RETURN n LIMIT 10
```

This block reinforces previous concepts. There is **no new syntax** to explain in this block, as `MATCH (n:Label)`, `RETURN`, and `LIMIT` have already been covered.



### Block 6: Filtering by Property (Without a Label)

```cypher
MATCH (n {first:'Alia'})
RETURN n
```

This block shows a concise way to filter nodes based on a property, without using a label.

| Syntax           | Meaning                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| `{first:'Alia'}` | A property filter placed directly inside the node pattern. This matches any node with this property, regardless of its label. |



### Block 7: Combined Label and Property Filter

```cypher
MATCH (n:Student {first:'Alia'})
RETURN n
```

This block combines a label and property filter for a more efficient query. There is **no new syntax** to explain, as this combines `:Label` and `{property:'value'}` which have been covered.



### Block 8: Using the WHERE Clause

```cypher
MATCH (n:Student)
WHERE n.first = 'Alia'
RETURN n
```

This block introduces the `WHERE` clause, a fundamental tool for filtering results.

| Syntax          | Meaning                                                                                |
| --------------- | -------------------------------------------------------------------------------------- |
| `WHERE`         | Clause used to filter patterns by applying constraints, often using property comparisons. |
| `n.first`       | Dot notation used to access the property of a node or relationship variable.           |
| `=`             | The equality operator, used to compare if two values are the same.                     |



### Block 9: Using a Comparison Operator in WHERE

```cypher
MATCH (n:Year)
WHERE n.value > 2006
RETURN n
```

This block introduces a new comparison operator for numerical (or other comparable) values.


---

# Matching nodes and relationships

### Block 10: Basic Relationship Pattern Matching

```cypher
MATCH (s:Student {first:'Alia'})--(c:Country)
RETURN *
```

This block demonstrates matching a pattern based on the existence of *any* relationship between two nodes.

| Syntax        | Meaning                                                                                             |
| ------------- | --------------------------------------------------------------------------------------------------- |
| `--`          | A pattern for an undirected relationship of any type. It will match a connection in either direction. |
| `:Country`    | A new node label (`Country`) that we haven't used in a `MATCH` clause before.                       |



### Block 11: Specific Relationship Type and Direction

```cypher
MATCH (s:Student {first:'Alia'})-[:STUDIED_ABROAD_IN]->(c:Country)
RETURN *
```

This block refines the previous query by specifying the exact relationship type and its direction for better performance and accuracy.

| Syntax               | Meaning                                                                                |
| -------------------- | -------------------------------------------------------------------------------------- |
| `-[:STUDIED_ABROAD_IN]->` | Defines a relationship with a specific type (`STUDIED_ABROAD_IN`) and direction.     |



### Block 12: Filtering on Relationship Properties

```cypher
MATCH (s:Student)-[r:OBTAINED]->()
WHERE r.gpa >3.98
RETURN s.first, s.last, r.gpa
```

This block introduces accessing relationship properties and returning specific node/relationship properties.

| Syntax          | Meaning                                                                                |
| --------------- | -------------------------------------------------------------------------------------- |
| `[r:OBTAINED]`  | A relationship variable `r` with a specified type `OBTAINED`.                          |
| `()`            | An anonymous node. The parentheses are empty because we don't need to reference this node later in the query. |
| `r.gpa`         | Using dot notation to access a property (`gpa`) on a relationship variable.            |
| `s.first`       | Returning a specific property of a node, rather than the entire node.                  |



### Block 13: Combining Filters with AND

```cypher
MATCH (s:Student)-[r:OBTAINED]->()
WHERE r.gpa >3.0 AND s.first = 'Alia'
RETURN s.first, s.last, r.gpa
```

This block introduces a logical operator to combine multiple conditions in a `WHERE` clause.

| Syntax | Meaning                                                         |
| ------ | --------------------------------------------------------------- |
| `AND`  | A logical operator used to combine multiple conditions. All conditions must be true for a match. |



### Block 14: Aliasing Return Values with AS

```cypher
MATCH (s:Student)-[r:OBTAINED]->()
WHERE r.gpa >3.0 AND s.first = 'Alia'
RETURN s.first AS Name, s.last AS `Family Name`, r.gpa AS GPA
```

This block introduces the ability to rename or alias the columns in your result set.

| Syntax          | Meaning                                                                                |
| --------------- | -------------------------------------------------------------------------------------- |
| `AS`            | A keyword used to assign an alias (a new name) to a returned column.                   |
| `` `Family Name` `` | Backticks are used to define an alias that contains spaces or special characters.    |

----

# Counting and aggregating data 

### Block 15: Using the COUNT() Function

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
RETURN count(s) AS `Students Abroad`
```

This block introduces the first aggregation function for counting results.

| Syntax        | Meaning                                                                                |
| ------------- | -------------------------------------------------------------------------------------- |
| `count(s)`    | An aggregation function that counts the number of occurrences of the variable `s`.     |


### Block 16: Using OR and COLLECT() with String Concatenation

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WHERE s.first = 'Alia' OR s.first = 'Colleen'
RETURN collect(s.first + ' ' + s.last) AS Name, c.name AS Country
```

This block introduces multiple new concepts: logical OR, string operations, and collection functions.

| Syntax               | Meaning                                                                                |
| -------------------- | -------------------------------------------------------------------------------------- |
| `OR`                 | A logical operator used to combine conditions where at least one must be true.         |
| `collect()`          | An aggregation function that gathers multiple values into a list (collection).          |
| `s.first + ' ' + s.last` | String concatenation using the `+` operator to combine multiple values into one string. |


### Block 17: Using the WITH Clause

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WITH collect(s) AS students, c
RETURN size(students) AS `Number of Students`, c.name AS Country
```

This block introduces the `WITH` clause for piping results between query parts.

| Syntax        | Meaning                                                                                |
| ------------- | -------------------------------------------------------------------------------------- |
| `WITH`        | A clause that pipes results from one part of a query to the next, allowing for intermediate processing. |
| `size()`      | A function that returns the number of items in a list or collection.                   |


### Block 18: Using ORDER BY for Sorting

```cypher
MATCH (s:Student)
RETURN s.first, s.last ORDER BY s.first LIMIT 10
```

This block introduces sorting results in a specific order.

| Syntax      | Meaning                                                                                |
| ----------- | -------------------------------------------------------------------------------------- |
| `ORDER BY`  | A clause used to sort the result set based on one or more properties or expressions.   |


### Block 19: Sorting in DESCending Order

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WITH collect(s) AS students, c
RETURN size(students) AS Students, c.name AS Country ORDER BY Students DESC
```

This block introduces controlling the direction of sorting.

| Syntax | Meaning                                                                                |
| ------ | -------------------------------------------------------------------------------------- |
| `DESC` | A modifier used with `ORDER BY` to sort results in descending (highest to lowest) order. |


### Block 20: Using WHERE with WITH

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(c:Country)
WITH collect(s) AS students, c WHERE size(students) >= 150
RETURN size(students) AS `Number of Students`, c.name AS Country
```

This block demonstrates filtering on aggregated results using `WHERE` with `WITH`.

| Syntax           | Meaning                                                                                |
| ---------------- | -------------------------------------------------------------------------------------- |
| `>=`             | The "greater than or equal to" comparison operator.                                    |

---

# Beyond one hop 



### Block 21: Multiple Match Patterns with Anonymous Nodes

```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(:Country {name:"Greece"}),
      (s)-[:GRADUATED_IN]->(:Year {value:2011})
RETURN s.first, s.last
```

This block shows using multiple match patterns in a single `MATCH` clause with anonymous nodes.

| Syntax | Meaning |
|--------|---------|
| *No new syntax* | All elements in this query (`MATCH`, `-[:TYPE]->`, `{property:"value"}`, etc.) have been explained in previous blocks. |


### Block 22: Complex Single-Line Pattern

```cypher
MATCH (:Year {value:2011})<-[:GRADUATED_IN]-(s:Student)-[:STUDIED_ABROAD_IN]->(:Country {name:"Greece"})
RETURN s.first, s.last
```

This block demonstrates a more complex pattern in a single line, showing bidirectional relationship reading. There is **no new syntax** to explain.

### Block 23: Variable-Length Relationships

```cypher
MATCH (s1:Student {first:"Ardella", last:"Eaton"})-[*0..2]-(s2:Student)
RETURN DISTINCT s2.first, s2.last
```

This block introduces variable-length relationships and the `DISTINCT` keyword.

| Syntax | Meaning |
|--------|---------|
| `[*0..2]` | A variable-length relationship pattern that matches paths of 0 to 2 relationships long. |
| `DISTINCT` | A modifier that removes duplicate records from the result set. |

### Block 24: Typed Variable-Length Relationships

```cypher
MATCH (s1:Student {first:"Ardella", last:"Eaton"})-[:STUDIED *0..2]-(s2:Student)
RETURN s2.first, s2.last
```

This block shows how to specify relationship types in variable-length patterns.

| Syntax | Meaning |
|--------|---------|
| `[:STUDIED *0..2]` | A variable-length relationship that only follows relationships of type `STUDIED`. |



### Block 25: Finding Shortest Path

```cypher
MATCH (s1:Student {first:'Ardella', last:'Eaton'}),
      (s2:Student {first:'Christiana', last:'Boone'}),
      p=shortestpath((s1)-[*]-(s2))
RETURN p
```

This block introduces the `shortestpath()` function and path variables.

| Syntax | Meaning |
|--------|---------|
| `p=` | Assigning a variable to a path (sequence of nodes and relationships). |
| `shortestpath()` | A function that finds the shortest path between two nodes. |
| `[*]` | A variable-length relationship without bounds, meaning "any number of hops". |

---

# Creating data

### Block 26: Creating a Node with Label and Properties

```cypher
CREATE (:Learner {name:'Lju'})
```

This block reinforces the `CREATE` syntax we saw earlier. There is **no new syntax** to explain in this block, as all elements (`CREATE`, `:Label`, `{property:'value'}`) were covered in Block 1.
- Not rea


### Block 27: Creating Multiple Nodes Sequentially

```cypher
CREATE (:Learner {name:'Alia'})
```

This block shows creating another node using the same pattern. There is **no new syntax** to explain.


### Block 28: Creating Relationships Between Existing Nodes

```cypher
MATCH (lju:Learner {name:'Lju'})
MATCH (alia:Learner {name:'Alia'})
CREATE (lju)-[:KNOWS {since:20210101}]->(alia)
```

This block demonstrates how to find existing nodes and then create a relationship between them, including adding properties to the relationship.

| Syntax | Meaning |
|--------|---------|
| *No new syntax* | All elements in this query (`MATCH`, `CREATE`, `-[:TYPE]->`, relationship properties `{since:20210101}`) have been explained in previous blocks. |


### Block 29: Creating Nodes and Relationship in One Statement

```cypher
CREATE (:Learner {name:'Jo'})-[:KNOWS]->(:Learner {name:'Su'})
```

This block shows the powerful pattern of creating both nodes and their connecting relationship in a single `CREATE` statement. There is **no new syntax** to explain, as this combines node creation and relationship creation patterns we've already seen.


### Block 30: Verifying the Created Data

```cypher
MATCH (l:Learner)
RETURN l
```

This final block is a simple query to retrieve all the created data. There is **no new syntax** to explain.


---

# Updating and removing data


### Block 31: Updating Relationship Properties with SET

```cypher
MATCH (:Learner {name:'Lju'})-[r:KNOWS]->(:Learner {name:'Alia'})
SET r.since = 19990101
```

This block introduces the `SET` clause for updating properties on nodes and relationships.

| Syntax | Meaning |
|--------|---------|
| `SET` | Clause used to update or create properties on nodes and relationships, or to add labels to nodes. |



### Block 32: Adding New Node Properties

```cypher
MATCH (lju:Learner {name:'Lju'})
SET lju.twitter = 'ellazal'
```

This block shows adding a completely new property to an existing node using `SET`. There is **no new syntax** to explain.



### Block 33: Adding Labels to Nodes

```cypher
MATCH (alia:Learner {name:'Alia'})
SET alia:OffCampus
```

This block demonstrates how to add additional labels to an existing node.

| Syntax | Meaning |
|--------|---------|
| `:OffCampus` | Adding a new label to an existing node. The colon syntax without parentheses is used in the `SET` clause to add labels. |


### Block 34: Verifying the Changes

```cypher
MATCH (l:Learner)
WHERE l.name = 'Alia' or l.name = 'Lju'
RETURN l
```

This block verifies the previous changes. There is **no new syntax** to explain.



### Block 35: Removing Properties with REMOVE

```cypher
MATCH (lju:Learner {name:'Lju'})
REMOVE lju.twitter
```

This block introduces the `REMOVE` clause for deleting properties from nodes and relationships.

| Syntax | Meaning |
|--------|---------|
| `REMOVE` | Clause used to remove properties from nodes and relationships, or to remove labels from nodes. |



### Block 36: Removing Labels from Nodes

```cypher
MATCH (alia:Learner {name:'Alia'})
REMOVE alia:OffCampus
```

This block shows how to remove labels from nodes using the `REMOVE` clause. There is **no new syntax** to explain.



### Block 37: Final Verification

```cypher
MATCH (l:Learner)
WHERE l.name = 'Alia' or l.name = 'Lju'
RETURN l
```

This final verification query shows the results after the removals. There is **no new syntax** to explain.

---
# Deleting your data

Excellent! These snippets demonstrate how to delete data from the graph and modify relationship types. Let's break them down.

### Block 38: Creating Initial Test Data

```cypher
CREATE (:Learner {name:'Lju'})-[:KNOWS {since:20210101}]->(alia:Learner {name:'Alia'})
CREATE (:Learner {name:'Jo'})-[:KNOWS]->(:Learner {name:'Su'})
```

This block creates some test data for our deletion examples. There is **no new syntax** to explain.


### Block 39: Deleting a Node and Its Relationships

```cypher
MATCH (l:Learner {name:'Lju'})
DETACH DELETE l
```

This block introduces the commands for deleting data from the graph.

| Syntax | Meaning |
|--------|---------|
| `DETACH DELETE` | Deletes a node and all relationships connected to it. The `DETACH` keyword ensures relationships are removed first. |


### Block 40: Deleting Only a Relationship

```cypher
MATCH (:Learner {name:'Jo'})-[r:KNOWS]->(:Learner {name:'Su'})
DELETE r
```

This block shows how to delete just a relationship while keeping the nodes intact.

| Syntax | Meaning |
|--------|---------|
| `DELETE` | Command used to delete nodes, relationships, or paths. When used without `DETACH`, it only deletes the specified elements. |



### Block 41: Deleting All Nodes of a Type

```cypher
MATCH (l:Learner)
DETACH DELETE l
```

This block demonstrates deleting all nodes with a specific label. There is **no new syntax** to explain.



### Block 42: Recreating Test Data

```cypher
CREATE (:Learner {name:'Jo'})-[:KNOWS]->(:Learner {name:'Su'})
```

This recreates data for the next example. There is **no new syntax** to explain.



### Block 43: Changing Relationship Type

```cypher
MATCH (l1:Learner {name:'Jo'})-[r:KNOWS]->(l2:Learner {name:'Su'})
CREATE (l1)-[:FRIEND]->(l2)
DELETE r
```

This block shows the pattern for "changing" a relationship type by creating a new one and deleting the old one. There is **no new syntax** to explain.



### Block 44: Inspecting Relationships Without Type Filter

```cypher
MATCH (l1:Learner {name:'Jo'})-[r]->(l2:Learner {name:'Su'})
RETURN *
```

This block demonstrates matching relationships of ANY type by omitting the relationship type in the pattern.

| Syntax | Meaning |
|--------|---------|
| `-[r]->` | A relationship pattern without a specified type, which will match relationships of any type. |
