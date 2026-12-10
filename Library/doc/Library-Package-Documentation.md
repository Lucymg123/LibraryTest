# Library Package – Documentation

webMethods Integration Server package (`Library`, v1.0, target IS 12.1) that manages a small **book catalogue** stored in a SQL Server database. It exposes the catalogue as a REST API and can bulk-load new books from a pipe-delimited flat file.

## 1. What it does and why

| Need | How the package meets it |
|---|---|
| Read, add, update and delete books without writing SQL in every client | Flow services in `bookinfo.services` wrap JDBC adapter services and are published as REST endpoints |
| Bulk-load many books from a text file | `processNewBook` parses a flat file with a Flat File Schema and inserts each row |
| Know when new books arrive | A JDBC Insert Notification on the `BookInfo` table publishes a document, and a trigger invokes a service when it arrives |
| Give API consumers a contract | A REST API Descriptor (`processBookRAD`) documents the endpoints in Swagger 2.0 form |

The package is a worked integration example. It covers the usual IS building blocks: JDBC adapter, flow services, REST resource, flat file schema, file polling, notifications, documents and triggers.

## 2. Architecture

```mermaid
flowchart LR
    Client[REST client] -->|HTTP| REST[restful:processBook]
    REST --> SVC[services: addOneBook, getAllBooks, selectBookInfo, selectBookTitle, updateBookInfo, deleteBook, getGenres]
    SVC --> ADP[JDBC adapter services]
    ADP --> CONN[libraryConnection]
    CONN --> DB[(SQL Server db Library: BookInfo, Genres)]

    File[Pipe-delimited file] -->|POST /book or file polling on inbound| PNB[services:processNewBook]
    PNB -->|pub.file:getFile, pub.flatFile:convertToValues, loop| INS[adapters:insertBook]
    INS --> CONN

    DB -->|insert on BookInfo| NOTE[notifications:insertNotification]
    NOTE -->|publishes| DOC[insertNotificationPublishDocument]
    DOC --> TRG[triggers:newBookTrigger]
    TRG --> NP[notifications:notificationPublished, debugLog 'New books added']
```

## 3. Data model (database `Library`, schema `dbo`)

| Table | Columns |
|---|---|
| `BookInfo` | `BookID` (int, identity, PK), `Title` varchar(100), `Author` varchar(100), `PublishedYear` int, `GenreID` int |
| `Genres` | `GenreID` int, `Genre` varchar(50) |

## 4. Components

All namespace paths are under `ns/bookinfo/`.

### 4.1 Database connection – `bookinfo:libraryConnection`
JDBC Adapter connection (`SQLServerDataSource`, local transactions) to database `Library` on `host.docker.internal:1433`. The server runs in a container and reaches SQL Server on the host. The pool is 1–10 connections. The password is held in the IS password store under the handle `password.bookinfo:libraryConnection`. It is not in the file.

### 4.2 JDBC adapter services – `bookinfo.adapters`

| Service | Type | Operation |
|---|---|---|
| `insertBook` | Insert | Inserts Title, Author, PublishedYear and GenreID into `BookInfo`. Used by the file loader. |
| `addOneBook` | Insert | Same insert, used by the JSON API. |
| `selectBook` | Select | `WHERE BookID = ?` |
| `selectBookTitle` | Select | `WHERE Title = ?` |
| `getAllBook` | Select | All rows, no filter. |
| `getAllBooks` | Custom SQL | `SELECT BookID, Title, Author, PublishedYear, GenreID FROM dbo.BookInfo ORDER BY BookID` |
| `updateBookInfo` | Update | Sets Title, Author, PublishedYear and GenreID `WHERE BookID = ?` |
| `deleteBook` | Delete | `WHERE BookID = ?` |
| `getGenres` | Select | All rows from `Genres`. |

`getAllBook` and `getAllBooks` overlap. `getAllBooks` is the one the service layer calls.

### 4.3 Flow services – `bookinfo.services`

| Service | Behaviour |
|---|---|
| `addOneBook` | `pub.json:jsonToDocument` parses `jsonData`. Integers decode as `Integer` and decimals as `Double`. The resulting `document` is mapped to `addOneBookInput`, then `adapters:addOneBook` runs. |
| `getAllBooks` | Calls `adapters:getAllBook` and returns `results[]`. |
| `getGenres` | Calls `adapters:getGenres` and returns `results[]`. |
| `selectBookInfo` | Converts `BookID_1` (a string from the URL) to an Integer with `pub.math:toNumber`, then calls `adapters:selectBook`. Has `tracePipeline` steps for debugging. |
| `selectBookTitle` | Maps `Title` into `selectBookInput` and calls `adapters:selectBookTitle`. |
| `updateBookInfo` | Converts `BookID_1` to an Integer, then calls `adapters:updateBookInfo`. The other fields are matched by name from the pipeline. |
| `deleteBook` | Converts `BookID_1` to an Integer, then calls `adapters:deleteBook`. |
| `processNewBook` | Bulk loader, described in section 5.2. |

The `toNumber` step exists because REST path parameters arrive as strings, but the `BookID` column is an `int`.

### 4.4 REST – `bookinfo.restful`
`processBook` is the REST resource. `processBookRAD` is the REST API Descriptor, titled "processBooks" v1.0, with base path `/rad/bookinfo.restful:processBookRAD`. It consumes and produces `application/json`.

