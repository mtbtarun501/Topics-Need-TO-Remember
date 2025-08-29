# Topics-Need-TO-RememberTypes of DBMS (with examples)

Hierarchical DBMS

How it works: Data is stored like a tree (parent → child). Each child has only one parent.

Real-world example: Windows Registry or an organization chart (CEO → Managers → Employees).

Limitation: Difficult if a child needs multiple parents.
===========================================================================================================================================

Network DBMS

How it works: Data stored as records, connected by links (supports many-to-many).

Real-world example: Telecom billing systems → a customer can have multiple phone lines, and a phone line can belong to multiple services.

Limitation: Complex structure, harder to maintain.

===========================================================================================================================================
Relational DBMS (RDBMS)

How it works: Data stored in tables (rows & columns) with relationships between them.

Real-world example: Banking system → Customers table linked with Accounts table (one customer can have many accounts).

Most common today → MySQL, PostgreSQL, Oracle.


===========================================================================================================================================
Object-Oriented DBMS

How it works: Stores data as objects (like in programming) — supports images, videos, complex data types.

Real-world example: Medical imaging system → storing MRI scan objects along with patient data.


===========================================================================================================================================
NoSQL DBMS

How it works: Stores unstructured or semi-structured data (key-value, document, column, graph).

Real-world example:

MongoDB: E-commerce product catalog (different products have different attributes).

Redis: Real-time session storage in payment apps.


===========================================================================================================================================
Neo4j: Social media networks (friends, likes, connections).
===========================================================================================================================================
🔹 Relationships in DBMS

One-to-Many (1:M)

Meaning: One record in table A → many records in table B.

Real-world example:

One Teacher → Many Students

One Customer → Many Orders (in Amazon)

===========================================================================================================================================
Many-to-Many (M:M)

Meaning: Many records in table A ↔ many records in table B.

Real-world example:

Students ↔ Courses → A student takes many courses, each course has many students.

Users ↔ Roles (in an app) → A user can have multiple roles (Admin, Editor), and a role belongs to many users.

In RDBMS, handled using a junction table (e.g., student_courses).

👉 In your payment application context (since you’re a DBA intern):

1:M Example: One Merchant → Many Transactions.

M:M Example: A Customer can use many Payment Methods (UPI, Card, Wallet), and each Payment Method can be used by many customers.
