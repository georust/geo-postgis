# geo-postgis

Conversion between [`geo-types`](https://crates.io/crates/geo-types) and [`postgis`](https://crates.io/crates/postgis) types.

## Usage

Convert from PostGIS to geo-types:

```rust
use geo_postgis::FromPostgis;

let postgis_point = postgis::ewkb::Point { x: 1., y: -2., srid: None };
let geo_point = geo_types::Point::from_postgis(&postgis_point);
```

Convert from geo-types to PostGIS:

```rust
use geo_postgis::ToPostgis;

let geo_point = geo_types::point!(x: 1., y: -2.);
let postgis_point = geo_point.to_postgis_with_srid(None);
```

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](http://www.apache.org/licenses/LICENSE-2.0))
- MIT license ([LICENSE-MIT](http://opensource.org/licenses/MIT))

at your option.
