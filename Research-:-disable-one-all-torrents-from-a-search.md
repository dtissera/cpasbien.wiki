Disable one/all torrents from a search

**Request**
```
POST   /disable
```

**Params**: `x-www-form-urlencoded`
- `id`: search id
- `order` (optional): index number of the torrent to disable. If not specified, all torrents will be disabled.

**Response**
```
{
  "id": "DSVQd2apJ5XfgDmH",
  "research": "superman",
  "missingCount": 0,
  "count": 3,
  "added": "2015-03-13T22:28:54.806Z",
  "updated": "2015-03-13T22:34:15.541Z",
  "torrents": [
    {
      "order": 0,
      "name": "Superman: Unbound FRENCH DVDRIP 2013",
      "enabled": false,
      "fileSize": "702.0 Mo",
      "date": "2013-04-24T00:00:00.000Z",
      "url": null
    },
    {
      "order": 1,
      "name": "Superman Returns FRENCH DVDRIP 2006",
      "enabled": false,
      "fileSize": "699.5 Mo",
      "date": "2010-10-27T00:00:00.000Z",
      "url": null
    },
    {
      "order": 2,
      "name": "Superman Batman Apocalypse FRENCH DVDRIP 2010",
      "enabled": false,
      "fileSize": "708.6 Mo",
      "date": "2010-09-27T00:00:00.000Z",
      "url": null
    }
  ]
}
```