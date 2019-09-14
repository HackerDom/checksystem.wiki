# [http] /api/info

## Schema:
```json
{
  "start": int, // unixtime for start game
  "end": int, // unixtime for end game
  "service": { // dictionary with services (id -> name mapping)
    "id1": "name1",
    "id2": "name2",
    ...
  },
  "teams": { // dictionary with teams
    "id1": {
      "id": int, // team id
      "name": text, // team name
      "host": ipv4|hostname, // optional, host with game image
      "network": cidr, // network for team
      "logo": text, // optional, URL for team logo
      "country": text // optional, country of team
    },
    ...
  }
}
```

## Example:
```json
$ curl -s http://example.com/api/info | json_pp
{
   "start" : 1356998400,
   "end" : 1836172799,
   "services" : {
      "1" : "down",
      "2" : "up",
      "3" : "down2",
      "4" : "timeout"
   },
   "teams" : {
      "1" : {
         "country" : "Russia",
         "host" : "127.0.1.3",
         "id" : 1,
         "logo" : "http://example.com",
         "name" : "team1",
         "network" : "127.0.1.0/24"
      },
      "2" : {
         "country" : "United States",
         "host" : "127.0.2.3",
         "id" : 2,
         "name" : "team2 (b)",
         "network" : "127.0.2.0/24"
      },
      "3" : {
         "host" : "127.0.3.3",
         "id" : 3,
         "name" : "team3 (b)",
         "network" : "127.0.3.0/24"
      }
   }
}

```

# [websocket] /api/events