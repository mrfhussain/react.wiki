## Common queries
1. For example to check if field is between greater than and less than two dates
```
db.collection.find({
  creation_timestamp_utc: {
    $gte: new ISODate("2024-08-23T00:00:00Z"),
    $lt: new ISODate("2024-08-24T00:00:00Z")
  },
  "metadata.name": {
    $in: ["UpwardFlex", "DownwardFlex"]
  }
});
```
2. In the MongoDB UI, go to the collection and simply paste:
```
{
  creation_timestamp_utc: {
    $gte: new ISODate("2024-08-23T00:00:00Z"),
    $lt: new ISODate("2024-08-24T00:00:00Z")
  },
  "metadata.name": {
    $in: ["UpwardFlex", "DownwardFlex"]
  }
}
```
3. For just a timestamp
```
{
  creation_timestamp_utc: {
    $gte: new ISODate("2024-08-23T00:00:00Z"),
    $lt: new ISODate("2024-08-24T00:00:00Z")
  }
}
```