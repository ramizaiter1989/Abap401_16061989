# SAP RAP demo: Flight business object (ABAP Cloud)

![SAP](https://img.shields.io/badge/SAP-ABAP%20Cloud-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![RAP](https://img.shields.io/badge/RAP-managed%20BO-0FAAFF?style=flat-square)
![OData](https://img.shields.io/badge/OData-V4-0FAAFF?style=flat-square)

A RESTful ABAP Programming Model (RAP) exercise on SAP BTP ABAP Environment, pulled in with abapGit. I built it while preparing for the **SAP Certified – Backend Developer – ABAP Cloud (C_ABAPD)** exam, which I passed in June 2026.

## What is inside (`src/rap`)

| Object | Purpose |
|---|---|
| `Z16061989FLIGHT` (table) + draft table `Z16061989FLGHT_D` | Persistence, including draft handling |
| CDS root / projection views | Data model and consumption layer |
| `ZBP_R_16061989FLIGHT` behaviour pool | Business logic: validations, determinations, actions |
| `ZBP_C_16061989FLIGHT` | Projection behaviour |
| `ZAPI_16061989FLIGHT_O4` service definition + binding | Exposes the BO as an OData V4 service (Fiori elements preview) |

## Concepts practised

- Managed RAP business object with draft
- CDS view entities and the projection layer
- Behaviour definition and implementation (EML)
- Service definition and service binding (OData V4)
- Clean-core rules: only released APIs, ABAP Cloud language version

## Import

Use abapGit in an ABAP Cloud system (BTP trial or S/4HANA Cloud) and pull this repository into a package.

## Author

**Rami Zeaiter**, SAP Certified Backend Developer – ABAP Cloud · [LinkedIn](https://linkedin.com/in/rami-zeaiter)
