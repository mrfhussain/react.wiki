## Common queries
1. For example to check if field is between greater than and less than two dates
```
{
  creation_timestamp_utc: {
    $gte: new ISODate("2024-08-23T00:00:00Z"),
    $lt: new ISODate("2024-08-24T00:00:00Z")
  }
}
```
2. For more complex in Java Script and with compounded conditions:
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
3. In the MongoDB UI the equivalent of the above, go to the collection and simply paste:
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