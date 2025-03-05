<h3><strong>Users Table</strong></h3>

Column | Type | Constraints
-- | -- | --
id | UUID (PK) | Auto-generated
name | VARCHAR(255) | Not NULL
email | VARCHAR(255) | UNIQUE, Not NULL
password | TEXT | Hashed
created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP

<h3><strong>Jobs Table</strong></h3>

Column | Type | Constraints
-- | -- | --
id | UUID (PK) | Auto-generated
user_id | UUID (FK) | References Users(id)
title | VARCHAR(255) | Not NULL
company | VARCHAR(255) | Not NULL
location | VARCHAR(255) | Not NULL
status | VARCHAR(50) | Applied, Interview, Offer, Rejected
date_applied | DATE | Optional
job_link | TEXT | Optional
created_at | TIMESTAMP | Default: CURRENT_TIMESTAMP


<!-- notionvc: be2aa2cf-0e44-49eb-86f9-6a99985409ed -->