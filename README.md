# LPs

## Conflict with Manager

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
