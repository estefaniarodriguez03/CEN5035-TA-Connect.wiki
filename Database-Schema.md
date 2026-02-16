## Users
- id (PK)
- username
- email
- password_hash
- role (student | ta)

## Queues
- id (PK)
- ta_id (FK)
- created_at

## Sessions
- id (PK)
- queue_id (FK)
- student_id (FK)
- status
- started_at
- ended_at