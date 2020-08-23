Welcome to the wiki of gordf parser. 
This document will act as a report for the work done by Rishabh Bhatnagar in the 
period of Google Summer Of Code (2020). 
Checkout [gsoc-logs](https://docs.google.com/document/d/1XbTaYX7sfOcZaxNeDKScCQtlMZaNUJjNhbLyLXfdJ-8/edit) 
to see a detailed and time-stamped log of tasks and 
explanation about the changes made to the original design and some key 
considerations in the development phase. 

<hr>




## Table Of Contents


- [Project Guided and Mentored By](#project-guided-and-mentored-by)
- [Student Details](#Student-Details)
- [Overview of GoRDF](#overview-of-gordf)
- [RDFLoader](#rdfloader)
  * [Why are two phases needed?](#why-are-two-phases-needed)
  * [Code Entry point](#code-entry-point)
- [RDFLoader Phase 1: XML Reader](#rdfloader-phase-1-xml-reader)
  * [Description](#description)
  * [Code Entry Point](#code-entry-point)
  * [Construction And Invocation](#construction-and-invocation)
  * [Returns](#returns)
    + [Grammar And Definitions of Return Arguments:](#grammar-and-definitions-of-return-arguments)
    + [Tree Structure of Return Arguments](#tree-structure-of-return-arguments)
  * [Examples:](#examples)
  * [Associated Significant Commits:](#associated-significant-commits)
- [RDFLoader Phase 2: RDF Parser](#rdfloader-phase-2-rdf-parser)
  * [Description](#description-1)
  * [Code Entry Point](#code-entry-point-1)
  * [Construction And Invocation](#construction-and-invocation-1)
  * [Returns](#returns-1)
    + [Grammar And Definitions of Return Arguments:](#grammar-and-definitions-of-return-arguments-1)
    + [Tree Structure of Return Arguments](#tree-structure-of-return-arguments-1)
  * [Examples:](#examples-1)
  * [Associated Significant Commits:](#associated-significant-commits-1)
- [RDFWriter](#rdfwriter)
  * [Description](#description-2)
  * [Code Entry Point](#code-entry-point-2)
  * [Construction And Invocation](#construction-and-invocation-2)
  * [Returns](#returns-2)
  * [Examples:](#examples-2)
  * [Associated Significant Commits:](#associated-significant-commits-2)
- [UseCase and Applications of GoRDF](#usecase-and-applications-of-gordf)
  * [What is tools-golang?](#what-is-tools-golang)
  * [Description Of The UseCase](#description-of-the-usecase)
  * [Packages Provided By The _gordf_ Branch](#packages-provided-by-the-gordf-branch)
- [Code Entry point](#code-entry-point-1)
  * [Construction And Invocation](#construction-and-invocation-3)
  * [Returns](#returns-3)
  * [Associated Significant Commits](#associated-significant-commits)

<hr>








## Project Guided and Mentored By
1. [Gary O'Neall](https://github.com/goneall)
2. [Rohit Lodha](https://github.com/rtgdk)
3. [Stephen Winslow](https://github.com/swinslow)

<hr>

## Student Details
Name      | Rishabh Bhatnagar
----------|-----------------
Github    | [/RishabhBhatnagar](https://www.github.com/RishabhBhatnagar)
Email     | [/bhatnagarrishabh4](mailto:bhatnagarrishabh4@gmail.com)
Linkedin  | [/bhatnagar-rishabh](https://www.linkedin.com/in/bhatnagar-rishabh)

<hr>

## Overview of GoRDF
GoRDF is a library made using GoLang which facilitates a RDF/XML parser which can be used to deal with RDF data format.
Since the RDF/XML is a data format that is heirarchial in nature and is independent of the other structures in the document, there are tags which can be parsed without any dependency on the other tags.
GoRDF makes an extensive use of concurrency feature of the GoLang to facilitate computational speedups without changing semantics of the linear RDF parser.
The Library provides two major Functionalities:
1. RDFLoader: Generates triples from a RDF/XML file.
2. RDFWriter: Writes triples to a RDF/XML file.










<hr>











## RDFLoader
The module was written and developed in two phases:
1. [XML Reader](#rdfloader-phase-1-xml-reader): Parses the XML structure of the file and returns a rootBlock if the input xml file is a valid RDF document else reports an error.
2. [RDF Parser](#rdfloader-phase-2-rdf-parser): Uses the rootBlock given as an input by the previous phase to generate RDF Triples out of it.

<hr>

### Why are two phases needed?
1. For representing a RDF file, we can have many data formats like xml, json, NTriples, yaml, etc.  
2. Two phase allows the code to be easily switched among the data fragments without rewriting the entire code.
3. For adding a support for new representation of RDF format, programmer just have to parse the given file structure and store it into the block formats without writing the entire code to generate the rdf triples out of it.
4. Easier Testing and Debugging.

<hr>

### Code Entry point
[github.com/spdx/tools-golang/gordf/rdfloader](https://github.com/spdx/tools-golang/tree/gordf/rdfloader)


## RDFLoader Phase 1: XML Reader
### Description
This is the first phase in the rdf loader provided by the GoRDF module.
It provides an interface for reading the XML file and returning a rootBlock or
the error if any encountered while parsing the xml structure. XML Reader acts 
as a dependency of the  RDF Loader. This two phase structure of the GoRDF 
allows the programmers to easily change the XML Reader with any other reader 
of other representations of the RDF Format.


### Code Entry Point
[github.com/spdx/gordf/rdfloader/xmlreader](https://github.com/spdx/gordf/tree/master/rdfloader/xmlreader)    

<hr>

### Construction And Invocation
Invocation Method: [XMLReader](https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/readerUtils.go#L11).[Read](https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/xmlreader.go#L409)()  

XMLReader Obtained from:
    <ol>
        <li>[XMLReaderFromFileObject](https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/xmlreader.go#L430) </li>
        <li>[XMLReaderFromFilePath](https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/xmlreader.go#L435) </li>
    </ol>  

<hr>

### Returns
Read function returns a **RootBlock**:  

#### Grammar And Definitions of Return Arguments:
<table style="empty-cells: hide;">
    <tr>
        <td><b>RootBlock</b></td><td>-></td><td>Block</td>
    </tr>    <tr>
        <td>Block</td><td>-></td><td>OpeningTag Children BlockValue| <a href="https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/readerUtils.go#L44">BLOCK</a></td>
    </tr>    <tr>
        <td>OpeningTag</td><td>-></td><td>Tag</td>
    </tr>    <tr>
        <td>Tag</td><td>-></td><td>SchemaName Name Attributes | <a href="https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/readerUtils.go#L38">TAG</a></td>
    </tr>    <tr>
        <td>Attributes</td><td>-></td><td>SingleAttribute Attributes | ϵ</td>
    </tr>    <tr>
        <td>SingleAttribute</td><td>-></td><td>Name SchemaName AttributeValue | <a href="https://github.com/spdx/gordf/blob/752599dd5bab871d5b2bbfdd01834d1d4b16f29a/rdfloader/xmlreader/readerUtils.go#L27">ATTRIBUTE</a></td>
    </tr>    <tr>
        <td>Name</td><td>-></td><td>STRING</td>
    </tr>    <tr>
        <td>SchemaName</td><td>-></td><td>STRING</td>
    </tr>    <tr>
        <td>AttributeValue</td><td>-></td><td>URI_STRING</td>
    </tr>    <tr>
        <td>Children</td><td>-></td><td>Blocks</td>
    </tr>    <tr>
        <td>Blocks</td><td>-></td><td>Block Blocks | ϵ</td>
    </tr>    <tr>
        <td>BlockValue</td><td>-></td><td>STRING</td>
    </tr>
</table>

#### Tree Structure of Return Arguments
<pre>
RootBlock  
└───Block  
    ├───BlockValue  
    │   └───STRING  
    ├───Children  
    │   └───Blocks  
    │       ├───Block  
    │       └───ϵ  
    └───OpeningTag  
        ├───Attributes  
        │   ├───Attributes  
        │   ├───SingleAttribute  
        │   │   ├───AttributeValue  
        │   │   │   └───URI_STRING  
        │   │   ├───Name  
        │   │   │   └───STRING  
        │   │   └───SchemaName  
        │   │       └───STRING  
        │   └───ϵ  
        ├───Name  
        │   └───STRING  
        └───SchemaName  
            └───STRING  
</pre>

<hr>

### Examples:
Example For XML Reader: [1-xmlreader](https://github.com/RishabhBhatnagar/gordf/blob/master/examples/1-xmlread/exampleXmlReader.go)

<hr>

### Associated Significant Commits:
1. [3e71687](https://github.com/spdx/gordf/commit/3e71687ef7fc0a78ecaddf34b2cd3fb0997b3526): Initial version of XMLReader
2. [d8bd2d8](https://github.com/spdx/gordf/commit/d8bd2d8f8cc861f77295d0216c3836068a39c3e0): Example For XML-Reader
3. [c428e8a](https://github.com/spdx/gordf/commit/c428e8ae0159934359819e68de492a67bee8d16b): New Package for dealing with URIs
4. [d3bb55e](https://github.com/spdx/gordf/commit/d3bb55ef05fa977c846b4d57d20b14bb5cdcee91): Splitted xmlReader into Utils and Reader for modularity
5. [aee9bfa](https://github.com/spdx/gordf/commit/aee9bfa53fb68a644e48971771bade77680911ed): Wrote Tests for XML-Reader utils










<hr>










## RDFLoader Phase 2: RDF Parser
### Description
This is the second phase in the rdf loader provided by the GoRDF module.
It provides an interface for generating triples from the [rootBlock](https://github.com/RishabhBhatnagar/GSoC-Documentation/wiki/XML-Reader#returns)
the error if any encountered. RDF Parser acts as a dependency of the  RDF 
Loader. The RDF Parser works independently without any dependency from the 
previous phase. User can easily change the phase one and provide relevant data 
structures required by this phase for parsing.

<hr>

### Code Entry Point
[github.com/spdx/gordf/rdfloader/rdfparser](https://github.com/spdx/gordf/tree/master/rdfloader/parser)

<hr>

### Construction And Invocation
Invocation Method:
[Parse(](https://github.com/spdx/gordf/tree/master/rdfloader/parser/parser.go#L241)
[RootBlock](https://github.com/RishabhBhatnagar/GSoC-Documentation/wiki/XML-Reader#returns)
[)](https://github.com/spdx/gordf/tree/master/rdfloader/parser/parser.go#L241)  

<hr>

### Returns
Parse Function returns an error if any.
And, populates the parser with **SchemaDefinition** and **Triples**  

#### Grammar And Definitions of Return Arguments:  
**SchemaDefinition**:  
Map with Key and Value as Strings. Key represents the abbreviation and Value is the absolute URI.  
For example: key="rdf", value="http://www.w3.org/1999/02/22-rdf-syntax-ns#"  

**Grammar of Triples**
<table style="empty-cells: hide;">
    <tr>
        <td>Triples</td><td>-></td><td>Triple Triples | ϵ</td>
    </tr>    <tr>
        <td>Triple</td><td>-></td><td>Subject Predicate Object | <a href="https://github.com/spdx/gordf/blob/master/rdfloader/parser/parser_utils.go#L10">TRIPLE</a></td>
    </tr>    <tr>
        <td>Subject</td><td>-></td><td>Node</td>
    </tr>    <tr>
        <td>Predicate</td><td>-></td><td>Node</td>
    </tr>    <tr>
        <td>Object</td><td>-></td><td>Node</td>
    </tr>    <tr>
        <td>Node</td><td>-></td><td>NodeType ID | <a href="https://github.com/spdx/gordf/blob/master/rdfloader/parser/node.go#L15">NODE</a></td>
    </tr>    <tr>
        <td><a href="https://github.com/spdx/gordf/blob/master/rdfloader/parser/node.go#L5">NodeType</a></td><td>-></td><td>LITERAL | RESOURCELITERAL | NODEIDLITERAL | BLANK | IRI</td>
    </tr>    <tr>
        <td>ID</td><td>-></td><td>STRING</td>
    </tr>
</table>

#### Tree Structure of Return Arguments
<pre>
Triples
├───Triple
│   ├───Object
│   │   └───Node
│   │       ├───ID
│   │       └───NodeType
│   ├───Predicate
│   │   └───Node
│   │       ├───ID
│   │       └───NodeType
│   └───Subject
│       └───Node
│           ├───ID
│           └───NodeType
└───ϵ
</pre>

<hr>

### Examples:
Example For RDF Parser: [2-rdfparser](https://github.com/RishabhBhatnagar/gordf/blob/master/examples/2-rdfparser/exampleRDFParser.go)

<hr>

### Associated Significant Commits:
1. [b70edda](https://github.com/spdx/gordf/commit/b70edda7e243021edfc625535ed2cfeca9760aa3): Add RDF Parser
2. [dd3e455](https://github.com/spdx/gordf/commit/dd3e455dfe71471360fa28258e7f7d9827598daa): Example For RDF Parser
3. [3169b32](https://github.com/spdx/gordf/commit/3169b32760fe631adec33af21e54555ee5468b0c): Tests For RDF Parser
4. [348ba4c](https://github.com/spdx/gordf/commit/348ba4c45a4161b44936d1d7f9dcfec80c3d7045), [68d0d13](https://github.com/spdx/gordf/commit/68d0d13115bcdb6f07dcb9cba52359ee11a0ad53): Support Concurrency
5. [3998529](https://github.com/spdx/gordf/commit/39985292354fcd2576fee047d52571724d240ca2): Tests And Bug Fixes
6. [2595dfa](https://github.com/spdx/gordf/commit/2595dfa820dba4e0b4ebd278630900aead941470): Allow Parser Triples to be a slice of Triples instead of a Map
7. [f7b9334](https://github.com/spdx/gordf/commit/f7b93342963b6214a4a7d9fa49782765f35a019e): Add Support For CDATA Tags
8. [bfa2733](https://github.com/spdx/gordf/commit/bfa2733c9114e672b7a605e48ce44fa688b9be5a): Closure For Terminal Tags
9. [1a36ab0](https://github.com/spdx/gordf/commit/1a36ab036d0e9bb5495e9794b000650e712bc79f): Use String Instead Of Pointer As Keys For A Map
10. [752599d](https://github.com/spdx/gordf/commit/752599dd5bab871d5b2bbfdd01834d1d4b16f29a): NodeToTriples Now returns a dynamic slice of unique triples










<hr>












## RDFWriter
### Description
This is the first phase in the rdf loader provided by the GoRDF module.
It provides an interface for reading the XML file and returning a rootBlock or
the error if any encountered while parsing the xml structure. XML Reader acts 
as a dependency of the  RDF Loader. This two phase structure of the GoRDF 
allows the programmers to easily change the XML Reader with any other reader 
of other representations of the RDF Format.

<hr>

### Code Entry Point
[github.com/spdx/gordf/rdfwriter](https://github.com/RishabhBhatnagar/gordf/tree/master/rdfwriter)    

<hr>

### Construction And Invocation
Invocation Methods: [WriteToFile(writer, triples, schemaDefinition)](https://github.com/RishabhBhatnagar/gordf/blob/master/rdfwriter/rdfwriter.go#L180)  
writer: io.Writer Object in which the content will be written.
triples: List of unordered triples with structure same as [this](https://github.com/RishabhBhatnagar/GSoC-Documentation/wiki/RDFLoader-Phase-2:-RDF-Parser#tree-structure-of-return-arguments)

<hr>

### Returns
error if any is encountered while serialising the triples into RDF/XML format.

<hr>

### Examples:
Example For RDF Writer: [4-rdfwriter](https://github.com/RishabhBhatnagar/gordf/blob/master/examples/4-rdfwriter/exampleRDFWriter.go)

<hr>

### Associated Significant Commits:
1. [503dea6](https://github.com/RishabhBhatnagar/gordf/commit/503dea6c3f4747ffe94dd89e121e8374c858f23f): Biggest Update wrt RDF Writer. Adds Topological Sorting, Utils for RDF Writer and, Tests For the same. Almost everything of the RDF writer is added in this commit.
2. [f9e43c5](https://github.com/RishabhBhatnagar/gordf/commit/f9e43c575460da9e49fe44355898710e6149dda4): Add Support For Default NameSpaces
3. [1a36ab0](https://github.com/RishabhBhatnagar/gordf/commit/1a36ab036d0e9bb5495e9794b000650e712bc79f): Map of nodeToTriples now use strings as the keys instead of pointers providing a better and sturdy querying.








<hr>









## UseCase and Applications of GoRDF
1. [tools-golang](https://www.github.com/spdx/tools-golang/tree/gordf): for more info, read "[Application Of GoRDF (tools-golang)](https://github.com/RishabhBhatnagar/GSoC-Documentation/wiki/Application-Of-GoRDF-(tools-golang))"

### What is tools-golang?  
tools-golang is a collection of Go packages intended to make it easier for Go
programs to work with SPDX® files.  
Till 27th August 2020, repository provides following functionalities:
1. Tag Value Loader
2. Tag Value Saver
3. SPDX Document builder
4. Compare Licenses

For more examples and use cases, refer [examples](https://github.com/spdx/tools-golang/tree/master/examples)

### Description Of The UseCase
The main branch doesn't provide functionality for RDF Loading and Writing SPDX
files into RDF format. There's a new branch called 
[gordf](https://github.com/spdx/tools-golang/tree/gordf) which attempts to 
add these supports to the library.  
Currently, gordf branch doesn't allow writing SPDX document to RDF format, but 
it allows user to load their RDF files into SPDX Document or validate it.

<hr>

### Packages Provided By The _gordf_ Branch
1. RDFLoader

<hr>

## Code Entry point
[github.com/spdx/tools-golang/gordf/rdfloader](https://github.com/spdx/tools-golang/tree/gordf/rdfloader)

<hr>

### Construction And Invocation
Invocation Method:
[Load2_2(reader)](https://github.com/spdx/tools-golang/blob/gordf/rdfloader/rdfloader.go#L12)
reader is a io.Reader object from where the rdf file content will be read from.

### Returns
Read function returns a [**spdxDocument**](https://github.com/spdx/tools-golang/blob/35fc7e067f87dcffc84fee5e832d8346cac909a0/spdx/document.go#L22) and error if any.

### Associated Significant Commits
1. [f609198](https://github.com/spdx/tools-golang/commit/f6091982769ca08e7604a1be79afdb8902717114): Biggest Update For this Branch. It integrates gordf to generate triples and includes code to parse triples and set it to the spdx document. It doesn't support License to a full extent.
2. [d8eb2d8](https://github.com/spdx/tools-golang/commit/d8eb2d8eb65d7079b14f4cba9be301e5c0fa9f28): Added Support For All types of SPDX License.
