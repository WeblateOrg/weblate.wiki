Currently fulltext index is generated on the fly. This has bad consequences due to locking index either in web interface (issue #47) or for using management commands.

This should be fixed by offloading indexing to separate process. Basically there are two options:

- simple own solution which will mark units for reindexing and cron job which handles this
- using some message passing such as Celery to handle need for index update

Both require some setup on server side and both introduce delay when fulltext index is up to date.

Message based approach would probably also need to handle searching or periodically flush it's in memory copy of index to disk.

Cron based approach will probably perform better for huge updates (pull of new version), but might be worse for day to day changes (single message being translated).