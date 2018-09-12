# Declarations

## Building Block Elements

```
Element: Altitude
```

Declares a new element as a well-defined building block. It makes no sense as a stand-alone item in a health record.

## Entry Elements

```
EntryElement: RespiratoryRate
```

Declares a new element that can serve as a stand-alone item in a health record or can be used as a building block.

## Abstract Elements

```
Abstract Element: Role
```

Declares a new element than cannot be instantiated, but instead should be used as a base class for other elements.

_NOTE: The grammar style is inconsistent in that `EntryElement` has no space, but `Abstract Element` does._

# Constraints

## Cardinality Constraints

```
0..0 ReferenceRange
```

Narrows the cardinality of a field inherited from a base class.  Common examples are making an optional field required (`0..1` to `1..1`) or prohibiting an optional field (`0..1` to `0..0`).

## Type Constraints

```
Device is type RespiratoryAssistDevice
```

Indicates that an inherited field should be substituted with a more specific child type.

## Value Type Constraints

```
RelatedRequest value is type ProcedureRequest
```

Indicates that an inherited field's _value_ should be substituted with a more specific child type.

## Choice Selection Constraints

```
OccurrenceTimeOrPeriod value is type dateTime
```

Indicates that an inherited field's _value_, which is a choice of types, should be a specific type selected from the choices. Note that it is also possible to select a child type of one of the choice types.

## Includes Type Constraints

```
0..* BloodPressure.ObservationComponent
    includes 0..1 SystolicPressure
    includes 0..1 DiastolicPressure
```

Indicates that a field with multiple cardinality should be populated with specific child types. Each child type can be assigned its own cardinality as long as the combined cardinalities still fit within the field's total cardinality.

## Fixed Boolean Constraints

```
WasNotGiven is true
```

Indicates that a boolean field must be a specific value (either `true` or `false`).

_NOTE: CIMPL currently allows some leniency in respect to whether the element is a boolean type or the element's value is a boolean type.  In the example above, CIMPL tooling detects that `WasNotGiven` is not a boolean type itself, so it applies the constraint to `WasNotGiven`'s value instead (which is boolean)._

## Fixed Code Constraints

```
Vaccine is CVX#36 "VZIG"
```

Indicates that a code-ish field (`code`, `Coding`, `CodeableConcept`) must be the specified code.

_NOTE: CIMPL currently allows some leniency in respect to whether the element is a code type or the element's value is a code type.  In the example above, CIMPL tooling detects that `Vaccine` is not a code type itself, so it applies the constraint to `Vaccine`'s value instead (which is a code)._

## Unit Constraints

```
Quantity with units UCUM#cm
```

Indicates that a `Quantity` should have the specified units.  This is merely syntactic sugar for a code constraint on `Quantity.Unit`.

## Includes Code Constraints

```
Category includes OBSCAT#laboratory
```

Indicates that a code-ish field (`code`, `Coding`, `CodeableConcept`) with multiple cardinality, must contain the specified code.

_NOTE: CIMPL currently allows some leniency in respect to whether the element is a code type or the element's value is a code type.  In the example above, CIMPL tooling detects that `Category` is not a code type itself, so it applies the constraint to `Category`'s value instead (which is a code)._

## Value Set Constraints

### Required

```
ClinicalStatus from http://hl7.org/fhir/ValueSet/condition-clinical
```

```
ClinicalStatus must be from http://hl7.org/fhir/ValueSet/condition-clinical
```

Indicates that the code _must_ come from the specified value set.  No other codes are allowed.

### Extensible

```
ClinicalStatus from http://hl7.org/fhir/ValueSet/condition-clinical if covered
```

```
ClinicalStatus must be from http://hl7.org/fhir/ValueSet/condition-clinical if covered
```

Indicates that the code must come from the specified value set _if the value set contains a relevant code_ to represent the concept; otherwise a code outside the value set may be chosen.

### Preferred

```
ClinicalStatus should be from http://hl7.org/fhir/ValueSet/condition-clinical
```

Indicates that the code should ideally come from the specified value set, but codes outside the value set may also be chosen.

### Example

```
ClinicalStatus could be from http://hl7.org/fhir/ValueSet/condition-clinical
```

Indicates that the code may come from anywhere; the specified value set is for example purposes only.