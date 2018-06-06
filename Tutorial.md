_This is an extensive tutorial, meant to educate people about many different aspects of CIMPL.  If you're looking for a quick introduction to CIMPL and `shr-cli` environment setup, try the [Hello World](https://github.com/standardhealth/shr-cli/wiki/Hello-World).  If you're looking for detailed guidance on CIMPL syntax, try the [CIMPL documentation](https://github.com/standardhealth/shr-cli/wiki/CIMPL-Documentation)._

TODO: Table of Contents

# Background
This tutorial assumes that you are already comfortable with:
* Using a code editor (e.g., [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/))
* Using the command line (preferably on a unix-based OS)
* Data modeling (e.g., what separates a code from a value, what is a codeable concept)
* Data constraints (e.g., an element SHALL contain a specific code, another element MAY exist)

## Why use a modeling tool?
CIMPL is purpose-built to create clear, concise object models independent of their particular implementations.  Abstraction between data models and implementations allows for cleaner code and a more repeatable and understandable process for building implementation code.

By default, `shr-cli` takes CIMPL models and exports several files:
* **CIMCORE** (Clinical Information Modeling Computable Representation) is the serialized, machine-readable version of CIMPL. For more information, see the [CIMCORE Documentation](https://github.com/standardhealth/shr-cli/wiki/CIMCORE-Documentation).
* **ES6** TODO: what is the importance of this output?  What is it used for and why should I care (or not)?
* **FHIR** ([Fast Healthcare Interoperability Resources](http://hl7.org/fhir/)) is an open, international standard for electronic exchange of healthcare information that is governed by HL7.
* **JSON** The SHR JSON output is a legacy serialization. This has been replaced by CIMCORE.
* **JSON-Schema** TODO: what is the importance of this output?  What is it used for and why should I care (or not)?
* **ModelDoc** output uses [Javadoc](https://en.wikipedia.org/wiki/Javadoc) styles to create an HTML representation of the CIMPL data elements that may be easier to review than the CIMPL text input files

Each of those generated files would take a considerable amount of time to create by hand, but CIMPL's concise syntax combined with the `shr-cli` generators allow for quick initial and subsequent drafts.

## Data Models, Maps, and Value Sets
With a few exceptions, CIMPL input files are either Data Models, Maps, or Value Sets.
* **Data Models** are the backbone of your input - they define individual data elements, whether those data elements are nested within other data elements, and the cardinalities of those data elements, among other things
* **Map** files dictate how the elements defined in your data model should be represented in a target implementation (for now, FHIR is the only output supported).
* **Value Set** files can be used to define custom codes and/or value sets for use in your data models.

# Building Your First Data Model
* TODO: We built a zoo (big picture english)
* TODO: Introduce the first data model (animal)

The core part of any data model is the definition of its data elements.  Many modeling tools use diagrams or database tables to define their data elements, but CIMPL is defined using plain text.

Create a file called `zoo_animal.txt` and open it.  

## Data Elements Header
To give our `zoo_animal.txt` file some context, we need to include some header information. Let's start with a line that describes what the file is:
```
Grammar: DataElement 5.0
```
Every CIMPL file starts by defining the `Grammar`.  The common CIMPL files are `DataElement`, `Map`, and `ValueSet`.  We'll get into `Map` and `ValueSet` later.  This file is a `DataElement` file that is using CIMPL version `5.0`.

Next, add your file to a `namespace`:
```
Grammar: DataElement 5.0
Namespace: zoo.animal
```
The `namespace` allows you to define a scope for value sets, data elements, and data mappings. By convention, the `namespace` is period-delimited.

While we're at it, let's give this file a description:
```
Grammar: DataElement 5.0
Namespace: zoo.animal
Description: "Animal residents of the zoo"
```
Descriptions can include any characters and be as long as you need, but it is good practice to keep them short and simple.

By default, we'll need to include some basic modeling building blocks with the `uses` keyword:
```
Grammar: DataElement 5.0
Namespace: zoo.animal
Description: "Animal residents of the zoo"
Uses: shr.core, shr.base
```
Once our zoo gets more complicated, we will need to add more to the `uses` statement, but for now we're just including the basic building blocks that all CIMPL models would not want to redefine (e.g.,  `Entry`, `Quantity`, `CodeSystem`, etc.).

Great!  That's it for the `DataElement` file header.

## Create an Animal
With the header information out of the way, we can start defining our first data element:
```
Grammar: DataElement 5.0
Namespace: zoo.animal
Description: "Animal residents of the zoo"
Uses: shr.core, shr.base

EntryElement: Animal
```
Since we plan to map this element to some output (we'll get into mapping later), we're using the term `EntryElement` to describe our `Animal`.  Eventually, this element will have data _entered_ directly into it, thus `EntryElement` and not just `Element`.

Let's start with some simple attributes for our animal:
```
Grammar: DataElement 5.0
Namespace: zoo.animal
Description: "Animal residents of the zoo"
Uses: shr.core, shr.base

EntryElement: Animal
1..1 DateOfBirth
0..* Name
0..1 AnimalType
1..1 DeceasedStatus
```
* TODO: date, string, code, boolean
* TODO: explain why we need a value set for Animal Type

Create a file called `zoo_animal_vs.txt` and open it.

## Value Sets
TODO: Build header
```
Grammar: ValueSet 5.0
Namespace: zoo.animal
```
TODO: Build `AnimalTypeVS`
```
Grammar: ValueSet 5.0
Namespace: zoo.animal

ValueSet: AnimalTypeVS // These are the major classes of animal that we want to model.
#invertebrate   "Invertebrates are characterized by their lack of backbones and internal skeletons"
#fish           "Fish breathe using gills, and are equipped with "lateral lines" that detect water currents and even electricity"
#amphibian      "Amphibians are characterized by their semi-aquatic lifestyles (they have to stay near bodies of water, both to maintain the moisture of their skin and to lay their eggs)"
#reptile        "Reptiles are characterized by their cold-blooded metabolisms, their scaly skin, and their leathery eggs, which, unlike amphibians, they can lay some distance away from bodies of water."
#bird           "Birds are characterized by their coats of feathers, their warm-blooded metabolisms, their memorable songs (at least in certain species), and their ability to adapt to a wide range of habitats"
#mammal         "Mammals are characterized by their hair or fur (which all species possess during some stage of their life cycles), the milk with which they suckle their young, and their warm-blooded metabolisms"
```

## Maps
* TODO: Introduction to Map file
```
Grammar: Map 5.0
Namespace: zoo.animal
Target: FHIR_STU_3

Animal Maps to Patient:
  Name maps to name
  DateOfBirth maps to birthDate
  DeceasedStatus maps to deceased.deceasedBoolean
```
* TODO: Explain Target
* TODO: Explain Mapping from Animal to Patient
* TODO: Explain `maps to` syntax
* TODO: Explain deceased.deceasedBoolean structure
* TODO: Explain that AnimalType will be created as an extension

## Execution and Error Identification
* TODO: Run shr-cli and fail because DateOfBirth, Name, DateOfBirth, and DeceasedStatus are not defined
* TODO: Define DateOfBirth, Name, DateOfBirth, and DeceasedStatus
* TODO: Re-run shr-cli

# Improving your First Data Model
* TODO: Other namespaces
* TODO: Based on (What are the limitations of inheritance through 'Based on'? Can a single be based on multiple elements?)
* TODO: Concept (How are concept codes defined/provisioned? Does this have any consequence for FHIR profiling? How is the concept reflected in the output?)
* TODO: CodeSystem declarations (why can I declare CodeSystems in this file?  why would/should I declare this in the Value Set file instead?)
* TODO: Other Data Models

# Advanced Topics
* TODO: Running FHIR IG generator
* TODO: config.json and IG declarations
* TODO: Advanced slicing
* TODO: Mapping to a base FHIR resource vs. mapping to a profiled FHIR resource
* TODO: various shorthands/naming conventions
* TODO: Debugging
* TODO: Others?

## Workflow
TODO: What is the expected workflow for someone developing CIMPL definitions – do I start with FHIR and figure out how to map the resources to various data elements for my use case or do I start with the data elements I know I need to model and map to FHIR?  Do I need to trace elements all the way back to basic concepts (e.g., RelatedPerson -> Role -> Party -> Content -> Any) like SHR does, or can I just define them as-is?

## Development Environments
Many CIMPL developers use Visual Studio Code.  A [CIMPL syntax highlight extension](https://marketplace.visualstudio.com/items?itemName=okeefm.vscode-language-cimpl) has been developed for ease of use.