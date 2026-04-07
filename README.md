# gocomics-reader

alternate frontend for gocomics.com

find a comic slug on gocomics.com by looking at the url while browsing a comic, and put it in the url of this querystring to browse

## APIs

### Comics display Api

https://www.gocomics.com/api/service/v1/features

returns: slugs, comic titles, featureIds

### Boundary Dates Api

https://www.gocomics.com/api/service/v2/assets/feature-runs/calvinandhobbes?boundaryDates=true

returns: strip start/end dates

### Image Api

https://www.gocomics.com/api/service/v2/assets/recent/calvinandhobbes?date=2026-04-03

returns: url, aspect ratio, height/width

