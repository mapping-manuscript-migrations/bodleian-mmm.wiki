Bodleian MMM
============

[June 2018](https://www.glam.ox.ac.uk/sites/default/files/glam/documents/media/d10-7_ow7-slides_20180612_1.pdf)

Main contribution by Andrew Morrison.

# Background

The [TEI](http://www.tei-c.org/) XML format has been chosen for detailed cataloguing of manuscripts at the Bodleian (and elsewhere) because of its rich and flexible syntax.
A custom schema, including mainly the [TEI P5 modules](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ST.html) for [manuscript descriptions](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/MS.html), has been created, with minor variations for Western, Islamic and Oriental manuscripts.

The Medieval manuscripts colletions are catalogued in the most detail, with a lot of work having been done to create local authority files for works, people and places - also in TEI - by Matthew Holford. These files are stored in a [GitHub repository](https://github.com/bodleian/medieval-mss), with a [web site](https://medieval.bodleian.ox.ac.uk/) built using open source technologies including XSLT, XQuery, Solr and Blacklight providing a user interface.

# Aims

To express the key metadata fields and relationships between entities (manuscripts, parts, works, authors and other people, places) as Linked Data by simplifying the TEI data structure, and mapping that to [CIDOC-CRM](http://www.cidoc-crm.org/) and [FRBRoo](https://en.wikipedia.org/wiki/FRBRoo) ontologies using the [3M tool](http://139.91.183.3/3M/).

A particular focus was on mapping provenance information to enable the [Mapping Manuscript Migrations](http://mappingmanuscriptmigrations.org/) project to track the ownership history of manuscripts.
Some examples of the use of SPARQL to query origin, provenance, and acquisition events by location and time are included in a [presentation given in June 2018](https://www.glam.ox.ac.uk/sites/default/files/glam/documents/media/d10-7_ow7-slides_20180612_1.pdf).

# Simplification of TEI manuscript descriptions

The source TEI data can be complex and hierarchical, with potentially a manuscript divided into several parts, each with its own history and containing works-within-works (e.g. a collection of poetry and individual poems.)

Provenance information has been catalogued in a variety of different styles (e.g. a single XML element describing the entire history of the manuscript or multitple elements each recounting one event). Dates might be encoded with `date` tags or attributes on the `provenance` element.
So an [XQuery script](https://github.com/bodleian/medieval-mss/blob/master/processing/analysis/simplified-xml-for-3m.xquery) was developed to extract the relevant information in a more rigid structure, for easier mapping in the 3M tool.

The schema of the resulting simplified XML format evolved in response to changing requirements, so isn't as logically-structured as it could be, but the XSD can be viewed here. **TODO: Add link to XSD file**

# Reconciliation

The names of people (including authors and former owners), works, organizations, and places in manuscript descriptions are controlled by local authority files.

These have been, in turn, manually reconcilated with URIs of records in external authorities such as VIAF, Library of Congress, Bibliothèque nationale de France, Système Universitaire de Documentation, Gemeinsame Normdatei, and WikiData.

Instances in the manuscripts are linked to entries in the local authority files via `key` attributes. For example, each of the five copies in five different manuscripts of _De quantitate animae_ by Augustinus have a key of `work_778`, corresponding to the entry with that ID in [local works authority file](https://github.com/bodleian/medieval-mss/blob/master/works.xml). Augustinus himself has a [local persons authority file](https://raw.githubusercontent.com/bodleian/medieval-mss/master/persons.xml) entry with an ID of 'person_66806872', to which all mentions of him in the manuscript refer, and which has been reconciled with all the aforementioned global authories.

The script to generate simplified XML turns those into URIs. The authority files themselves, being essentially flat lists, were mapped in the 3M tool directly.

# Contacts

* For questions about cataloguing and the authority files [Matthew Holford](mailto:matthew.holford@bodleian.ox.ac.uk)
* For questions about the simplification script [Andrew Morrison](mailto:andrew.morrison@bodleian.ox.ac.uk)
* For questions about the mapping in 3M tool [Athanasios Velios](mailto:athanasios.velios@oerc.ox.ac.uk)

# Step by step procedure for export

1. Clone git@github.com:bodleian/medieval-mss.git to your computer
2. cd processing/analysis/
3. Run ./simplified-xml-for-3m.sh
4. cd results/
5. Check simplified-xml-for-3m.log in case of broken input files, unreadable dates, or unrecognized languages
6. The output is written to simplified-xml-for-3m.xml

# Detailed review of data in individual fields

## Field list and mapping

The following table represents the mapping of TEI elements/attributes to the simplified XML and from there to the ontologies configured in the 3M tool. It is presented roughly in order of hierarchy in the TEI:

<table>
 <thead>
  <tr>
   <th>TEI element</th>
   <th>
   <p><span>Field in simplified XML</span></p>
   </th>
   <th>
   <p><span>Ontology mapping in 3M</span></p>
   </th>
   <th>
   <p><span>Notes and <i>Example values</i></span></p>
   </th>
  </tr>
 </thead>
 <tr>
  <td>
  <p>&nbsp;</p>
  </td>
  <td>
  <p>manuscripts</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
  <td>
  <p>Root element container for all the manuscripts in all
  the TEI files in <span class=InternetLink><a
  href="https://github.com/bodleian/medieval-mss/tree/master/collections"><span
 >https://github.com/bodleian/medieval-mss/tree/master/collections</span></a></span></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>TEI</p>
  </td>
  <td>
  <p>manuscript</p>
  </td>
  <td>
  <p>crm:E24_Physical_Man-Made_Thing</p>
  <p>and frbr:F4_Manifestation_Singleton if the manuscript
  contains no parts</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>TEI/@xml:id</p>
  </td>
  <td>
  <p>manuscript/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><i><span>https://medieval.bodleian.ox.ac.uk/catalog/manuscript_4603</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msDesc/msIdentifer/idno</p>
  </td>
  <td>
  <p>manuscript/classmark</p>
  </td>
  <td>
  <p>crm:P48_has_preferred_identifier &gt;
  crm:E42_Identifier and frbr:F13_Identifier</p>
  <p>Also rdfs:label for manuscript</p>
  </td>
  <td>
  <p><i><span>MS. Douce
  252</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>titleStmt/title[@type='collection']</p>
  </td>
  <td>
  <p>manuscript/collection</p>
  </td>
  <td>
  <p>crm:P46i_forms_part_of &gt; crm:E78_Collection</p>
  </td>
  <td>
  <p><i><span>MSS. Douce</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msDesc/msIdentifier/repository</p>
  </td>
  <td>
  <p>manuscript/repository</p>
  </td>
  <td>
  <p>crm:P46i_forms_part_of &gt; crm:E78_Collection</p>
  </td>
  <td>
  <p><i><span>Bodleian
  Library</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msDesc/msIdentifier/institution</p>
  </td>
  <td>
  <p>manuscript/institution</p>
  </td>
  <td>
  <p>frbr:F44_Bibliographic_Agency</p>
  </td>
  <td>
  <p><i><span>University
  of Oxford</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msPart</p>
  </td>
  <td>
  <p>part</p>
  </td>
  <td>
  <p>frbr:F4_Manifestation_Singleton</p>
  <p>crm:E24_Physical_Man-Made_Thing</p>
  </td>
  <td>
  <p>Container for metadata fields about a part in a
  composite manuscript. About 10% of manuscripts have parts. For the rest, the
  following fields are child elements of the manuscript</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msPart/@xml:id</p>
  </td>
  <td>
  <p>part/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><i><span>https://medieval.bodleian.ox.ac.uk/catalog/manuscript_2143#MS_Canon_Class_Lat_131-part1</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msPart/msIdentifier/altIdentifier/idno</p>
  </td>
  <td>
  <p>part/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i><span>MS. Canon.
  Class. Lat. 131 - Part 1</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msItem</p>
  </td>
  <td>
  <p>item</p>
  </td>
  <td>
  <p>frbr:F22_Self-Contained_Expression</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>msItem/@xml:id</p>
  </td>
  <td>
  <p>item/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><span>This is the URI
  of the instance of the work in this manuscript. E.g. <i>https://medieval.bodleian.ox.ac.uk/catalog/manuscript_502#MS_Auct_D_inf_2_10-item1</i></span></p>
  </td>
 </tr>
 <tr>
  <td rowspan="3">
  <p>msItem/title</p>
  </td>
  <td>
  <p>item/title</p>
  </td>
  <td>
  <p>frbr:R3i_realises &gt; frbr:F1_Work</p>
  </td>
  <td>
  <p><span>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>item/title/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><span>This is URI of
  the work defined in the authority file, of which this item in this manuscript
  is an instance. E.g. <i>https://medieval.bodleian.ox.ac.uk/catalog/work_3509</i></span></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>item/title/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i><span>Commentary
  on St. Paul's Epistles</span></i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="2">
  <p>msItem/textLang/@mainLang<br/>msItem/textLang/@otherLangs</p>
  </td>
  <td>
  <p>item/language/uri</p>
  </td>
  <td>
  <p>crm:P72_has_language > crm:E56_Language</p>
  </td>
  <td>
  <p><span>This is the URI of the work's languages, each mapped to a Getty URI. The distinction between the "main language" and "other languages", typically of passages within the work or commentary but sometimes 50-50, is not preserved. E.g. <i>http://vocab.getty.edu/aat/300389289</i></span></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>item/language/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i>Church Slavonic</i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="3">
  <p>supportDesc/@material</p>
  </td>
  <td>
  <p>material</p>
  </td>
  <td>
  <p>crm:P45_consists_of &gt; crm:E57_Material</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>material/uri</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
  <td>
  <p><i><span>http://vocab.getty.edu/aat/300014109</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>material/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i>Paper</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>dimensions</p>
  </td>
  <td>
  <p>dimension</p>
  </td>
  <td>
  <p>crm:P43_has_dimension &gt; crm:E54_Dimension</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>dimensions/@unit</p>
  </td>
  <td>
  <p>dimension/unit</p>
  </td>
  <td>
  <p>crm:P91_has_unit &gt; crm:E58_Measurement_Unit</p>
  </td>
  <td>
  <p><i>mm</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>dimensions/@type</p>
  </td>
  <td>
  <p>dimension/type</p>
  </td>
  <td>
  <p>crm:P2_has_type &gt; crm:E55_Type</p>
  </td>
  <td>
  <p>e.g. if @type is <i>leaf</i> the diminsion/type might
  be: <i>max width leaf</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>width/@min</p>
  </td>
  <td rowspan="8">
  <p>dimension/value</p>
  <p>&nbsp;</p>
  </td>
  <td rowspan="8">
  <p>crm:P90_has_value &gt; Literal</p>
  </td>
  <td>
  <p><i>70</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>width/@max</p>
  </td>
  <td>
  <p><i>100</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>width/@quantity</p>
  </td>
  <td>
  <p><i>163</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>width</p>
  </td>
  <td>
  <p>Only used if no attributes exist</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>height/@min</p>
  </td>
  <td>
  <p><i>175</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>height/@max</p>
  </td>
  <td>
  <p><i>180</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>height/@quantity</p>
  </td>
  <td>
  <p><i>310</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>height</p>
  </td>
  <td>
  <p>Only used if no attributes exist</p>
  </td>
 </tr>
 <tr>
  <td rowspan="2">
  <p>layout/@columns</p>
  </td>
  <td>
  <p>layout/columns/min</p>
  </td>
  <td>
  <p>Not mapped</p>
  </td>
  <td>
  <p><i>1</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>layout/columns/max</p>
  </td>
  <td>
  <p>Not mapped</p>
  </td>
  <td>
  <p><i>2</i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="2">
  <p>layout/@ruledLines</p>
  </td>
  <td>
  <p>layout/linespercolumn[@type='ruled']/min</p>
  </td>
  <td>
  <p>Not mapped</p>
  </td>
  <td>
  <p><i>40</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>layout/linespercolumn[@type='ruled']/max</p>
  </td>
  <td>
  <p>Not mapped</p>
  </td>
  <td>
  <p><i>44</i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="2">
  <p>layout/@writtenLines</p>
  </td>
  <td>
  <p><a name="__DdeLink__318_10007446301">layout/linespercolumn[@type='written']</a>/min</p>
  </td>
  <td>
  <p>Not mapped</p>
  </td>
  <td>
  <p><i>18</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>layout/linespercolumn[@type='written']/max</p>
  </td>
  <td>
  <p>Not mapped</p>
  </td>
  <td>
  <p><i>20</i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="2">
  <p>origDate/@when</p>
  </td>
  <td>
  <p>date[@context='origin']/from</p>
  </td>
  <td>
  <p>crm:E12_Production &gt; crm:E52_Time-Span &gt;
  crm:P82a_begin_of_the_begin</p>
  </td>
  <td>
  <p><span>These are
  known, single-year dates but CIDOC-CRM always expects a date range, so
  converted to start of the year, e.g. <i>1475-01-01T00:00:00</i>  </span></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>date[@context='origin']/to</p>
  </td>
  <td>
  <p>crm:E12_Production &gt; crm:E52_Time-Span &gt;
  crm:P82b_end_of_the_end</p>
  </td>
  <td>
  <p><span>End of the
  year, e.g. <i>1475-12-31T23:59:59</i></span></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>origDate/@notBefore</p>
  </td>
  <td>
  <p>date[@context='origin']/from</p>
  </td>
  <td>
  <p>crm:E12_Production &gt; crm:E52_Time-Span &gt;
  crm:P82a_begin_of_the_begin</p>
  </td>
  <td>
  <p><i><span>1390-01-01T00:00:00</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>origDate/@notAfter</p>
  </td>
  <td>
  <p>date[@context='origin']/to</p>
  </td>
  <td>
  <p>crm:E12_Production &gt; crm:E52_Time-Span &gt;
  crm:P82b_end_of_the_end</p>
  </td>
  <td>
  <p><i><span>1400-12-31T23:59:59</span></i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="2">
  <p>acquisition//date/@when</p>
  </td>
  <td>
  <p>date[@context='acquisition']/from</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt; crm:E52_Time-Span
  &gt; crm:P82a_begin_of_the_begin</p>
  </td>
  <td>
  <p><i><span>1756-01-01T00:00:00</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>date[@context='acquisition']/to</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt; crm:E52_Time-Span
  &gt; crm:P82b_end_of_the_end</p>
  </td>
  <td>
  <p><i><span>1756-12-31T23:59:59</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>acquisition//date/@notBefore</p>
  </td>
  <td>
  <p>date[@context='acquisition']/from</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt; crm:E52_Time-Span
  &gt; crm:P82a_begin_of_the_begin</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>acquisition//date/@notAfter</p>
  </td>
  <td>
  <p>date[@context='acquisition']/to</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt; crm:E52_Time-Span
  &gt; crm:P82b_end_of_the_end</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td rowspan="6">
  <p>placeName</p>
  <p>country</p>
  <p>region</p>
  <p>settlement</p>
  </td>
  <td>
  <p>place[@context='acquisition']</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt;
  crm:P28_custody_surrendered_by &gt; crm:E74_Group and frbr:F11_Corporate_Body</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>place[@context='origin']</p>
  </td>
  <td rowspan="2">
  <p>crm:E12_Production &gt; crm:P7_took_place_at &gt;
  crm:E53_Place and frbr:F9_Place</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>place[@context='physdesc']</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>place[@context='title']</p>
  </td>
  <td>
  <p>frbr:F1_Work &gt; crm:P67_refers_to &gt; crm:E53_Place</p>
  </td>
  <td>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>place/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><i><span>https://medieval.bodleian.ox.ac.uk/catalog/place_1000080</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>place/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i><span>Italian</span></i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="7">
  <p>orgName</p>
  </td>
  <td>
  <p>org[@context='acquisition']</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt;
  crm:P28_custody_surrendered_by &gt; crm:E74_Group and frbr:F11_Corporate_Body</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>org[@context='origin']</p>
  </td>
  <td rowspan="2">
  <p>crm:E12_Production &gt;  crm:P11_had_participant &gt; 
  crm:E74_Group</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>org[@context='physdesc']</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>org[@context='title']</p>
  </td>
  <td>
  <p>frbr:F1_Work &gt; crm:P67_refers_to &gt; crm:E74_Group</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>org/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><i><span>https://medieval.bodleian.ox.ac.uk/catalog/org_65</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>org/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i><span>Hickling
  Priory, Norfolk</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>org/role</p>
  </td>
  <td>
  <p>Not mapped, but used to determine mapping of org when
  in provenance, see below.</p>
  </td>
  <td>
  <p><i>formerOwner</i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="7">
  <p>persName</p>
  </td>
  <td>
  <p>person[@context='acquisition']</p>
  </td>
  <td>
  <p>crm:E10_Transfer_of_Custody &gt;
  crm:P28_custody_surrendered_by &gt; crm:E21_Person and frbr:F10_Person</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>person[@context='title']</p>
  </td>
  <td>
  <p>frbr:F1_Work &gt; crm:P67_refers_to &gt;
  crm:E21_Person</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>person[@context='physdesc']</p>
  </td>
  <td>
  <p>crm:E12_Production &gt; crm:P01i_is_domain_of &gt; 
  crm:PC14_carried_out_by &gt; crm:P02_has_range &gt; crm:E21_Person</p>
  </td>
  <td>
  <p><i>&nbsp;</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>person[@context='physdesc']/role</p>
  </td>
  <td>
  <p>crm:E12_Production &gt; crm:P01i_is_domain_of &gt; 
  crm:PC14_carried_out_by &gt; crm:P14.1_in_the_role_of &gt; crm:E55_Type</p>
  </td>
  <td>
  <p><i><span>scribe</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>person/uri</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p><i><span>https://medieval.bodleian.ox.ac.uk/catalog/person_162949</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>person/label</p>
  </td>
  <td>
  <p>rdfs:label</p>
  </td>
  <td>
  <p><i><span>Bartolomeo
  Fontius</span></i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>person/role</p>
  </td>
  <td>
  <p>Not mapped, except when context is physdesc, see
  above, but also used to determine mapping of person when in provenance, see
  below.</p>
  </td>
  <td>
  <p><i><span>scribe</span></i></p>
  </td>
 </tr>
 <tr>
  <td rowspan="16">
  <p>provenance</p>
  </td>
  <td>
  <p>provenance</p>
  </td>
  <td>
  <p>crm:E5_Event</p>
  </td>
  <td>
  <p>This assumes each provenance in the TEI is a single
  event, which may not always be the case.</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/@xml:id</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
  <td>
  <p>ID generated by the script to be unique for each
  provenance event, e.g. <i>manuscript_6327_prov3</i></p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/text</p>
  </td>
  <td>
  <p>crm:P3_has_note &gt; Literal</p>
  </td>
  <td>
  <p>The entire text describing a stage in the provenance
  of the manuscript</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/date</p>
  </td>
  <td>
  <p>crm:P4_has_time-span &gt; crm:E52_Time-Span</p>
  </td>
  <td rowspan="6">
  <p>Each of these child elements of provenance themselves
  have the same child elements listed above when they’re not in provenance. The
  mapping here relates them to the specific stage in the provenance of the
  manuscript.</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/org</p>
  </td>
  <td>
  <p>crm:P11_had_participant &gt; crm:E74_Group</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/org[@role='formerOwner']</p>
  </td>
  <td>
  <p>crm:P51_has_former_or_current_owner &gt; crm:E74_Group</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/person</p>
  </td>
  <td>
  <p>crm:P11_had_participant &gt; crm:E21_Person and
  frbr:F10_Person</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/person[@role='formerOwner']</p>
  </td>
  <td>
  <p>crm:P51_has_former_or_current_owner &gt;
  crm:E21_Person and frbr:F10_Person</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>provenance/place</p>
  </td>
  <td>
  <p>crm:P7_took_place_at &gt; crm:E53_Place and
  frbr:F9_Place</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription</p>
  </td>
  <td>
  <p>crm:E34_Inscription</p>
  </td>
  <td rowspan="7">
  <p>Inscriptions are simply provenances whose text start
  with a single-quote mark, e.g. <i><span>'Dominus
  Johannes Blathe', incised on the binding. </span></i><span>All the same information is extracted from the TEI, but it
  is mapped differently to the ontology.</span></p>
  <p>&nbsp;</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription/@xml:id</p>
  </td>
  <td>
  <p>URIorUUID</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription/text</p>
  </td>
  <td>
  <p>crm:P3_has_note &gt; Literal</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription/date</p>
  </td>
  <td>
  <p>crm:P67_refers_to &gt; crm:E52_Time-Span</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription/org</p>
  </td>
  <td>
  <p>crm:P67_refers_to &gt; crm:E74_Group</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription/person</p>
  </td>
  <td>
  <p>crm:P67_refers_to &gt; crm:E21_Person and
  frbr:F10_Person</p>
  </td>
 </tr>
 <tr>
  <td>
  <p>inscription/place</p>
  </td>
  <td>
  <p>crm:P67_refers_to &gt; crm:E53_Place and frbr:F9_Place</p>
  </td>
 </tr>
</table>

# Identifiers

**TODO: Add Halle's table here.**


# Endpoint

Upload data to the endpoint:

	java -cp /home/blazegraph/blazegraph-2.1.4.jar com.bigdata.rdf.store.DataLoader -defaultGraph https://medieval.bodleian.ox.ac.uk/ -namespace mmm /home/blazegraph/fastload.properties /home/thanasis/mmm/*.ttl

## SPARQL queries

* MSs produced between 1550 - 1600 (includes parts)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX frbr: <http://www.cidoc-crm.org/frbr/>

SELECT DISTINCT ?msl ?tse {
  ?ms crm:P108i_was_produced_by ?p . #MSs with production events
  ?ms rdfs:label ?msl . #get the MSs labels
  ?p crm:P4_has_time-span ?ts . #productions with period
  ?ts crm:P82a_begin_of_the_begin ?tsb . #begining of the period
  ?ts crm:P82b_end_of_the_end ?tse . #end of the period
  FILTER (xsd:dateTime(?tsb) > "1550-01-01T00:00:00"^^xsd:dateTime) .
  FILTER (xsd:dateTime(?tse) < "1600-01-01T00:00:00"^^xsd:dateTime) .
} LIMIT 1000
```

* MSs produced in a specific continent, based on geocoordinates, nearby places and country/continent relationships.
*Still not working*

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX frbr: <http://www.cidoc-crm.org/frbr/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX bd: <http://www.bigdata.com/rdf#>

SELECT ?ms ?msplace ?geocoors ?continent {
  ?ms crm:P108i_was_produced_by ?production .
  ?production crm:P7_took_place_at ?msplace .
  ?production crm:P4_has_time-span ?ts . #productions with period
  ?ts crm:P82a_begin_of_the_begin ?tsb . #begining of the period
  ?ts crm:P82b_end_of_the_end ?tse . #end of the period
  FILTER (xsd:dateTime(?tsb) > "1550-01-01T00:00:00"^^xsd:dateTime) .
  FILTER (xsd:dateTime(?tse) < "1600-01-01T00:00:00"^^xsd:dateTime) .
  ?msplace crm:P89i_contains ?mscentroidplace .
  ?mscentroidplace crm:P168_place_is_defined_by ?geocoorsraw .
  BIND (STRDT(CONCAT('Point(',STRBEFORE(STRAFTER(?geocoorsraw,","),")")," ",SUBSTR(STRBEFORE(?geocoorsraw,","),3),")"), geo:wktLiteral) AS ?geocoors) .
  {
    SELECT DISTINCT ?geocoors ?place ?placeLabel ?countryLabel ?continent ?continentLabel WHERE {
      
      SERVICE <https://query.wikidata.org/sparql> {
        SERVICE wikibase:around {
          ?place wdt:P625 ?location .
          bd:serviceParam wikibase:center ?geocoors .
          bd:serviceParam wikibase:radius "100" . # within 100 kilometres
        } .
        ?place wdt:P17 ?country.
        ?country wdt:P30 ?continent
        SERVICE wikibase:label {
          bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" .
        }
      }
    }
  }
} LIMIT 100
```

* Same as the above only with the TGN geoservice (this works)

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX frbr: <http://www.cidoc-crm.org/frbr/>
prefix omgeo: <http://www.ontotext.com/owlim/geo#>
prefix xsd: <http://www.w3.org/2001/XMLSchema#>
prefix wgs: <http://www.w3.org/2003/01/geo/wgs84_pos#>
prefix gvp: <http://vocab.getty.edu/ontology#>
prefix xl: <http://www.w3.org/2008/05/skos-xl#>

SELECT DISTINCT ?ms ?geocoorsraw ?lat ?long ?continent ?continentTerm {
  ?ms crm:P108i_was_produced_by ?production . #MS with a production
  ?production crm:P4_has_time-span ?ts . #productions with period
  ?ts crm:P82a_begin_of_the_begin ?tsb . #begining of the period
  ?ts crm:P82b_end_of_the_end ?tse . #end of the period
  FILTER (xsd:dateTime(?tsb) > "1550-01-01T00:00:00"^^xsd:dateTime) .
  FILTER (xsd:dateTime(?tse) < "1600-01-01T00:00:00"^^xsd:dateTime) .
  ?production crm:P7_took_place_at ?msplace . #production at a place
  ?msplace crm:P89i_contains ?mscentroidplace . #place contains centroid
  ?mscentroidplace crm:P168_place_is_defined_by ?geocoorsraw . #geodata needs to be split
  BIND (STRDT(STRAFTER(STRBEFORE(?geocoorsraw,","),"("), xsd:decimal) AS ?lat) .
  BIND (STRDT(STRAFTER(STRBEFORE(?geocoorsraw,")"),","), xsd:decimal) AS ?long) .
  SERVICE <http://vocab.getty.edu/sparql> { #go to the Getty endpoint
    ?place wgs:lat ?lat ; #use the lat and long
           wgs:long ?long .
    ?nearbyplace omgeo:nearby(?lat ?long "4mi" ) . #find places around this lat lon
    ?nearbyplaceconcept foaf:focus ?nearbyplace ; #find the name of the places
                        gvp:broaderPartitive+ ?continent . #find all the parent terms
    ?continent gvp:placeTypePreferred <http://vocab.getty.edu/aat/300128176> . #only continents
    ?continent xl:prefLabel ?continentLabel . #get label
    ?continentLabel gvp:term ?continentTerm . #get value of label
    FILTER ( lang(?continentTerm) = "en" ) #only the English
  }
} LIMIT 100
```

* Find the continent that a TGN place belongs to (solely run on the Getty endpoint)

```sparql
SELECT ?s ?slt ?o ?olt {
  ?s gvp:broaderPartitive+ ?o . #place ?s has multiple partitive broader parents
  ?s gvp:prefLabelGVP ?sl . #label for place ?s
  ?sl gvp:term ?slt . #value of label of ?s
  ?o gvp:placeTypePreferred <http://vocab.getty.edu/aat/300128176> . #?o needs to be a continent
  ?o gvp:prefLabelGVP ?ol . #label for continent ?o
  ?ol gvp:term ?olt . #value for label of ?o
  ?s skos:inScheme <http://vocab.getty.edu/tgn/> #get ?s from the TGN thesaurus
} LIMIT 100
```

* People (and places their birth) who were involved in provenance events after 1598

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX frbr: <http://www.cidoc-crm.org/frbr/>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>

SELECT DISTINCT ?plabel ?tsb ?placeLabel WHERE {
  ?e crm:P11_had_participant ?p . #provenance events with participants
  ?p a crm:E21_Person . #participants who are persons as opposed to groups
  { #get a label for the person
    SELECT ?p (MIN(?l) AS ?plabel) { #magic by Graham
      ?p rdfs:label ?l
    } GROUP BY ?p
  } .
  ?p owl:sameAs ?er . #get only the reconciled persons
  ?e crm:P4_has_time-span ?ts . #provenance events at a specific period
  ?ts crm:P82a_begin_of_the_begin ?tsb . #period starting
  FILTER (xsd:dateTime(?tsb) > "1598-12-31T23:59:59"^^xsd:dateTime) . #at the end of 1598
  SERVICE <https://query.wikidata.org/sparql> { #go to wikidata
    SELECT ?er ?erLabel ?place ?placeLabel WHERE { #return the label
      SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". } #find reconciled label
      ?er wdt:P19 ?place. #find the place of birth of the reconciled person
    }
  }
} LIMIT 1000
```

* People (and places of birth) who were born between 1598-1698 and were invovled in provenance events

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX frbr: <http://www.cidoc-crm.org/frbr/>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>


SELECT DISTINCT ?plabel ?betsb ?placeLabel WHERE {
  ?e crm:P11_had_participant ?p . #provenance event with participant
  ?p a crm:E21_Person . #participants who are persons not groups
    { #get a label for the person
    SELECT ?p (MIN(?l) AS ?plabel) { #magic by Graham
      ?p rdfs:label ?l
    } GROUP BY ?p
  } .
  ?p crm:P98i_was_born ?be . #participants birth event
  ?be crm:P4_has_time-span ?bets . #period of birth
  ?bets crm:P82a_begin_of_the_begin ?betsb . #begin of the period
  ?bets crm:P82b_end_of_the_end ?betse . #end of the period
  ?p owl:sameAs ?er . #only reconciled persons
  FILTER (xsd:dateTime(?betsb) > "1598-12-31T23:59:59"^^xsd:dateTime) . #persons born after 1598
  FILTER (xsd:dateTime(?betse) < "1698-12-31T23:59:59"^^xsd:dateTime) . #person born before 1698
  SERVICE <https://query.wikidata.org/sparql> { #go to wikidata
    SELECT ?er ?erLabel ?place ?placeLabel WHERE {
      SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". } #fetch label
      ?er wdt:P19 ?place. #places of birth of reconciled persons
    }
  }
} LIMIT 1000
```

* Production events which happened in a place whose name starts from "Eng" and which produced items which were once owned by an organisation.

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>

SELECT DISTINCT ?e ?pl ?org ?orgl WHERE {
  ?e crm:P7_took_place_at ?p .
  ?pmmt crm:P108i_was_produced_by ?e .
  ?pmmt crm:P51_has_former_or_current_owner ?org .
  ?org a crm:E74_Group .
  {
    SELECT ?org ?orgl {
      ?org rdfs:label ?orgl .
    } LIMIT 1
  }
  
  ?p rdfs:label ?pl .
  FILTER (regex(?pl, '^Eng')) .
  
} LIMIT 1000
```

* Provenance events between a group and a person who was not born in London

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>

SELECT DISTINCT ?e ?grl ?pl ?ool ?grerl WHERE {
  SERVICE <> {
    ?e crm:P11_had_participant ?gr .
    ?gr a crm:E74_Group .
    ?e crm:P11_had_participant ?p .
    ?p a crm:E21_Person .
    ?gr rdfs:label ?grl .
    ?p rdfs:label ?pl .
    ?gr owl:sameAs ?grer .
    ?p owl:sameAs ?per .
  }
  SERVICE <https://query.wikidata.org/sparql> {
    ?per wdt:P19 ?oo .
    ?oo rdfs:label ?ool .
    filter(langMatches(lang(?ool),"EN"))
  }
  SERVICE <https://query.wikidata.org/sparql> {
    ?grer wdt:P31 <https://www.wikidata.org/wiki/Q44613> .
    ?grer rdfs:label ?grerl .
    filter(langMatches(lang(?grerl),"EN"))
  }  
} LIMIT 1000
```

Organisations are reconcilied with wikidata and we can look for instances (P31) of (and subclasses (P279) of) monastery (Q44613)

* Provenance events with both organisation and person

```sparql
PREFIX crm: <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>

SELECT DISTINCT ?e WHERE {
  SERVICE <> {
    ?e crm:P11_had_participant ?gr .
    ?gr a crm:E74_Group .
    ?e crm:P11_had_participant ?p .
    ?p a crm:E21_Person .
    ?gr rdfs:label ?grl .
    ?p rdfs:label ?pl .
  }
} LIMIT 1000
```
brings 92 results. Double-checked with XPath `//provenance[./org and ./person]` with the same number of records. Reconciled results with wikidata filter records to only 6, one of which has a place of birth in wikidata.

# TODO

* FRBR Nomen may be a useful class for this mapping. It is worth checking where it could be used.

* The transformation at its current state assumes that the records are facts. It would be useful to consider a mapping using the CRMinf to model propositions and deductions instead.
