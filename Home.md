WatDiv Dataset Description Language Tutorial
============================================
This page is a modified version of the original documentation [here](https://dsg.uwaterloo.ca/watdiv/watdiv-schema-tutorial) and aims to explain the specificities of this fork.
* * *

#### Author: Güneş Aluç, Minh-Hoang DANG

1\. Overview
------------

The WatDiv dataset description language enables users to create their own test databases and/or customize existing ones.

The WatDiv dataset description language consists of four main constructs: namespace declarations ([Section 2](#_sec_namespaces)), entity declarations ([Section 3](#_sec_entities)), literal property declarations ([Section 4](#_sec_literal_properties)), which are enclosed within entity declarations, and non-literal property declarations ([Section 5](#_sec_non_literal_properties)).

A dataset description model needs to conform to the following syntax:

|                                                                                                                                                                                                	|
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| [DatasetDescriptionModel](#DatasetDescriptionModel) :== [NamespaceDeclaration](#NamespaceDeclaration)\* [EntityDeclaration](#EntityDeclaration)+ [PropertyDeclaration](#PropertyDeclaration)\* 	|

In other words, it must consist of zero or more [NamespaceDeclaration](#NamespaceDeclaration) constructs, followed by at least one [EntityDeclaration](#EntityDeclaration) construct, followed by zero or more [PropertyDeclaration](#PropertyDeclaration) constructs.

2\. Declaring Namespaces
------------------------

Namespace declarations are optional but highly recommended as they simplify schema development and improve readability.

Namespace declarations consist of two parts: a _namespace identifier_ ([NSIdentifier](#NSIdentifier)) and a _prefix_ ([NSPrefix](#NSPrefix)) part, and they have the following syntax:

|                                               	|     	|                                                                                            	|
|-----------------------------------------------	|-----	|--------------------------------------------------------------------------------------------	|
| [NSIdentifier](#NSIdentifier)                 	| ::= 	| [NCName](https://www.w3.org/TR/1999/REC-xml-names-19990114/#NT-NCName)                     	|
| [NSPrefix](#NSPrefix)                         	| ::= 	| [URI](https://www.w3.org/TR/rdf11-concepts/#section-IRIs)                                  	|
| [NSLocalName](#NSLocalName)                   	| ::= 	| [NCName](https://www.w3.org/TR/1999/REC-xml-names-19990114/#NT-NCName)                     	|
| [NamespaceDeclaration](#NamespaceDeclaration) 	| ::= 	| '#namespace'   '\\s'   [NSIdentifier](#NSIdentifier)   '='   [NSPrefix](#NSPrefix)   '\\n' 	|

Consider the following namespace declaration:

#namespace	watdiv=http://db.uwaterloo.ca/watdiv/

The prefix _http://db.uwaterloo.ca/watdiv/_ is assigned to the namespace identifier _watdiv_, which can be cross-referenced in subsequent statements using the syntax [NSIdentifier](#NSIdentifier):[NSLocalName](#NSLocalName). In that case, [NSIdentifier](#NSIdentifier) will be automatically replaced by the prefix _http://db.uwaterloo.ca/watdiv/_.

For example,
```xml
 watdiv:**Genre** 
```

will become

```xml
 http://db.uwaterloo.ca/watdiv/**Genre** 
```

3\. Declaring Entities
----------------------

WatDiv dataset description model supports two types of entities: `_scalable_` and `_non-scalable_`.

The number of instantiations of a scalable entity increases proportionally with the scale factor used in [dataset generation](http://db.uwaterloo.ca/watdiv/#installation). In contrast, non-scalable entities always have a constant number of instantiations, irrespective of the scale factor.

Both [scalable](#ScalableEntity) and [non-scalable](#NonScalableEntity) entity declarations have a similar syntax, as shown by the grammar rules below:

[EntityName](#EntityName)

::=

[URI](https://www.w3.org/TR/rdf11-concepts/#section-IRIs)   |   [NSIdentifier](#NSIdentifier)   ':'   [NSLocalName](#NSLocalName)

[PropertyName](#PropertyName)

::=

[URI](https://www.w3.org/TR/rdf11-concepts/#section-IRIs)   |   [NSIdentifier](#NSIdentifier)   ':'   [NSLocalName](#NSLocalName)  

[EntityCount](#EntityCount)

::=

\[0-9\]+

[NonScalableEntity](#NonScalableEntity)

::=

'<type\*>'   '\\s'   [EntityName](#EntityName)   '\\s'   [EntityCount](#EntityCount)   '\\n'

    [PGroupDeclaration](#PGroupDeclaration)\*

'</type>'   '\\n'  

[ScalableEntity](#ScalableEntity)

::=

'<type>'   '\\s'   [EntityName](#EntityName)   '\\s'   [EntityCount](#EntityCount)   '\\n'

    [PGroupDeclaration](#PGroupDeclaration)\*

'</type>'   '\\n'  

[EntityDeclaration](#EntityDeclaration)

::=

[ScalableEntity](#ScalableEntity)   |   [NonScalableEntity](#NonScalableEntity)

In other words, non-scalable entity declarations start with the tag _<type\*>_ while scalable entity declarations with the tag _<type>_. They both end with the tag _</type>_.

The opening tag is followed by two parameters, namely, [EntityName](#EntityName) and [EntityCount](#EntityCount):

*   [EntityName](#EntityName) is a URI, either provided directly, or constructed through dereferencing [namespaces](#_sec_namespaces).
*   [EntityCount](#EntityCount) indicates the number of instances to be generated per scale factor. If a non-scalable entity is being declared, [EntityCount](#EntityCount) corresponds directly to the total number of instances to be generated.

Consider the following non-scalable entity declaration:

<type\*>		watdiv:Genre 20
	...	
</type>

The dataset generator will interpret the command and instantiate the following 20 _Genre_ instances:

<http://db.uwaterloo.ca/watdiv/Genre0>
<http://db.uwaterloo.ca/watdiv/Genre1>
<http://db.uwaterloo.ca/watdiv/Genre2>

		...

<http://db.uwaterloo.ca/watdiv/Genre19>

These instances can appear as the subject or object of an RDF triple.

Next, consider the following scalable entity declaration:

<type>		watdiv:Product 250
	...
</type>

Let us assume that in this case, the dataset generator is invoked at scale factor 20. This means that there will be a total of 20 × 250 = 5000 _Product_ instances, as illustrated below:

<http://db.uwaterloo.ca/watdiv/Product0>
<http://db.uwaterloo.ca/watdiv/Product1>
<http://db.uwaterloo.ca/watdiv/Product2>

		...

<http://db.uwaterloo.ca/watdiv/Product4999>

4\. Declaring Literal Properties
--------------------------------

[InstantiationProbability](#InstantiationProbability)

::=

\[0-1\] ( '.' \[0-9\]+ )?

[PGroupDeclaration](#PGroupDeclaration)

::=

'<pgroup>'   '\\s'   [InstantiationProbability](#InstantiationProbability)   ('\\s'   '\\@'   [EntityName](#EntityName))?   '\\n'

    [LiteralPropertyDeclaration](#LiteralPropertyDeclaration)+

'</pgroup>'   '\\n'

Each entity declaration consists of a zero or more number of [PGroupDeclaration](#PGroupDeclaration) constructs. A Property Group Declaration ([PGroupDeclaration](#PGroupDeclaration)), whose syntax is given in the table above, is used within an [EntityDeclaration](#EntityDeclaration) to generate RDF triples in which

*   the entity that is being declared is the subject of the triple, and
*   the object of the triple is a literal.

Consider the following [PGroupDeclaration](#PGroupDeclaration):

<type>		watdiv:Product 250
  <pgroup>	1.0
    #predicate	watdiv:name	string
  </pgroup>
</type>

Let us assume that the dataset generator is invoked at scale factor 20, as in [Section 3](#_sec_entities). Hence, 5000 _Product_ instances will be generated. Then, the Property Group Declaration in the example dictates that for each _Product_ instance \[Product0 .. Product4999\], the dataset generator will generate an RDF triple as follows:

<http://db.uwaterloo.ca/watdiv/Product0>	<http://db.uwaterloo.ca/watdiv/name>	"random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product1>	<http://db.uwaterloo.ca/watdiv/name>	"another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product2>	<http://db.uwaterloo.ca/watdiv/name>	"yet another random sequence of words" .

								...

<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/name>	"yet yet another random sequence of words" .

Often, it may be more realistic to generate a dataset in which not every _Product_ instance has the attribute _watdiv:name_. This is really easy to achieve with WatDiv: just change the [InstantiationProbability](#InstantiationProbability), which is the first parameter of the _<pgroup>_ construct in a [PGroupDeclaration](#PGroupDeclaration).

Consider a slightly modified version of the example, in which the [InstantiationProbability](#InstantiationProbability) is 0.2:

<type>		watdiv:Product 250
  <pgroup>	**0.2**
    #predicate	watdiv:name	string
  </pgroup>
</type>

This would result in the generation of an RDF dataset, in which only approximately 1⁄5 of the _Product_ instances have the attribute _watdiv:name_. These _Product_ instances are selected uniformly at random during dataset generation. Consequently, one might obtain a dataset such as the following:

<http://db.uwaterloo.ca/watdiv/Product4>	<http://db.uwaterloo.ca/watdiv/name>	"random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product9>	<http://db.uwaterloo.ca/watdiv/name>	"another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product12>	<http://db.uwaterloo.ca/watdiv/name>	"yet another random sequence of words" .

								...

<http://db.uwaterloo.ca/watdiv/Product4996>	<http://db.uwaterloo.ca/watdiv/name>	"yet yet another random sequence of words" .

The WatDiv dataset generator is also sensitive to type assertions. A type assertion is an RDF triple of the form:

_S_ <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> _C_ .

where _S_ and _C_ are both URIs, _C_ denotes an [RDF Schema Class](https://www.w3.org/TR/rdf-schema/#ch_classes), and the triple reads as "_S_ is an instance of class _C_".

For example, let us assume that the following type assertions have already been asserted for various _Product_ instances (in [Section 5](#_sec_non_literal_properties), we will see how such type assertions can be made).

<http://db.uwaterloo.ca/watdiv/Product0>	<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>	<http://db.uwaterloo.ca/watdiv/Book>	.
<http://db.uwaterloo.ca/watdiv/Product1>	<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>	<http://db.uwaterloo.ca/watdiv/Book>	.

								...

<http://db.uwaterloo.ca/watdiv/Product998>	<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>	<http://db.uwaterloo.ca/watdiv/Book>	.
<http://db.uwaterloo.ca/watdiv/Product999>	<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>	<http://db.uwaterloo.ca/watdiv/Book>	.

Then, it is possible to restrict the domain of a [PGroupDeclaration](#PGroupDeclaration) to a particular [RDF Schema Class](https://www.w3.org/TR/rdf-schema/#ch_classes), using the following syntax:

<type>		watdiv:Product 250
  <pgroup>	1.0	@**watdiv:Book**
    #predicate	watdiv:name	string
  </pgroup>
</type>

The code snippet above will result in the generation of the following RDF triples:

<http://db.uwaterloo.ca/watdiv/Product0>	<http://db.uwaterloo.ca/watdiv/name>	"random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product1>	<http://db.uwaterloo.ca/watdiv/name>	"another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product2>	<http://db.uwaterloo.ca/watdiv/name>	"yet another random sequence of words" .

								...

<http://db.uwaterloo.ca/watdiv/Product999>	<http://db.uwaterloo.ca/watdiv/name>	"yet yet another random sequence of words" .

Note how instances \[Product1000 .. Product4999\] have been excluded from the generation process due to the type restriction.

A [PGroupDeclaration](#PGroupDeclaration) consists of one or more [LiteralPropertyDeclaration](#LiteralPropertyDeclaration) constructs, each starting with the reserved keyword _#predicate_.

During dataset generation, the [LiteralPropertyDeclaration](#LiteralPropertyDeclaration)s within a single [PGroupDeclaration](#PGroupDeclaration) are processed as whole. This implies that for a particular entity instance, either **all** or **none** of the properties described by the [LiteralPropertyDeclaration](#LiteralPropertyDeclaration)s within the same [PGroupDeclaration](#PGroupDeclaration) will be instantiated.

For example, the following code snippet:

<type>		watdiv:Product 250
  <pgroup>	0.2
    #predicate	watdiv:name		string
    #predicate	watdiv:purchaseDate	date
  </pgroup>
</type>

will result in approximately one in every five _Product_ to be instantiated with **both** _watdiv:name_ and _watdiv:purchaseDate_ properties; thus, the generation of an RDF dataset such as the one below:

<http://db.uwaterloo.ca/watdiv/Product4>	<http://db.uwaterloo.ca/watdiv/name>		"random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product4>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-01" .
<http://db.uwaterloo.ca/watdiv/Product9>	<http://db.uwaterloo.ca/watdiv/name>		"another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product9>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-02" .
<http://db.uwaterloo.ca/watdiv/Product12>	<http://db.uwaterloo.ca/watdiv/name>		"yet another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product12>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-03" .

								...

<http://db.uwaterloo.ca/watdiv/Product4996>	<http://db.uwaterloo.ca/watdiv/name>	"yet yet another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product4996>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-31" .

Now, consider the following code snippet, which will result in a completely different behaviour:

<type>		watdiv:Product 250
  <pgroup>	0.2
    #predicate	watdiv:name		string
  </pgroup>
  <pgroup>	0.2
    #predicate	watdiv:purchaseDate	date
  </pgroup>
</type>

In the code snippet above, properties _watdiv:name_ and _watdiv:purchaseDate_ do not appear within the same [PGroupDeclaration](#PGroupDeclaration) constructs. Therefore, these two properties will be instantiated for an independently randomly selected subset of _Product_ instances, which may not be the same as the previous case. This behaviour is demonstrated by the following RDF dataset:

<http://db.uwaterloo.ca/watdiv/Product3>	<http://db.uwaterloo.ca/watdiv/name>		"random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product4>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-01" .
<http://db.uwaterloo.ca/watdiv/Product7>	<http://db.uwaterloo.ca/watdiv/name>		"another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product9>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-02" .
<http://db.uwaterloo.ca/watdiv/Product12>	<http://db.uwaterloo.ca/watdiv/name>		"yet another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product12>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-03" .

								...

<http://db.uwaterloo.ca/watdiv/Product4996>	<http://db.uwaterloo.ca/watdiv/name>		"yet yet another random sequence of words" .
<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/purchaseDate>	"2015-01-31" .

[LiteralType](#LiteralType)

::=

INTEGER | integer | STRING | string | DATE | date | NAME | name

[LiteralValue](#LiteralValue)

::=

see [RDF Documentation](https://www.w3.org/TR/rdf11-concepts/#section-Graph-Literal)

[DistributionType](#DistributionType)

::=

UNIFORM | uniform | NORMAL | normal | ZIPFIAN | zipfian

[LiteralPropertyDeclaration](#LiteralPropertyDeclaration)

::=

'#predicate'   '\\s'   [PropertyName](#PropertyName)   '\\s'   [LiteralType](#LiteralType)   ( '\\s'   [LiteralValue](#LiteralValue)   '\\s'   [LiteralValue](#LiteralValue) ( '\\s'   [DistributionType](#DistributionType) )? )?   '\\n'

The syntax of a [LiteralPropertyDeclaration](#LiteralPropertyDeclaration) construct is provided in the table above. In summary, there are 3 use cases, which are all shown in the table below.

Use Case

Syntax

Example

[1](#_use_case_lpd_1)

'#predicate' '\\s' [PropertyName](#PropertyName) '\\s' [LiteralType](#LiteralType) '\\n'

#predicate   watdiv:annualIncome   integer

[2](#_use_case_lpd_2)

'#predicate' '\\s' [PropertyName](#PropertyName) '\\s' [LiteralType](#LiteralType) '\\s' [LiteralValue](#LiteralValue) '\\s' [LiteralValue](#LiteralValue) '\\n'

#predicate   watdiv:annualIncome   integer   11000 100000

[3](#_use_case_lpd_3)

'#predicate' '\\s' [PropertyName](#PropertyName) '\\s' [LiteralType](#LiteralType) '\\s' [LiteralValue](#LiteralValue) '\\s' [LiteralValue](#LiteralValue) '\\s' [DistributionType](#DistributionType) '\\n'

#predicate   watdiv:annualIncome   integer   11000 100000   normal

In the [first use case](#_use_case_lpd_1), two parameters are used: [PropertyName](#PropertyName) and [LiteralType](#LiteralType).

[PropertyName](#PropertyName) sets the URI of the predicate of the RDF triples that are to be generated, and [LiteralType](#LiteralType) determines the type of the literal objects in the RDF triples. Currently, WatDiv supports the generation of 4 types, namely, _INTEGER_, _STRING_, _DATE_ and _NAME_. Syntactically, these types correspond to [XML Schema Definition Language](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/) datatypes [no decimal point numeral](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#nt-noDecNuml), [string](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#string), [date](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#date), and [string](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#string), respectively. The value space of each type is given in the table below. Unless range values are specified by the user (cf., use cases [2](#_use_case_lpd_2) and [3](#_use_case_lpd_3)), the WatDiv data generator assumes the default ranges given in the table below.

WatDiv Datatype

Syntax

Value Space

Default Range

INTEGER

[no decimal point numeral](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#nt-noDecNuml)

C++ (signed) int

\[0, 65535\]

STRING

[string](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#string)

C++ char\[\]

\["A", "z"\]

DATE

[date](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#date)

\["1970-01-01", _Current Date_\]

\["1970-01-01", _Current Date_\]

NAME

[string](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#string)

Popular English first/last names

\["A", "z"\]

In the [second use case](#_use_case_lpd_2), two additional parameters are used to enforce a minimum and maximum range on the generated literal objects (minimum and maximum values, respectively).

In the [third use case](#_use_case_lpd_3), in addition to the minimum and maximum range values, it is possible to instruct the WatDiv data generator to use a particular [distribution](#DistributionType), using which literal object values are generated.

5\. Declaring Non-Literal Properties
------------------------------------

[SubjectCardinality](#SubjectCardinality)

::=

\[1-2\]

[ObjectCardinality](#ObjectCardinality)

::=

\[1-9\]\[0-9\]\*

[ObjectCardinalityDistribution](#ObjectCardinalityDistribution)

::=

UNIFORM | uniform | NORMAL | normal

[PropertyDeclaration](#PropertyDeclaration)

::=

#association

        '\\s' [EntityName](#EntityName) '\\s' [PropertyName](#PropertyName) '\\s' [EntityName](#EntityName)

        '\\s' [SubjectCardinality](#SubjectCardinality) '\\s' [ObjectCardinality](#ObjectCardinality) ('\[' [ObjectCardinalityDistribution](#ObjectCardinalityDistribution) '\]')?

        '\\s' [InstantiationProbability](#InstantiationProbability) '\\s' [DistributionType](#DistributionType)

        ( '\\@' [EntityName](#EntityName) '\\@' [EntityName](#EntityName) )? '\\n'

A [PropertyDeclaration](#PropertyDeclaration), whose syntax is given in the table above, dictates the generation of RDF triples, where _both_ the subject and the object of a triple are URIs.

In other words, a [PropertyDeclaration](#PropertyDeclaration) relates instances of two entities (indicated by the first and third parameters) using an RDF predicate (indicated by the second parameter). The first parameter determines the subject entity, and the third parameter determines the object entity.

For example, the following [PropertyDeclaration](#PropertyDeclaration)

#association     watdiv:Product  watdiv:availableAt  watdiv:Retailer  ... (For readability, only the first three parameters are shown.)

might result in the generation of a set of RDF triples such as the following:

<http://db.uwaterloo.ca/watdiv/Product0>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer23> .
<http://db.uwaterloo.ca/watdiv/Product1>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer1> .
<http://db.uwaterloo.ca/watdiv/Product2>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer46> .
								...

<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer5> .

In a [PropertyDeclaration](#PropertyDeclaration), the relationship between the entities can be defined in multiple ways. In particular, this relationship can be one of:

1.  one-to-one,
2.  one-to-many,
3.  many-to-one, and
4.  many-to-many

relationships. To achieve cases (1) and (2), [SubjectCardinality](#SubjectCardinality) must be set to 1, and to achieve cases (3) and (4), [SubjectCardinality](#SubjectCardinality) must be set to 2. Likewise, to achieve cases (1) and (3), the [ObjectCardinality](#ObjectCardinality) must be set to 1. Unlike [SubjectCardinality](#SubjectCardinality), to achieve cases (2) and (4), [ObjectCardinality](#ObjectCardinality) can be set to any integer value greater than or equal to 2.

[ObjectCardinality](#ObjectCardinality) is used by the WatDiv data generator to determine how many RDF triples to generate for each unique subject instance. More specifically, for each unique subject instance, the WatDiv data generator picks a number between 1 and the value of [ObjectCardinality](#ObjectCardinality) uniformly at random and generates that many RDF triples. Optionally, this distribution can be configured with the [ObjectCardinalityDistribution](#ObjectCardinalityDistribution) parameter.

For example, for the following [PropertyDeclaration](#PropertyDeclaration),

#association     watdiv:Product  watdiv:availableAt  watdiv:Retailer	2 5 ... (For readability, the remaining parameters have been omitted.)

WatDiv may generate the following dataset:

<http://db.uwaterloo.ca/watdiv/Product0>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer157> .
<http://db.uwaterloo.ca/watdiv/Product0>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer198> .
<http://db.uwaterloo.ca/watdiv/Product0>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer2> .
<http://db.uwaterloo.ca/watdiv/Product1>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer1000> .

								...

<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer5> .
<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer1000> .
<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer7> .
<http://db.uwaterloo.ca/watdiv/Product4999>	<http://db.uwaterloo.ca/watdiv/availableAt>	<http://db.uwaterloo.ca/watdiv/Retailer2> .

Note that in the dataset above, _Product_ instances are related to _Retailer_ instances in a many-to-many fashion, where each _Product_ can be related to \[1 .. 5\] _Retailer_s.

Like in [PGroupDeclaration](#PGroupDeclaration), the [InstantiationProbability](#InstantiationProbability) parameter controls the probability that an instance of the subject entity can participate in the relationship. For example, in the following one-to-one relationship, only 10% of _Product_ instances will be available at a _Retailer_:

#association     watdiv:Product  watdiv:availableAt  watdiv:Retailer	1 1	**0.1** ... (For readability, the remaining parameters have been omitted.)

The [DistributionType](#DistributionType) parameter determines from which distribution the object entity instances should be drawn.

The last two optional parameters provide means to apply type restrictions respectively to the subject and object entity instances.

[![David R. Cheriton School of Computer Science logo](https://uwaterloo.ca/brand/sites/ca.brand/files/waterloo_david_r_cheriton_school_logo_horiz_rev_rgb.png)](https://cs.uwaterloo.ca)

Data Systems Group  
David R. Cheriton School of Computer Science  
University of Waterloo  
200 University Avenue West  
Waterloo, ON N2L 3G1 Canada

[How to reach the University of Waterloo](http://www.adm.uwaterloo.ca/infoipa/howtoreach.html). Contains road maps and directions by public transportation.

[Campus map](https://www.uwaterloo.ca/map/). The School of Computer Science is located in the William G. Davis Computer Research Centre (DC).

[Provide website feedback](/cdn-cgi/l/email-protection#fc989ed18b999e919d8f88998ebc9f8fd2898b9d88998e909393d29f9d).

University of Waterloo

University of Waterloo

43.471468

\-80.544205

200 University Avenue West

Waterloo, ON, Canada  N2L 3G1

[+1 519 888 4567](tel:+1-519-888-4567)

*   [Contact Waterloo](https://uwaterloo.ca/about/contact-us)
*   [Maps & Directions](https://uwaterloo.ca/map/)
*   [WatSAFE](https://uwaterloo.ca/watsafe/)
*   [Accessibility](https://uwaterloo.ca/human-resources/accessibility)
*   [Privacy](https://uwaterloo.ca/privacy/)
*   [Copyright](https://uwaterloo.ca/copyright)
*   [News](https://uwaterloo.ca/news/)
*   [Careers](https://uwaterloo.ca/careers/)
*   [Feedback](https://uwaterloo.ca/about/contact-us/contact-form)

*   [](https://www.facebook.com/university.waterloo)
*   [](https://twitter.com/uWaterloo)
*   [](https://www.youtube.com/uwaterloo)
*   [](https://instagram.com/uofwaterloo/)
*   [](https://www.linkedin.com/school/uwaterloo)

[@uwaterloo social directory](https://uwaterloo.ca/social-media/)

The University of Waterloo acknowledges that much of our work takes place on the traditional territory of the Neutral, Anishinaabeg and Haudenosaunee peoples. Our main campus is situated on the Haldimand Tract, the land granted to the Six Nations that includes six miles on each side of the Grand River. Our active work toward reconciliation takes place across our campuses through research, learning, teaching, and community building, and is centralized within our [Indigenous Initiatives Office](https://uwaterloo.ca/human-rights-equity-inclusion/indigenousinitiatives).

[Log in](/mellon/login?ReturnTo=%2Fwatdiv%2Fwatdiv-schema-tutorial)

<!--//--><!\[CDATA\[//><!-- window.eu\_cookie\_compliance\_cookie\_name = ""; //--><!\]\]>