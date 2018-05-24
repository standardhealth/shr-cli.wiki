# First Steps
Before we begin, you should know that this is an extensive tutorial, meant to educate people about many different aspects of CIMPL.  It assumes that you are comfortable with using a code editor and the command line and that you have a basic understanding of data modeling, constraints, and transformation.

* TODO: Why modeling?
* TODO: What are Data Models, Maps, Value Sets
* TODO: What is the tutorial use case?

# Building Your First Data Model
## Data Elements
In CIMPL, each file begins with a line that describes what the file is:
```
Grammar: DataElement 5.0
```
Every CIMPL file starts by defining the `Grammar`.  The common CIMPL files are `DataElement`, `Map`, and `ValueSet`.  We'll get into `Map` and `ValueSet` later.

Next, add your file to a `namespace`:
```
Namespace: TODO.TODO
```
The `namespace` allows you to define a scope for value sets, data elements, and data mappings. By convention, the `namespace` is period-delimited. _TODO: Is this a convention or is it enforced in code? Does it have a particular meaning?_

* TODO: Description
* TODO: Uses (shr.core, shr.base)
* TODO: CodeSystem declarations
* TODO: EntryElement
* TODO: Based on
* TODO: Concept
* TODO: Description
* TODO: Fields with various cardinalities

## Value Sets
TODO

## Maps
TODO

## Execution
* TODO: Running shr-cli

# Advanced Topics
* TODO: Fixed values
* TODO: config.json and IG declarations
* TODO: Debugging

## Development Environments
Most CIMPL developers use Visual Studio Code.  A [CIMPL syntax highlight extension](https://marketplace.visualstudio.com/items?itemName=okeefm.vscode-language-cimpl) has been developed for ease of use.