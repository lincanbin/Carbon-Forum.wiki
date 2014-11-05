Welcome to the Carbon-Forum wiki!

Carbon-Forum is a high performance open-source forum software written in PHP.

### Upgrading from 3.1.6 to 3.2.0

```sql
alter table carbon_tags add COLUMN `Followers` int(10) unsigned DEFAULT '0';
alter table carbon_topics add COLUMN `Favorites` int(10) unsigned DEFAULT '0';
alter table carbon_users add COLUMN `Followers` int(10) unsigned DEFAULT '0';
```