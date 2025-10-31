## 1. General Sprint Description

In this sprint, key functionalities of the mobile application were developed and improved, integrating advanced eventual connectivity, local storage, multi-threading, and caching strategies.

The main goal was to optimize app performance under real network conditions and enhance user experience, ensuring that critical operations (such as authentication, loading spaces, and recommendations) function properly even without an internet connection.

## 2. Implemented Functionalities 

### 1. Flutter

User authentication with local credential storage (for offline login).

Parallel data loading, including:

- List of available spaces.

- Personalized recommendations.

- Sorting (by price) of spaces using cached data.

- Eventual connectivity management, allowing login and access to saved spaces even without connection.


## 3. Business Questions (BQ)

(To be completed)

## 4. Eventual Connectivity Strategy

### 1. Flutter

Scenarios Managed

- Offline Authentication:
If the user has already logged in and their id exists in local storage, the app allows access even without an internet connection.

- Persistence of Previous Spaces:
Previously loaded spaces are stored locally; when there is no connection, the cached data is displayed.

- Viewing Active Reservations Offline:
When there is no connection, the user can view their active reservations regardless of network availability.

1. Reservations remain synchronized locally when connected.

2. In offline mode, the app shows the last available version.

3. Once the connection is restored, the app revalidates and updates the reservation statuses automatically.




## 5. Local Storage Strategy

### 1. Flutter

Local storage is used for login authentication, saving:

- User id.

- Session token or basic credentials.

This enables access to the app without requiring an immediate connection, effectively supporting an offline mode.



## 6. Multi-threading / Concurrency Strategy

### 1. Flutter


To optimize loading performance:

- The app performs parallel loading of the spaces list and personalized recommendations.

- This significantly reduces waiting time and improves the overall user experience.



## 7. Caching Strategy

### 1. Flutter

The app caches space information to allow local operations, such as:

Sorting spaces by price without requiring a new server query.