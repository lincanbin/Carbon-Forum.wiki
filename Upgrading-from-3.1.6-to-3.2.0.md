Upgrading from 3.1.6 to 3.2.0
============

```sql
alter table `carbon_tags` add COLUMN `Followers` int(10) unsigned DEFAULT '0';
alter table `carbon_topics` add COLUMN `Favorites` int(10) unsigned DEFAULT '0';
alter table `carbon_users` add COLUMN `Followers` int(10) unsigned DEFAULT '0';
alter table `carbon_favorites` ADD UNIQUE `IsFavorite` (`UserID`,`Type`,`FavoriteID`);
INSERT INTO `carbon_config` (`ConfigName`, `ConfigValue`) VALUES ('CacheOauth', '');
INSERT INTO `carbon_config` (`ConfigName`, `ConfigValue`) VALUES ('DaysUsers', '0'), ('DaysPosts', '0'), ('DaysTopics', '0'), ('DaysDate', '2014-11-01');
```