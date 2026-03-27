# Training-Environment---Blind-ORM-Leak

## Scenario
A new internal user search system has been deployed.  
The development team proudly added a flexible search feature, and they believe the administrator's memo is never exposed externally.  
Is that really true?

***

## Service Information
| Item | Value |
|------|-------|
| Web App | http://localhost:8080 |
| Goal | Recover the flag stored in the administrator's secret note |

***

## Run the Environment

```bash
docker compose up -d --build
```

***

## Objective
Recover the flag `WSL{...}` stored in `admin.secret_note`.
