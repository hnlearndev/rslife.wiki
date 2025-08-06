# Institute and Faculty of Actuaries (IFOA) Mortality and Morbidity Database

## Introduction

Currently, the database is fully available under subscription.

Only data issued before 1st March 2013 are available to public access

In the best effort, RSLife package makes it easily to access to the below data:

- [Older mortality tables](https://www.actuaries.org.uk/learn-and-develop/continuous-mortality-investigation/cmi-mortality-and-morbidity-tables/mortality-rates-older-mortality-tables)

- [‘80’ series base mortality tables and projections](https://www.actuaries.org.uk/learn-and-develop/continuous-mortality-investigation/cmi-mortality-and-morbidity-tables/80-series-tables)

- [‘92’ series base mortality tables and projections](https://www.actuaries.org.uk/learn-and-develop/continuous-mortality-investigation/cmi-mortality-and-morbidity-tables/92-series-tables)

- [‘00’ series base mortality tables](https://www.actuaries.org.uk/learn-and-develop/continuous-mortality-investigation/cmi-mortality-and-morbidity-tables/00-series-tables)

- `PFA92C20` and `PFAM92C20` ID using C20 projection are an additional ID.

More information can be found on the [official website](
https://www.actuaries.org.uk/learn-and-develop/continuous-mortality-investigation/cmi-mortality-and-morbidity-tables)

## Guide

### _from_ifoa_url_id_ method

```Rust
let am92 = MortData::from_ifoa_url_id("AM92")?;
```

This can only be used on public available tables mentioned in [Introduction](#introduction).

![alt text](https://github.com/hnlearndev/rslife/blob/main/wiki/img/ifoa_id_guide.png)

### _from_ifoa_url_ method

Right click on Table ID as shown above to obtain a full url link.

This can be used on both subscribed and public available tables.

```Rust
let am92 = MortData::from_ifoa_url_id("https://www.actuaries.org.uk/documents/am92-permanent-assurances-males")?;
```

### _from_ifoa_xls_file_path_str_ method

```Rust
let am92 = MortData::from_ifoa_xls_file_path_str("data/AM92.xls")?;
```

IFOA XLS file has a consistent structure:

- Sheet name is the ID
- Cell A1 is a table description
- Row 3 is header row including
  - Age x
  - Duration 0, Duration 1, ..., Duration n+
- Row 5 is where data starts

![alt text](https://github.com/hnlearndev/rslife/blob/main/wiki/img/ifoa_xls_structure.png)

### Tip and trick to use custom data with __from_ifoa_xls_file_path_str_ method

User can replace actual data from IFOA with their custom data and use method to setup their own mortality table.

- Must keep the structure intact
- Header must remain Age x, Duration 0, Duration 1, ..., Duration n+
- Be aware of metadata if the procedure needs reference in future.

```Rust
let custom_data = MortData::from_ifoa_xls_file_path_str("data/custom.xls")?;
```
### _from_ifoa_custom_ method

The two tables below are using C20 projection. They are classified into different category but still using the base values from PFA92 and PMA92. They are classified to be called using a seperate method.

More on custom data will be updated in the future.

```Rust
let pfa92c20 = MortData::from_ifoa_custom("PFA92C20")?;
let pma92c20 = MortData::from_ifoa_custom("PMA92C20")?;
```
