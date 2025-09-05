Welcome to the eventyay-docker wiki!

This is a personal documentation of my findings while exploring Eventyay. Most of it is through my digging and understanding of how everything comes together.

# Initial list of findings

If you fiddled with the Admin mode button too many times and want to reset the setup:

Enter the PostgreSQL Docker:
```bash
$ docker exec -it eventyay-postgres psql -U CHANGEME_eyadmin -d ey_ticket_db
```
Then run this code:
```sql
TRUNCATE pretixbase_staffsession RESTART IDENTITY CASCADE;
TRUNCATE pretixbase_logentry RESTART IDENTITY CASCADE;
```
This will clear all the logs and restart the ID from 1.