
## 🧠 Objective

Equip participants with the knowledge and hands-on experience to:

- Understand Room architecture
- Define entities, DAOs, and the database
- Perform CRUD operations
- Integrate Room with Jetpack components like `ViewModel` and `LiveData`
- Apply best practices in a modular Android project

---

## 🗓️ Duration

**5-day plan** (can be adjusted based on your lab schedule)

---

## 📘 Day 1: Introduction to Room & Setup

### Topics:

- [[What is Room|What is Room?]]
- Why use Room over SQLite directly?
- Room architecture overview
- Dependencies and Gradle setup (using Kotlin DSL)

### Activities:

- Create a new Android project or module
- Add Room dependencies using Kotlin DSL:

### Outcome:

Project is ready with Room dependencies and basic understanding of its purpose.

---

## 📘 Day 2: Defining Entities and DAOs

### Topics:

- What is an Entity?
- Primary keys, indices, and relationships
- DAO (Data Access Object) basics

### Activities:

- Create a `User` entity:

- Create a `UserDao` interface with basic queries:

### Outcome:

Participants can define entities and DAOs.

---

## 📘 Day 3: Building the Room Database

### Topics:

- Creating the RoomDatabase class
- Singleton/Dependency Injection pattern for database instance
- Using coroutines with Room

### Activities:

- Create `AppDatabase`:

- Provide a singleton instance (dependency injection) using `Room.databaseBuilder`

### Outcome:

Participants can build and initialize the Room database.

---

## 📘 Day 4: Integrating with ViewModel & LiveData

### Topics:

- Using Room with ViewModel
- Observing data with LiveData or Flow
- Repository pattern

### Activities:

- Create a `UserRepository`
- Use `LiveData` or `Flow` in DAO
- Connect ViewModel to Repository

### Outcome:

Participants can build a reactive UI with Room and Jetpack components.

---

## 📘 Day 5: Testing & Best Practices

### Topics:

- Writing unit tests for DAOs
- Using in-memory Room database for testing
- Migration strategies
- Performance tips

### Activities:

- Write tests using `JUnit` and `Robolectric` or `AndroidX Test`
- Discuss modularization and separation of concerns

### Outcome:

Participants understand how to test and maintain Room-based apps.

---

## 🧩 Optional Extensions

- Multi-table relationships (1-to-many, many-to-many)
- Paging 3 integration
- Room with Hilt for dependency injection