| Method | Path | Service |
|---|---|---|
| POST | `/book` | `processNewBook` |
| POST | `/addOne` | `addOneBook` |
| GET | `/getAll` | `getAllBooks` |
| GET | `/getGenres` | `getGenres` |
| GET | `/select/{BookID_1}` | `selectBookInfo` |
| GET | `/selectT/{Title}` | `selectBookTitle` |
| PATCH | `/update/{BookID_1}` | `updateBookInfo` |
| DELETE | `/delete/{BookID_1}` | `deleteBook` |

### 4.5 Flat file – `bookinfo.flatFiles`
`newBookSchema` and `newBookSchema_dictionary` define a delimited layout. Each record is `recordWithNoID` with four fields, `Field1` to `Field4`. They map to Title, Author, PublishedYear and GenreID. Sample (`work/NewBook.txt`):

```
Test Book|Lucy Gilbert|2013|6
Best Book|Herbert Gerbert|2022|7
Really Good Book|Steve Stevenson|2018|2
```

### 4.6 Events – notifications, documents and trigger
- `notifications:insertNotification` is a JDBC Insert Notification on `BookInfo`. It uses database buffer and trigger objects (`WMBbvozmo3` and `WMTbvozmo3`) and publishes `insertNotificationPublishDocument` (BookID, Title, Author, PublishedYear, GenreID).
- `triggers:newBookTrigger` is a broker trigger on that document type. It runs `notifications:notificationPublished`, with 1 concurrent thread and no redelivery.
- `notificationPublished` calls `pub.flow:debugLog` with the message "New books added". It is currently a placeholder for real downstream processing.
- `docs:BookInfo` and `docs:NewBookAdded` are plain document types (the first has bookId, title, author, publishedYear and genreId). I did not find any service in the package that uses them.
- `notifications:newadapter` and its publish document look like an earlier experiment.

### 4.7 File polling – `config/listeners.cnf`
A File Polling listener watches `<IS>/packages/Library/inbound` every 5 seconds, using 3 threads and files up to 7 days old. It runs as `Administrator` and invokes `bookinfo.services:processNewBook`.

## 5. Key flows

### 5.1 Add a book through the API
1. A client POSTs JSON to `/addOne`.
2. `jsonToDocument` parses the JSON, which is mapped to `addOneBookInput`.
3. The Insert adapter writes the row. SQL Server generates `BookID`.

### 5.2 Bulk load from a file (`processNewBook`)
1. Set `filename` to `/opt/webmethods/IntegrationServer/instances/default/packages/Library/work/%fileName%`.
2. `pub.file:getFile` loads the file as bytes.
3. `pub.flatFile:convertToValues` parses the bytes with `bookinfo.flatFiles:newBookSchema`, giving `ffValues/recordWithNoID[]`.
4. A single-threaded `LOOP` over `recordWithNoID` maps Field1 to Title, Field2 to Author, Field3 to PublishedYear and Field4 to GenreID. `pub.math:toNumber` converts the year and genre to Integer.
5. `adapters:insertBook` inserts the row.
6. Each insert fires the insert notification, which leads to `newBookTrigger` and the "New books added" log message.

## 6. Folder layout

| Folder | Purpose |
|---|---|
| `ns/bookinfo/` | All IS namespace elements (above) |
| `config/listeners.cnf` | File polling listener |
| `work/` | Source files for `processNewBook` (`NewBook.txt`) |
| `inbound/`, `done/`, `error/`, `processed/` | File polling and archive folders, currently empty |
| `flatfilelab/` | Flat file exercise. `inbound/addressFixed.txt` is a fixed-width sample (`002Privet Drive           Surrey`). No schema for it exists in this package. |
| `pub/index.html` | Package home page |
| `manifest.v3` | Package metadata |

## 7. Things worth reviewing

1. **Database credentials.** The connection logs in as `sa`. Create a least-privilege login with rights only on `Library.dbo.BookInfo` and `Library.dbo.Genres`.
2. **No input validation or error handling.** The flows have no `TRY/CATCH`. A non-numeric `BookID_1` or a bad row in a file will fail the service with an IS error. Flow errors may return more detail than a client should see.
3. **Hard-coded path.** `processNewBook` has the absolute path `/opt/webmethods/...` embedded. A server configuration property would make the package portable.
4. **Listener and service don't clearly match.** The file poller watches `inbound/`, but `processNewBook` reads from `work/` using a `fileName` input. Check what the poller passes in. Also decide where processed files should go (`done/` or `error/` are unused today).
5. **Naming inconsistencies.** The id parameter is `BookID_1` (a generated name), and the folder `ns/.../processBook_` sits next to `processBook`. Both are artifacts of the IS wizards.
6. **Duplicate and unused objects.** These are `getAllBook` vs `getAllBooks`, `insertBook` vs `addOneBook`, `docs:*`, and `newadapter*`. Remove them or document why they stay.
7. **Hosting.** `processBookRAD` records the host as a container id (`e1b6785460d8:5556`) over `http`. Use HTTPS and a stable host name before exposing this beyond local development.
8. **Debug steps.** `pub.flow:tracePipeline` is left in several services and should be removed for production.

## 8. Running it

1. Create database `Library` with the `BookInfo` and `Genres` tables (section 3), and make it reachable on port 1433.
2. In IS Administrator, set the `bookinfo:libraryConnection` password and enable the connection.
3. Enable the `Library` package and the insert notification (this creates the buffer table and trigger in SQL Server).
4. Call the API, for example `GET .../getAll`, or place a pipe-delimited file in `work/` and call `POST /book` with the `fileName` header.
