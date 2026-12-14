# MongoDB – Theory

## 1. Introduction

MongoDB is an open-source, NoSQL database management system used to store and manage large amounts of data. Unlike relational databases, MongoDB stores data in flexible, JSON-like documents.

It is designed to handle structured, semi-structured and unstructured data efficiently.

## 2. Purpose of MongoDB

MongoDB is used to:
- Store and manage application data.
- Handle large volumes of data.
- Support applications that require flexible data structures.
- Provide fast data retrieval and storage.
- Build scalable web and mobile applications.

## 3. Key Features of MongoDB

1. **Document-Oriented:** Stores data in documents rather than rows and columns.
2. **Flexible Schema:** Documents in a collection can have different fields.
3. **High Performance:** Supports efficient data retrieval and storage.
4. **Scalability:** Supports horizontal scaling using sharding.
5. **Replication:** Maintains copies of data for availability and reliability.
6. **Indexing:** Improves the speed of database queries.
7. **Aggregation:** Processes and analyzes data using aggregation pipelines.

## 4. MongoDB Architecture

MongoDB organizes data using the following structure:

- **Database:** A container that holds collections.
- **Collection:** A group of related documents.
- **Document:** An individual record stored in BSON format.
- **Field:** A key-value pair inside a document.

Example:

```json
{
  "name": "Srijan",
  "department": "Computer Technology",
  "year": 2
}
```

## 5. Important MongoDB Components

- **MongoDB Server:** Stores and manages database information.
- **MongoDB Shell (mongosh):** Command-line interface used to interact with MongoDB.
- **MongoDB Compass:** Graphical user interface used to view and manage databases.
- **MongoDB Atlas:** Cloud-based MongoDB database service.

## 6. Basic MongoDB Commands

| Command | Purpose |
|---|---|
| `show dbs` | Displays available databases |
| `use college` | Switches to or creates a database |
| `show collections` | Displays collections |
| `db.createCollection("students")` | Creates a collection |
| `db.students.insertOne()` | Inserts one document |
| `db.students.find()` | Retrieves documents |
| `db.students.updateOne()` | Updates a document |
| `db.students.deleteOne()` | Deletes a document |

## 7. Applications of MongoDB

- E-commerce applications
- Social networking platforms
- Content management systems
- Real-time applications
- Banking and financial applications
- Internet of Things (IoT) applications

## 8. Advantages of MongoDB

- Flexible data model.
- Easy handling of large datasets.
- High scalability.
- Supports replication and high availability.
- Suitable for modern web applications.

## 9. Limitations of MongoDB

- Requires careful schema design for complex applications.
- Joins can be less straightforward than in relational databases.
- Data duplication may occur due to document-based storage.
- Not always the best choice for applications requiring complex relational transactions.

## 10. Conclusion

MongoDB is a powerful NoSQL database management system that stores data in flexible documents. Its scalability, performance and flexible schema make it suitable for modern full-stack web applications.
