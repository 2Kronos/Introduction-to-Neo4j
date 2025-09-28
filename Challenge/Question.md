
### Challenge: Putting It All Together

#### Scenario Overview
The Roux Academy wants to launch a "Try Studying Abroad" program and needs your graph database expertise to:
1.  Improve their database structure for reporting
2.  Identify the most popular countries for graphic design students
3.  Find which countries attract the most A grades
4.  Build alumni networks by finding groups of students with common experiences

---

#### Challenge Tasks

**Task 1: Update Database with Full Student Names**
*   **Objective:** Create a new field containing each student's full name to improve reporting efficiency
*   **Approach:** Use `SET` to add a new property that concatenates first and last names
*   **Hint:** You'll need to update existing student nodes with a new property

**Task 2: Find Most Popular Country for Graphic Design**
*   **Objective:** Identify which country is most popular among graphic design students
*   **Approach:** Match students studying graphic design who studied abroad, then count by country
*   **Data Model Check:** Students connect to Programs via `STUDIED` relationship and to Countries via `STUDIED_ABROAD_IN`

**Task 3: Country with Most A Grades**
*   **Objective:** Find which country has the highest number of A grades (absolute count, not percentage)
*   **Approach:** Match students who studied abroad and obtained A grades, then group by country
*   **Data Model Check:** Students connect to Grades via `OBTAINED` relationship

**Task 4: Find Alumni Groups for Networking**
*   **Objective:** Find sets of at least 5 students who share the same country of study, course, and graduation year
*   **Approach:** Use `MATCH` with multiple relationships, then `COLLECT` and `GROUP BY` with a `HAVING` condition (via `WITH` + `WHERE`)
*   **Hint:** Refer back to the "Counting and aggregating data" section for grouping techniques

---

#### Troubleshooting Tips

1.  **Check the Data Model:**
    *   Review what nodes connect to what other nodes
    *   Verify relationship directions
    *   Reference the data model in course GitHub or previous chapters

2.  **Case Sensitivity:**
    *   Labels: `:Student` vs `:student`
    *   Relationship Types: `:STUDIED_ABROAD_IN` vs `:studied_abroad_in`
    *   Properties: `first` vs `First`

3.  **Verify Exact Matches:**
    *   Ensure labels, relationship types, and properties in your queries match the database exactly
    *   Double-check your variable references

4.  **Unexpected Results?**
    *   Start with simple `MATCH` queries to verify your patterns work
    *   Use `LIMIT` to test queries on small datasets first
    *   Remember relationship direction matters

---

