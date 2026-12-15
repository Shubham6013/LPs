# LPs

# Conflict with Manager

### S – Situation
In my previous organization, we were developing a feature that involved retrieving and processing a large volume of data from data cubes. My manager wanted us to use Entity Framework Core (EF Core), as it was already the standard ORM across our application. However, I believed Dapper would be a better choice for this particular use case because of its read-heavy workload and complex SQL queries.

### T – Task
My responsibility was to communicate my concerns and propose an approach that could provide better query performance without compromising maintainability or consistency with our existing architecture.

### A – Action
I arranged a discussion with my manager and explained the technical differences between EF Core and Dapper.

I highlighted that Dapper is a lightweight micro-ORM with minimal abstraction overhead, gives us direct control over SQL execution, and is particularly useful for complex queries involving multiple joins, aggregations, and large datasets.

I also acknowledged EF Core's strengths, such as LINQ, change tracking, relationship management, and easier CRUD implementation.

Instead of insisting on using Dapper everywhere, I proposed a hybrid approach:
- Use Dapper for complex, read-heavy queries where we were fetching large volumes of data from the cubes.
- Use EF Core for standard CRUD operations, inserts, updates, and scenarios where we needed change tracking.

I also suggested comparing both approaches using representative queries to validate the decision rather than relying purely on assumptions.

### R – Result
After discussing the trade-offs, my manager agreed with the hybrid approach.

We decided to use both technologies based on their strengths. This allowed us to maintain consistency with our existing architecture while having greater control over performance-critical queries.

The experience taught me that disagreements should be handled through technical reasoning, open communication, and collaboration rather than personal preferences. Sometimes the best engineering solution is not choosing one technology over another, but knowing where each one adds the most value.



# Tell me about a time you failed. How did you deal with it?

### Situation

At Datalink, I was working on Care Co, a healthcare application we were building from scratch. I was responsible for developing backend functionality across modules such as member management, assessments and care plans.

We were working with a tight delivery deadline, and there was pressure to complete multiple features within a short development cycle.

### Task

I was responsible for delivering one of the backend modules on time while ensuring that the functionality worked correctly across different user scenarios.

### Action

In my eagerness to meet the deadline, I focused heavily on completing the implementation and validating the primary use case. I didn't allocate enough time for edge-case testing.

For example, while implementing **[mention the actual module or feature]**, I tested the normal workflow but missed a scenario involving **[specific input, permission, or data condition]**.

During QA, this issue was identified. I realized that although the implementation worked for the expected scenario, it wasn't sufficiently tested for less common cases.

I immediately informed my team, took responsibility and started investigating the issue. I reproduced it, identified the root cause, fixed the implementation and expanded the test scenarios to cover the missing cases.

I also reviewed the surrounding functionality to ensure the fix hadn't introduced regressions.

More importantly, I changed my estimation approach. I started explicitly accounting for testing and validation time instead of allocating almost all the available time to implementation.

### Result

We resolved the issue and completed the functionality after additional validation.

The experience changed how I approached tight deadlines. I learned that delivering code on time isn't enough; the feature must also be reliable across realistic scenarios.

Since then, I've been more deliberate about testing edge cases, communicating delivery risks early and balancing implementation speed with quality.
