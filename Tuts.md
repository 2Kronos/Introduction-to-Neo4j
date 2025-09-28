## Tut1 

```CYPHER
CREATE (learner:Learner {name:'Kronos'}), (greeting:Greeting {message: 'Nice to meet you'}) (learner)-[r:REPLIES]->(greeting)
```

```Cypher
MATCH (learner:Learner)-[rel]-(greeting:Greeting)

RETURN *
```

----
# Tut2 

### Challenge: Time to Answer Some Questions

#### Core Concept Summary
*   This challenge tests your ability to write Cypher queries to extract specific information from the ARU Academy dataset. You'll need to use counting, filtering, and aggregation techniques covered in previous sections.

### Questions to Answer

1.  **How many students are there in total?**
2.  **How many students have signed up to the newsletter?**
3.  **How many students have studied abroad?**
4.  **What's the most common GPA score?**
5.  **How many students from Georgia have gotten an A grade in animation?**

##### Reference Data Model
Recall the key elements of the ARU Academy data model:
*   **Nodes:** `Student`, `Country`, `State`, `Program`, `Year`, `Grade`, `Newsletter`
*   **Relationships:** `STUDIED_ABROAD_IN`, `FROM_STATE`, `STUDIED`, `GRADUATED_IN`, `OBTAINED`, `SIGNED_UP`


### Solution: Time to Answer Some Questions

#### Question 1: How many students in total are there?
**Answer:** 25,000 students

**Explanation from Transcript:**
> "The approach I used was to match all of the nodes with a student label and return the count. So my reference is s and I'm returning the count of s and there are 25,000 students in the database."

**Query:**
```cypher
MATCH (s:Student)
RETURN count(s)
```

#### Question 2: How many students have signed up to the newsletter?
**Answer:** 12,419 students

**Explanation from Transcript:**
> "The approach I used was to match all of the nodes with the student label, with the property of newsletter: YES as an inline property. And I returned the count of those. And I found there to be 12,419 students who had signed up to the newsletter."

**Query:**
```cypher
MATCH (s:Student {newsletter: 'YES'})
RETURN count(s)
```
*Alternative approach mentioned:*
```cypher
MATCH (s:Student)
WHERE s.newsletter = 'YES'
RETURN count(s)
```

#### Question 3: How many students have studied abroad?
**Answer:** 3,150 students

**Explanation from Transcript:**
> "The approach I took was to match the student node that had a STUDIED_ABROAD_IN relationship with the country node and returned the count of students. And I found there to be 3,150 students."

**Query:**
```cypher
MATCH (s:Student)-[:STUDIED_ABROAD_IN]->(:Country)
RETURN count(s)
```

#### Question 4: What's the most common GPA score?
**Answer:** 3.75

**Explanation from Transcript:**
> "The approach that I used was to match the students that had an obtained relationship with grade. And I've got a reference there for the relationship as if you recall from the data model, our GPA score is stored in that obtained relationship type. With that, I collected all of the students into a student's array. I then looked at the size of that students array which tells you how many students got the specific score. I also returned the GPA score and I'm ordering everything by common from descending order. So from the most number of students down to the lowest number of students with that GPA score. And I found the most common GPA score to be 3.75."

**Query:**
```cypher
MATCH (s:Student)-[r:OBTAINED]->(:Grade)
WITH collect(s) AS students, r.gpa AS gpa
RETURN size(students) AS common, gpa ORDER BY common DESC
```

#### Question 5: How many students from Georgia have gotten an A grade in Animation?
**Answer:** 18 students

**Explanation from Transcript:**
> "The approach that I used was to match all of the student nodes that had a relationship with the state of Georgia. I then used that same group of students and extended that relationship of studied to the program with the name of Animation and then still using that same reference to that group of students, I looked at those that had an obtained relationship with the grade node with a value of grade A and then I returned the count of those students. And I found there to be 18 students that are from the state of Georgia that studied Animation and obtained an A."

**Query:**
```cypher
MATCH (s:Student)-[:FROM]->(:State {name:'Georgia'}),
      (s)-[:STUDIED]->(:Program {name:'Animation'}),
      (s)-[:OBTAINED]->(:Grade {grade:'A'})
RETURN count(s)
```

**Note from Instructor:** There are many ways to solve these questions, and your query may look different, but as long as the answers match, that's what matters

---

