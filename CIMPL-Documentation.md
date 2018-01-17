_(note: this documentation is in the process of being further expanded and is an actively updating document.)_

## Table of Reference

#### [General Overview](#general-overview)
#### [Namespace](#namespace)
#### [Data Element](#data-element)

***

## General Overview

The SHR CIMPL (**C**linical **I**nformation **M**odeling **P**rofiling **L**anguage) is a domain specific language for defining clinical information models. It was designed to be simple and compact, while coming with tools to produce CIMCORE (the SHR computable representation) and FHIR profiles. 

***

## Sample
Below is a sample namespace with a single data element.
```
Grammar:        DataElement 4.1
Namespace:      shr.environment
Description:    "The SHR Environment domain contains definitions related to 
                surroundings experienced by the person of record."
Uses:           shr.core, shr.base, shr.allergy, shr.observation, shr.medication
Codesystem:     LNC = http://loinc.org

EntryElement:   FinancialSituation
Concept:        MTH#C0516918
Based on:       Panel
Description:    "Measures of the ability of the subject to obtain and pay for the
                necessities of life."
Value:          CodeableConcept is MTH#C0516918
        PanelCode is LNC#83335-0
0..1            AnnualIncome
0..*            IncomeSource
```

## Namespace

### Grammar
Defines the grammar version.
| Keywords | Example |
|----------|---------|
| `Grammar` | `Grammar: DataElement 4.1` |

### Declaration
Defines the name of the namespace.
| Keywords | Example |
|----------|---------|
| `Namespace` | `Namespace: shr.environment` |

### Description
Provides a desription of the namespace.
| Keywords | Example |
|----------|---------|
| `Description` | `Description: "The SHR Environment domain contains definitions related to surroundings experienced by the person of record."` |

### Uses
Provides a list of the namespaces used within the current namespace.
| Keywords | Example |
|----------|---------|
| `Uses` | `Uses: shr.core, shr.base, shr.allergy, shr.observation, shr.medication` |

### Url Shorthands
Allows for abbreviations of long urls.
| Keywords | Example |
|----------|---------|
| `Path` | `Path: FHIR = http://hl7.org/fhir/ValueSet` |

### External Codesystems
Allows for abbrevations of codesystems.
| Keywords | Example |
|----------|---------|
| `Codesystem` | `Codesystem: LNC = http://loinc.org` |

### Table
| Name      | Description | Keywords   | Example |
|-----------|-------------|------------|---------|
| Grammar | Defines the grammar version | `Grammar` | `Grammar: DataElement 4.1` |
| Namespace | Defines the name of the namespace | `Namespace` | `Namespace: shr.environment` |
| Description | Provides a desription of the namespace | `Description` | `Descriptiotn: "The SHR Environment domain contains definitions related to surroundings experienced by the person of record."` |
| Uses | Provides a list of the namespaces used within the current namespace | `Uses` | `Uses: shr.core, shr.base, shr.allergy, shr.observation, shr.medication` |
| Url Shorthands | Allows for abbreviations of long urls | `Path` | `Path: FHIR = http://hl7.org/fhir/ValueSet` |
| External Codesystems | Allows for abbrevations of codesystems | `Codesystem` | `Codesystem: LNC = http://loinc.org` |

## Data Element

#### Required

| Name      | Description | Keywords   | Example |
|-----------|-------------|------------|---------|
| Declaration | The name of the element | `Element` or `EntryElement` | `EntryElement: FinancialSituation` |
| Concept Code | Provides the concept code for the element | `Concept` | `Concept: MTH#C0516918` |
| Inheritance | Provides the parent element from which the properties are inherited | `Based on` | `Based on: Panel` |
| Description | The textual description of the element | `Description` | `Description: "Measures of the ability of the..."` |

#### Fields

| Name      | Description | Keywords   | Example |
|-----------|-------------|------------|---------|
| Value | Defines what the element is | `Value` | `Value: CodeableConcept from QualitativeLikelihoodVS` |
| Field | Object properties on the element | | `0..1  Annual Income` |
| Inherited Field | Object properties on the element inherited from the parent or other elements |  | `PanelCode is LNC#83335-0` |

#### Constraints
| Constraint | Description | Keywords | Example |
|------------|-------------|----------|---------|
| None | A field without constraints | `or` | `Value: unsignedInt or positiveInt`<br>`0..1 GeopoliticalLocation`<br>`CodeableConcept`|
| Includes Code | Specifies specific codes to be included in the value | `includes` | `ProblemCategory includes #adverse_reaction` |
| Type | Further defines a value to be a more specific type of the value | `is type` | `Quantity is type DollarAmount` |
| Includes Type | Specifies the specific quantity of particular types of objects within the value | `includes` | `includes 0..1	PhysicalActivityLevel` |
| Cardinal | How many instances of the value are to be expected |  | `0..* LanguageUsed`<br>`1..2 GovernmentIssuedID` |
| Fixed Value | Fixes the value to a specifc code or boolean value | `is` | `ObservationCode is LNC#82810-3` |
| Value Set | Fixes a value to be from a specific value set, with different levels of requirement | `must be, should be, could be, from, if covered` | `Substance from SubstanceOfAbuseVS`<br>`from VS if covered`<br>`X should be from VS`<br>`X could be from VS` |