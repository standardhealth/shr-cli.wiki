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
* **JSON** TODO: what is the importance of this output?  What is it used for and why should I care (or not)?
* **JSON-Schema** TODO: what is the importance of this output?  What is it used for and why should I care (or not)?
* **ModelDoc** output uses [Javadoc](https://en.wikipedia.org/wiki/Javadoc) styles to create an HTML representation of the CIMPL data elements that may be easier to review than the CIMPL text input files

Each of those generated files would take a considerable amount of time to create by hand, but CIMPL's concise syntax combined with the `shr-cli` generators allow for quick initial and subsequent drafts.

## Data Models, Maps, and Value Sets
With a few exceptions, CIMPL input files are either Data Models, Maps, or Value Sets.
* **Data Models** are the backbone of your input - they define individual data elements, whether those data elements are nested within other data elements, and the cardinalities of those data elements, among other things
* **Map** files dictate how the elements defined in your data model should be represented in a target implementation (for now, FHIR is the only output supported).
* **Value Set** files can be used to define custom codes and/or value sets for use in your data models.

# Building Your First Data Model
TODO: What is the tutorial use case - should it be a healthcare-specific one or something completely independent?

## Data Elements
* TODO: Introduction to DataElement file

In CIMPL, each file begins with a line that describes what the file is:
```
Grammar: DataElement 5.0
```
Every CIMPL file starts by defining the `Grammar`.  The common CIMPL files are `DataElement`, `Map`, and `ValueSet`.  We'll get into `Map` and `ValueSet` later.

Next, add your file to a `namespace`:
```
Namespace: TODO.TODO
```
The `namespace` allows you to define a scope for value sets, data elements, and data mappings. By convention, the `namespace` is period-delimited. TODO: Is this a convention or is it enforced in code? Does it have a particular meaning?

* TODO: Description (are there any limitations on the description? where does this end up in the output)
* TODO: Uses (what items do I _need_ to include? what items _should_ I include?  why don't I need to include other items in the same namespace?)
* TODO: CodeSystem declarations (why can I declare CodeSystems in this file?  why would/should I declare this in the Value Set file instead?)
* TODO: EntryElement (What distinguishes an `Element` from an `Abstract Element` from an `EntryElement` (and why the discrepancy in spacing between `Abstract Element` and `EntryElement`?))
* TODO: Based on (What are the limitations of inheritance through 'Based on'? Can a single be based on multiple elements?)
* TODO: Concept (How are concept codes defined/provisioned? Does this have any consequence for FHIR profiling? How is the concept reflected in the output?)
* TODO: Child Elements with various cardinalities (What cardinalities are possible? How do I fix elements to a single code or set of codes?)
* TODO: Defining child elements and setting element values

## Value Sets
* TODO: Introduction to Value Set file (is this the only optional file of the three types? why would you want to use a value set file?)
* TODO: Grammar and namespace example
* TODO: ValueSet example

## Maps
* TODO: Introduction to Map file
* TODO: Grammar and namespace example
* TODO: Target (what are the available targets?)
* TODO: Element mapping example
* TODO: Mapping to a base FHIR resource vs. mapping to a profiled FHIR resource
* TODO: What happens to child elements of an EntryElement that are not mapped?  Are they created as FHIR extensions?  How are they represented in other output files?
* TODO: Simple slicing example (should this go in advanced topics?)

## Execution
* TODO: Running shr-cli
* TODO: Running FHIR IG generator

# Advanced Topics
* TODO: config.json and IG declarations
* TODO: Advanced slicing
* TODO: various shorthands/naming conventions
* TODO: Debugging
* TODO: Others?

## Workflow
TODO: What is the expected workflow for someone developing CIMPL definitions – do I start with FHIR and figure out how to map the resources to various data elements for my use case or do I start with the data elements I know I need to model and map to FHIR?  Do I need to trace elements all the way back to basic concepts (e.g., RelatedPerson -> Role -> Party -> Content -> Any) like SHR does, or can I just define them as-is?

## Development Environments
Many CIMPL developers use Visual Studio Code.  A [CIMPL syntax highlight extension](https://marketplace.visualstudio.com/items?itemName=okeefm.vscode-language-cimpl) has been developed for ease of use.