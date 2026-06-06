# Database Schema

## projects

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| name | text | Project name |
| description | text | Optional |
| created_at | timestamp | Creation time |
| updated_at | timestamp | Last update time |

## parcels

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| project_id | uuid | Foreign key to projects |
| mode | text | local or anchored |
| deed_area_sqm | numeric | Optional |
| computed_area_sqm | numeric | Optional |
| confidence | text | high, medium, low, insufficient |
| geometry | geometry | PostGIS polygon, optional |
| created_at | timestamp | Creation time |
| updated_at | timestamp | Last update time |

## starting_points

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| parcel_id | uuid | Foreign key to parcels |
| x | numeric | Local easting or x |
| y | numeric | Local northing or y |
| lon | numeric | Longitude, optional |
| lat | numeric | Latitude, optional |
| crs | text | Coordinate reference system, optional |

## traverse_calls

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| parcel_id | uuid | Foreign key to parcels |
| sequence_no | integer | Boundary call order |
| label | text | Line label |
| bearing_text | text | Original bearing input |
| azimuth_deg | numeric | Parsed azimuth |
| distance | numeric | Distance value |
| distance_unit | text | Usually meters |

## computed_points

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| parcel_id | uuid | Foreign key to parcels |
| sequence_no | integer | Point order |
| x | numeric | Local x/easting |
| y | numeric | Local y/northing |
| lon | numeric | Optional longitude |
| lat | numeric | Optional latitude |

## reports

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| parcel_id | uuid | Foreign key to parcels |
| report_type | text | pdf, geojson, kml, csv |
| file_path | text | Storage path |
| created_at | timestamp | Creation time |
