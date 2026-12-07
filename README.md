# Atlanta DC Location Optimizer

**Center-of-gravity network design tool**

An interactive map that recommends where to put a warehouse or distribution center (DC) based on where customers are and how much each one orders. A DC's location drives outbound freight cost for its whole life, and a site picked on instinct (near the airport, near the port, near the owner's office) can cost hundreds of thousands of dollars a year in extra truck miles. This tool uses the same methods supply chain teams use as the first step of network design: a demand-weighted **center of gravity** and the true **minimum-distance location (Weiszfeld algorithm)**. It lets you test any candidate site against the optimum and see the gap in miles and dollars per year.

**Live demo:** https://michaelples.github.io/dc-location-optimizer/

![Screenshot of the Atlanta DC Location Optimizer](screenshot.png)

---

## What it does

- **Demand points:** customers appear on the map as circles sized by annual deliveries. Click the map to add one, edit its name and demand in the side panel, or delete it.
- **Two optimization methods:** the classic weighted center of gravity and the minimum total-distance site (Weiszfeld), both shown on the map with an explanation of why they differ.
- **Candidate site comparison:** drag the blue pin anywhere to see how much extra distance and cost it creates compared with the optimal site, in percent and dollars per year.
- **Editable cost model:** cost per truck mile, one-way or round-trip, and a road circuity factor.
- **KPIs:** total annual transportation cost, average miles per delivery, farthest customer, and the share of demand within 25 and 50 miles.
- **Scenarios:** a 20-store metro Atlanta network, a 15-city Southeast regional network, or a blank map.
- **Logistics landmarks:** Hartsfield-Jackson Airport, Spaghetti Junction, the Cobb Cloverleaf, the I-85/I-985 split, the Port of Savannah, and the Norfolk Southern Austell and CSX Fairburn intermodal rail terminals, with the distance from the chosen site to each.
- **CSV import and export:** load your own demand points (`name, lat, lon, demand`) and export the full results. A sample file is included: [`sample_demand_points.csv`](sample_demand_points.csv).

## Methods

Let customer *i* have annual deliveries *w<sub>i</sub>* and location (lat<sub>i</sub>, lon<sub>i</sub>).

**1. Weighted center of gravity**

```
lat* = sum(w_i * lat_i) / sum(w_i)
lon* = sum(w_i * lon_i) / sum(w_i)
```

It is fast and easy to explain, but a weighted average minimizes *squared* distance, so it is pulled toward far-away customers.

**2. Minimum-distance location (Weiszfeld algorithm)**

The real objective is to minimize total demand-weighted distance:

```
minimize  f(x) = sum( w_i * d_i(x) )
```

There is no closed-form solution (this point is the weighted *geometric median*), so it is found iteratively. Coordinates are projected to a local flat plane in miles (east-west distances scaled by cos(latitude)). Starting from the center of gravity, the algorithm repeats:

```
x_next = sum( w_i * p_i / d_i ) / sum( w_i / d_i )
```

until the point moves less than 10<sup>-7</sup> miles. Each step never increases total distance. The Vardi-Zhang modification handles the case where the estimate lands exactly on a customer. In testing, a brute-force grid search around the result found no better point.

**3. Haversine distance** (straight-line distance on the Earth's surface)

```
a = sin^2(dLat/2) + cos(lat1) * cos(lat2) * sin^2(dLon/2)
d = 2 * R * asin( sqrt(a) ),   R = 3,958.8 miles
```

**4. Circuity factor and cost model**

```
road miles   = straight-line miles * circuity        (default 1.2)
annual cost  = sum( deliveries_i * road miles_i * trip factor * $/mile )
trip factor  = 2 for round trip, 1 for one way       (default round trip, $2.50/mile)
```

## Example insight (sample data)

**Metro Atlanta store network** (20 hypothetical stores, 5,700 deliveries per year, $2.50/mile, round trip, 1.2 circuity):

| Site | Annual cost | vs. optimal |
|---|---:|---:|
| Optimal (Weiszfeld): 33.934, -84.348, Sandy Springs / Dunwoody area just north of I-285 | $564,270 | - |
| Center of gravity: 2.9 mi southeast of optimal | $570,698 | +$6,428 (+1.1%) |
| Candidate near Hartsfield-Jackson Airport | $868,271 | **+$304,001 (+53.9%)** |

From the optimal site, the average delivery is about 20 road miles, 71% of demand is within 25 miles, and every store is within 50 miles. Putting the DC near the airport, a common instinct, would add about 121,600 truck miles and **$304K per year** because most of the demand sits on the north side of the metro.

**Southeast regional network** (15 metros, demand scaled to population): the optimal site lands on **Atlanta** itself, because Atlanta's demand outweighs the pull of everything else combined. The center of gravity drifts about 39 miles east (near Winder, GA), pulled by the Carolinas and Jacksonville, and costs about $132K more per year (+3.4%). Putting the DC at the Port of Savannah would cost about **$2.6M more per year (+68%)**.

## Skills demonstrated

- **Network design:** center-of-gravity and geometric median (Weiszfeld) facility location
- **Cost modeling:** transportation cost as a function of demand, distance, circuity and trip type, with candidate site cost-gap analysis
- **Data visualization:** interactive map with proportional symbols, KPI cards and a comparison table
- **JavaScript:** a static single-page app with Leaflet, CSV parsing and export, no build step
- **AI-assisted development:** built with an AI coding assistant. I specified the requirements and methods, then reviewed and tested the output.

## Limitations and next steps

- **Straight-line vs. road routing:** distances are haversine miles times a circuity factor. A next step is real drive times from a routing API (e.g., OSRM) and time-of-day traffic.
- **Single DC, no capacity:** the model places one facility with unlimited capacity. Next: multiple DCs with k-means style customer assignment, or a mixed-integer model (p-median / capacitated facility location).
- **Outbound only:** inbound freight from suppliers, ports and rail terminals isn't costed. Adding inbound lanes would pull the site toward the port or intermodal ramps.
- **One stop per trip:** real deliveries use multi-stop routes, so actual miles would be lower.
- **No site economics:** land and labor cost, taxes, incentives and zoning aren't included. The output is a starting point for a site search, not an address.

## Data notes

- **All customer locations and demand figures are hypothetical sample data.** Store locations use real city-center coordinates. Demand values are invented.
- Landmark coordinates are **approximate**. The I-85/I-985 split is an **estimated** location (I-85 exit 113, southeast edge of Suwanee). The Norfolk Southern Austell terminal is placed at the middle of several map listings that agree within about half a mile.

## Run it locally

It is a single static file. Download the repository and open `index.html` in a browser (an internet connection is needed for the map tiles and the Leaflet library).

Map data &copy; OpenStreetMap contributors, basemap &copy; CARTO. Mapping library: Leaflet.
