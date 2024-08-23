## Common queries
- For example to check if field is between greater than and less than two dates
```
db.collection.find({
  created_timestamp_utc: {
    $gte: new ISODate("2024-08-23T00:00:00Z"),
    $lt: new ISODate("2024-08-24T00:00:00Z")
  },
  "metadat.name": {
    $in: ["UpwardFlex", "DownwardFlex"]
  }
});
```
In the MongoDB UI, go to the collection and simply paste:
```
{
  created_timestamp_utc: {
    $gte: new ISODate("2024-08-23T00:00:00Z"),
    $lt: new ISODate("2024-08-24T00:00:00Z")
  },
  "metadat.name": {
    $in: ["UpwardFlex", "DownwardFlex"]
  }
}
```