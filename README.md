# Music-Festival-Event-Management-System
Sunbeat Music Festival is a fictional multi-day event. The festival features a wide array of musical performances across various stages, alongside a diverse lineup of non-musical entertainment options, providing a comprehensive and vibrant festival experience.
## Introduction 
This report describes the design and implementation of an integrated database system for managing a music festival. The system encompasses attendee registration, ticketing, camping options, artist performances, stage scheduling, and non-musical entertainment. Accordingly, the project covers the analysis of raw data, designing a relational schema, normalizing data, and creating a MySQL database with relevant queries to illustrate how it works.
## Assumptions and Ambiguities
The provided raw data contains the names of attendees, their e-mail addresses, and phone numbers. A new column was added called 'camping_id', and 400 random attendees were assigned a value ranging from 1 to 5. The remaining attendees have NULL for 'camping_id'. Ticket types were simulated with mapping onto ticket IDs. Additional tables, such as Artists, Stages, Performances, and Non_Musical_Entertainment, were created to represent the complete music festival. Assumptions about the structure and attributes of these entities were made based on typical operations of the festival.
## Entity-Relationship Diagram (ERD)
Insert ERD diagram here showing entities: Attendees, Tickets, Camping, Artists, Stages, Performances, NonMusicalEntertainment. Include cardinality and optionality.
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/9c1d1857-e1c8-4b23-bfdb-84e5e66de80a" />

## Normalization Process
The data was normalized to 3rd Normal Form (3NF) as follows:
- 1NF: All attributes contain atomic values.
- 2NF: All non-key attributes are fully functionally dependent on the primary key.
- 3NF: No transitive dependencies exist among non-key attributes.

## DB Construction
SQL Queries 
Query 1: Retrieving Query (across 2+ tables)
<img width="900" height="363" alt="image" src="https://github.com/user-attachments/assets/f8af55b4-4324-4df4-b081-ad66bcb04d52" />

The query result,
<img width="900" height="596" alt="image" src="https://github.com/user-attachments/assets/c641de51-acf8-43dd-a159-f11fe4937641" />
The purpose of the query:
To retrieve the necessary information from the tables joined.

## Query 2: Update Query (across 2+ tables)
The data in the table before running the update query
<img width="898" height="278" alt="image" src="https://github.com/user-attachments/assets/e3333b5d-c009-49f0-8880-dc39ac8e6e38" />
The result after running the query.
<img width="900" height="334" alt="image" src="https://github.com/user-attachments/assets/431d2bee-0e25-48af-9a63-a113010a0d9d" />
The purpose of the query:
Update the ticket type for attendees who have tickets_id (7,8,9 and 10) to luxury as their ticket_type.

## Query 3: Delete Query (across 2+ tables)
<img width="900" height="233" alt="image" src="https://github.com/user-attachments/assets/9186f768-e382-423e-a4cc-a15d63b5b8a8" />
The result of the query.
<img width="900" height="396" alt="image" src="https://github.com/user-attachments/assets/b95c6b48-9276-4450-8dc1-b14c96cf081e" />
The purpose of the query:
Delete zone A and B location from the camping table.

## Query 4: Multi-row Function & Grouping Query (across 3+ tables) 
<img width="900" height="374" alt="image" src="https://github.com/user-attachments/assets/41a6fd9a-af62-4a65-8acd-ff3a1a01e969" />
The purpose of the query:
Count how many performances each artist has and group by genre.

## Query 5: Subquery Query (across 3+ tables)
<img width="900" height="510" alt="image" src="https://github.com/user-attachments/assets/49ddcb4a-7b05-437b-a50c-add81ccf741d" />
 
The purpose of the query:
Find attendees who are assigned to camping types that offer 'private shower' and have tickets priced above 100.

## Discussion
The database was designed and implemented in MySQL successfully. It supports attendee registration, ticket tracking, camping assignments, artist scheduling, stage management, and non-musical entertainment. The queries show the ability to retrieve, update, delete, and analyze data across multiple tables. Normalization through ERD ensured data integrity with minimal redundancy. The implementation entailed some minor adjustments to simulate random allocation of tickets and camping assignments and, therefore, real operations of the festival.
References
- Elmasri, R., & Navathe, S. B. (2016). Fundamentals of Database Systems.
- MySQL Documentation: https://dev.mysql.com/doc/
