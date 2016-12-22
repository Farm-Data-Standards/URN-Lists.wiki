A Farm Feature or Attribute SHALL be defined as a location. The [Animal Data Standard](http://www.farmdatastandards.org.nz/wp-content/uploads/2016/03/DINDS-Animal-Standard-V1.0.1-2014-11-20.pdf) discusses in section 3.1 the identification of locations or farms. The standard specifies several identifiers that are accepted for property identification in New Zealand and supports the interchange of data using these mechanisms.

### Several identifiers are accepted for property identification in New Zealand:
* Ministry of Primary Industry FarmsOnLine identifier;
* NAIT Location identifier (one or more FarmsOnLine identifiers registered with NAIT)
* AgriBase  farm_id (based on a coordinate pair in lat/long, NZTM or NZMG coordinates)
* EPCglobal Serialised Global Location Number  (as used by the NZ Business Number system); and
* Herd Testing Location identifier using the NZMS1 (1939 to 1975) map grid reference.

For historic reasons, it will be necessary to support the interchange of data utilising all of these mechanisms. The Farm Data Standards therefore requires that location identifiers shall be prefixed with a URN namespace identifier. Acceptable URN namespaces for use in New Zealand location identifiers shall be:
* ``urn:epc:id:sgln`` or
* a nzl: registered location namespace.

For specific interchanges agreed between two parties, the parties may agree to exchange identifiers within a single namespace only, and dispense with the namespace prefix.
