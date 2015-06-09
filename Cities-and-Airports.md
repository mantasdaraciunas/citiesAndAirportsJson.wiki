The file largeAirports.json contains cities which has large airports.

The file mediumAirports.json contains information about cities with medium size airports. 

Obviously, there might be the same city which has some large and some medium size airports.

The each object looks like this:
`{`
  `"iso":"BE",`
  `"country":"Belgium",`
  `"continent":"EU",`
  `"city":"Brussels",`
  `"airports":[{"iata":"BRU"}]`
`}`

Where 
* "iso" - country code;
*       "country" - country name;
*       "continent" - continent;
*       "city" - city of airports or might be location in general
*       "airports" - array of airports which belongs to the city
*             "iata" - airport code
