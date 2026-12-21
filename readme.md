# Mtd.Stopwatch

[![.NET Build and Test](https://github.com/CUMTD/Mtd.Stopwatch/actions/workflows/build-test.yml/badge.svg)](https://github.com/CUMTD/Mtd.Stopwatch/actions/workflows/build-test.yml)
![GitHub Release](https://img.shields.io/github/v/release/CUMTD/Mtd.Stopwatch?sort=semver&display_name=release)

## GitHub NuGet Feed

See instructions in [Mtd.Core](https://github.com/CUMTD/Mtd.Core) for information about using the GitHub NuGet feed.

## Shape polylines

The database-first `transit.Shape` table must have an `EncodedPolyline varchar(max) NOT NULL` column. For an existing database, add the column as nullable, populate it with an import, and then make it non-nullable.

New shapes require an encoded polyline: use `new Shape(id, importTime, encodedPolyline)`. The older two-argument constructor remains available, but source callers must initialize all required members, including `EncodedPolyline`.
