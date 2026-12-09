# Digital Nameplate for Technical Assets (Version 4.0)

This is a Submodel template specification for the Asset Administration Shell.

![Template](https://img.shields.io/static/v1?style=plastic&label=SMT&message=Template&color=green)
![Base](https://img.shields.io/static/v1?style=plastic&label=SMT&message=Base&color=480ca8)

## Scope of the Submodel

This Submodel template specifies how to provide digital nameplate information for technical assets via their respective Asset Administration Shells (AAS) in an interoperable manner. The purpose is to enable the meaningful exchange of this information between partners in a value creation network.

The specification targets a wide range of technical assets. This includes, but is not limited to, equipment for the process industry and factory automation. A central element is the provision of properties based on standardized dictionaries such as ECLASS and IEC CDD (Common Data Dictionary). The intended use case is the provision of a standardized property structure that enables interoperability between digital nameplates from different manufacturers.

Besides the standardized Submodel for the digital nameplate itself, this template also introduces standardized SubmodelElementCollections (SMCs) for partial aspects like `AddressInformation` and `Markings` to further improve interoperability.

The majority of the properties defined in this Submodel template have a cardinality of 0..1 (optional). This design decision was made to ensure broad applicability across different domains and regulatory landscapes. It is the responsibility of the user of this template to identify the specific regulations applicable to their technical asset and to ensure that all legally required information is provided as properties in the instance of the digital nameplate.

In addition to the general information for technical assets listed in this document, it may be necessary to supplement the digital nameplate with additional information for specific areas of application, e.g. for explosion protection or radio equipment. Information for the digital nameplate for additional areas of application can be defined in specialized submodel templates.

## About this version

Release of the official Submodel template published by IDTA. This version is based on V3.0.1.

## Difference to prior versions

Major changes from version 3.0.1 to 4.0 (see Annex B of the specification for the full list of renamed, added and removed elements):

- **Widening of the scope:** the scope of the Submodel has been expanded from "Industrial Equipment" to the more general "Technical Assets".
- **Semantic IDs from IEC CDD:** the semantic IDs of the SubmodelElements now refer to IRDIs of the general, horizontal IEC CDD domain IEC 61360-7, instead of the domain for process automation (IEC 61987). The former IEC 61987 IRDIs, the corresponding ECLASS IRDIs and the identifiers of previous versions of this Submodel template are provided as `isCaseOf` references of the respective ConceptDescriptions. `FacilityId` and `CertificateSupplement` use IDTA-defined semantic IDs, as no IEC CDD concept is available for them yet.
- **Product hierarchy properties revised:** the properties describing the product hierarchy have been renamed and aligned with the IEC CDD terminology (e.g. `ManufacturerProductRoot` is now `TypeNameOfProduct`). The former names are listed as synonyms in the descriptions.
- **Property names harmonized:** some idShorts, especially under `Markings`, have been renamed for alignment with the IEC CDD (e.g. `MarkingName` is now `TypeOfConformityRegulation`, `ExpiryDate` is now `EndOfValidity`).
- `URIOfTheProduct` has been replaced by the three properties `UniqueProductIdentifier`, `ProductBatchOrLotId` and `ProductTypeId`.
- `YearOfConstruction` has been removed; the date information is provided by `DateOfManufacture`.
- `AddressInformation` is no longer a reference to an SMT drop-in. It is now a SubmodelElementCollection with the properties `StreetName`, `StreetNo`, `PostalCode`, `CityName` and `CountryCode`.
- `AssetSpecificProperties` and `GuidelineSpecificProperties` have been removed to simplify the model.
- New properties such as `FacilityId`, `ManufacturerId` and `CertificateSupplement` have been added, partly in anticipation of requirements from new regulations like the ESPR.
- The cardinality of several properties has been changed, e.g. `OrderCodeOfProduct` (formerly `OrderCodeOfManufacturer`) is now optional (0..1).
