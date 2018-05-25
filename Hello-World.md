Let’s do a “Hello, World” using CIMPL. First go to https://github.com/standardhealth/shr-cli/releases and download the latest release source code package as a zip file, and unzip it to any location on your machine (let’s call it `rootdirectory`). Follow the README instructions to set up your environment: 

1. Install [Node.js](https://nodejs.org/en/download/)
2. Install [Yarn](https://yarnpkg.com/en/docs/install)
3. Open a command prompt and execute the following command from `rootdirectory`:
```
yarn
```
Now, create another directory (we'll call it `sourcedirectory`), to put our CIMPL files. Create a file called `HelloWorld.txt` with the following data element definitions:
```
Grammar:         DataElement 5.0
Namespace:       hello
Description:     "A simple example of CIMPL."

EntryElement:    HelloWorld
Description:     "A silly profile."
0..1             SayHello

Element:         SayHello
Description:     "An extension indicating whether to say hello"
Value:           boolean
```
Next, create a file called `HelloWorld_map.txt` that defines the mapping to FHIR. Since this doesn’t align with any particular resource, let’s map it to `Basic`. This file is even simpler:
```
Grammar:     Map 5.0
Namespace:   hello
Target:      FHIR_STU_3

HelloWorld maps to Basic:
```
Since we didn’t map the HelloWorld data element to an existing element inside this resource, it will automatically appear as an extension. Now, from a command prompt in `rootdirectory`, run:
```
> node . /sourcedirectory
```
When the program runs, it will output a warning message alerting you that mapping to Basic usually isn’t the best choice, but in this case, it is intentional. After the program runs, the generated profile (a FHIR `StructureDefinition`) will be found in `/rootdirectory/out/fhir/profiles/`.  `StructureDefinition`s are verbose, and this one clocks in at several hundred lines.

A friendlier view is created when we create an implementation guide (IG). To do this, we use the [existing FHIR implementation guide (IG) publisher](http://wiki.hl7.org/index.php?title=IG_Publisher_Documentation). In order to run the IG publisher, you must first install [Java](https://www.java.com/en/download/help/download_options.xml) and Jekyll (Windows: [Part 1](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/) / [Part 2](http://jekyll-windows.juthilo.com/2-jekyll-gem/), [Mac/Linux](https://jekyllrb.com/docs/installation/)). You may need to [set up a proxy if you are behind a firewall](https://github.com/standardhealth/shr-cli#creating-the-fhir-implementation-guide-using-an-http-proxy), since the process tries to access external terminology servers. To generate the IG, run:
```
> yarn run ig:publish
```
The generated profile page will be located at `/rootdirectory/out/fhir/guide/output/guide/StructureDefinition-hello-HelloWorld.html`. The way we have set it up, the IG is automatically branded as part of the Standard Health Record (SHR). We are working on “de-branding” the IG, so ignore the SHR references, for now. To view the Hello World FHIR profile HTML web page, load `/rootdirectory/out/fhir/guide/output/guide/StructureDefinition-hello-HelloWorld.html` into your browser.

You should see a FHIR profile that looks like a traditional [FHIR Implementation Guide](https://www.hl7.org/fhir/implementationguide.html).  For a more comprehensive understanding of the CIMPL grammar and how to use it for your project, continue to the [Tutorial](https://github.com/standardhealth/shr-cli/wiki/Tutorial).