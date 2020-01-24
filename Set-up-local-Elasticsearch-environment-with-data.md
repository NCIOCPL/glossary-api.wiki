1. Install Elasticsearch 5.6.9 on local
2. Take snapshots of DEV Elasticsearch indices on DEV ES<br>
   (Be sure to replace `<<SERVER:PORT>>` with the actual server name and port.)

```
curl -XPUT <<SERVER:PORT>>/_snapshot/cgov_backup/glossary1202?wait_for_completion=true  -d '{
  "indices": "glossaryv1,drugv1",
  "ignore_unavailable": true,
  "include_global_state": false
}'
```
3. Create Elasticsearch snapshot repository on local
```
curl -XPUT 'http://localhost:9200/_snapshot/cgov_backup' -H 'Content-Type: application/json' -d '{
    "type": "fs",
    "settings": {
        "location": "/esbackup/glossary_drug",
        "compress": true
    }
}'
```
4. Restore Elasticsearch snapshots on local

     compress and copy DEV server's backup folder as glossary_drug.zip
     paste and uncompress glossary_drug.zip as local /esbackup/glossary_drug


```
curl -X POST "localhost:9200/_snapshot/cgov_backup/glossary1202/_restore?pretty" -H 'Content-Type: application/json' -d'
{
  "indices":  "drugv1-20191122093848,glossaryv1-20191127123128",
    "include_aliases": true,
  "include_global_state": false
}'
``` 


