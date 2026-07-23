\# Database Design — Phase 2



\## users

| Column         | Type      | Notes                     |

|----------------|-----------|----------------------------|

| id             | BIGINT    | Primary key, auto-generate |

| name           | VARCHAR   | Not null                   |

| email          | VARCHAR   | Unique, not null           |

| password       | VARCHAR   | Hashed (BCrypt)            |

| role           | VARCHAR   | e.g. USER, ADMIN           |

| email\_verified | BOOLEAN   | default false              |

| created\_at     | TIMESTAMP |                             |

| updated\_at     | TIMESTAMP |                             |



\## refresh\_tokens

| Column       | Type      | Notes                  |

|--------------|-----------|-------------------------|

| id           | BIGINT    | Primary key             |

| user\_id      | BIGINT    | Foreign key → users.id  |

| token        | VARCHAR   | Unique                  |

| expiry\_date  | TIMESTAMP |                          |

| created\_at   | TIMESTAMP |                          |

