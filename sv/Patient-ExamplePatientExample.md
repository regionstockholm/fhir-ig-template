# Example Patient Example - Region Stockholm FHIR Implementation Guide Template v0.1.0

## Exempel Patient: Example Patient Example

Profil: [Example Patient](StructureDefinition-ExamplePatient.md)

Alex Example (official) Unknown, Födelsedatum: 1980-01-01 ( https://example.org/identifier/patient-id#example-123)

-------



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "ExamplePatientExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/template/StructureDefinition/ExamplePatient"]
  },
  "identifier" : [{
    "system" : "https://example.org/identifier/patient-id",
    "value" : "example-123"
  }],
  "name" : [{
    "use" : "official",
    "family" : "Example",
    "given" : ["Alex"]
  }],
  "gender" : "unknown",
  "birthDate" : "1980-01-01"
}

```
