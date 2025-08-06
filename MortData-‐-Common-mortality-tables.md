| Table name | Source      | Syntax      |
|-----|---------|---------|
| AM92  | IFOA | MortData::from_ifoa_url_id("AM92")|
| PFA92  | IFOA | MortData::from_ifoa_url_id("PFA92")|
| PMA92  | IFOA | MortData::from_ifoa_url_id("PMA92")|
| PFA92C20  | IFOA | MortData::from_ifoa_custom("PFA92C20")|
| PMA92C20  | IFOA | MortData::from_ifoa_custom("PMA92C20")|
| ELT15 Female  | SOA |MortData::from_soa_url_id(1704)|
| ELT15 Male  | SOA |MortData::from_soa_url_id(1705)|
| Standard Ultimate Life Table | SOA |MortData::from_soa_custom("SULT")|