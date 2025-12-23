# Introduction to DeeBee
---

Deebee is an open source toml based data pipeline creation and management tool, created as a part of
Winter Of Open Source, 2025 - organized by IIEST Shibpur.


Deebee aims to reduce the complexity of working with data pipelines and make the process
of creating data lakes and data warehouses much easier. Currently, the project supports the
following features:

- Ingesting data through CSV files
- Writing to parquet / persistent duckdb instance
- Ephemeral execution of transforms 
- Managing and running data pipeline using DAG



# Getting Started
---

As of now, DeeBee has not been tested for Mac and Windows. All testing and development till now has been
on Linux Mint 22.1. 

>Community members are encouraged to send in patches for builds targetting windows/mac.

## Build

Building DeeBee from source is fairly straight forward.

### Step 1 - Clone the repo

```
git clone https://github.com/sinpea/deebee.git
cd deebee
```

### Step 2 - Build using Make
    
Make sure that `CMake` is installed on your system.

```
cd deebee
mkdir builds
cd builds
cmake ..
make
```

### Step 3 - Run DeeBee in required directory

Run the pipeline using the CLI, with path to working directory containing the `config.toml` file

```
./deebee <working_directory_with_config.toml>
```

## TOML Modules

Only using `toml` to describe your pipeline might seem intimidating at first but the idea behind it is really simple.

There are a total of 3 types of supported modules:

- Settings
- Sources
- Transforms

Each module is used in a different way to describe the pipeline.

## Settings

This module focuses on establishing settings and other preferences that are used by DeeBee to manage 
the pipeline. As of now no agreed schema exists and thus, this module is not very effective.

Example:
```toml
# ============================
# SETTINGS
# ============================

[settings]
threads = 4
warehouse_dir = "warehouse/"
temp_dir = "tmp/"
log_level = "INFO"
```

## Sources

This module is used for loading the ingested files into parquet for access by the `Transform` layers.
Currently this module only supports CSV files.

Example:
```toml
[sources.sales_raw]
format = "csv"
path = "data/sales.csv"

[sources.users_raw]
format = "csv"
path = "data/users.csv"

```

## Transforms

This module is used to carry out operations on the obtained data using SQL transforms and constitutes the bulk of the nodes, part of the DAG representing the data pipeline.

Example:

```toml
[transforms.clean_sales]
sql = """
SELECT
    sale_id,
    user_id,
    amount,
    sale_date
FROM {{ref(sales_raw)}}
WHERE amount > 0
"""
depends = ["sales_raw"]
materialize = "table"


[transforms.enriched_sales]
sql = """
SELECT
    s.sale_id,
    s.user_id,
    u.email,
    s.amount,
    s.sale_date
FROM {{ref(clean_sales)}} s
LEFT JOIN {{ref(users_raw)}} u
    ON s.user_id = u.user_id
"""
depends = ["clean_sales", "users_raw"]
materialize = "table"


[transforms.final_sales]
sql = """
SELECT
    *
FROM {{ref(enriched_sales)}}
"""
depends = ["enriched_sales"]
materialize = "final"
table_name = "fact_sales"
```

Each key can be explained as:

- `depends` : contains an array of the ids of the nodes (Sources/Transforms) that it depends on
- `materialize` : table | final. selects whether table is temporary (stored in in-memory instance) or
                    materialized on the final DB. parquet support to be added soon.
- `table_name` : stores the table name for the materialization.
- `sql` : stores the sql query that is the core part of the transform

## Conclusion

DeeBee is currently in active development and needs your support. Contribute at [https://github.com/sinpea/deebee](https://github.com/sinpea/deebee). 