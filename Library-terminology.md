## Library terminology

### Bibliotek.dk
Bibliotek.dk is a portal for all Danish libraries: public libraries, specialized libraries and academic libraries.
You can order most materials for pickup at your local library - some materials are online and gives you direct access to them. In some cases, you must be logged in and have chosen your library and saved your borrower data.

(Source: [Bibliotek.dk](https://bibliotek.dk/eng) )

<!---
bibliotek.dk is the citizens’ portal to all the materials in Danish libraries. All borrowable materials can be requested electronically for collection at a person’s local library. The service is free to citizens. bibliotek.dk contains around 11 million items and is updated daily. It is operated and developed by DBC.
Source: http://www.dbc.dk/english/national-tasks-ny
--->

### DDB CMS
DDB CMS is the danish libraries common website platform, maintained and developed by DDB in collaboration with libraries

### Danbib
<!---
Danbib is a union catalogue database that contains bibliographic records with localization from Danish public libraries (all material types), Danish research libraries (preferably monographs and periodicals), Danish National Bibliography (Danish book inventory, Danish Music Catalog, Danish Periodic Record, Danish Music Recordings, Danish Article Index, Danish Review Index etc.) as well as records from the Library of Congress and the International ISSN Network.

The database is produced for [Local Government Denmark](#kl--local-government-denmark) and the [Ministry of Culture](#ministry-of-culture-denmark) by [DBC](#dbc--danish-library-center)

(Source: [Wikipedia](https://da.wikipedia.org/wiki/DanMARC2) )
--->

DanBib is the joint bibliographic superstructure system for the entire Danish library service.

DanBib contains a shared bibliographic database of the National Bibliography and the holdings of all Danish libraries. The DanBib base contains around 28.5 million items and is updated daily.

DanBib is both the joint national catalogue and the libraries’ digital infrastructure. The system also includes joint functions for inter-library loans, the reuse of bibliographic data, verification and redirection to relevant foreign databases.
The use of shared technical and bibliographic standards binds DanBib and libraries’ local systems together.

DanBib is made available as a basic service that can be supplemented with a number of other databases and services. It is operated and developed by [DBC](#DBC).

(Source: [DBC](http://www.dbc.dk/english/national-tasks-ny) )

### danMARC2
danMARC2 is the official Danish format for cataloging bibliographic data for library systems. It was developed in agreement between public libraries, research libraries and the National Biography and adopted in December 1996. It is a variant of the international format MARC, but danMARC2 contains inter alia special fields regarding library tax and Danish nouns that make the format incompatible with MARC.

(Source: [Wikipedia](https://da.wikipedia.org/wiki/DanMARC2) )

### Data well
(Danish: Databrønden) Data repository for bibliographic meta data in danish libraries maintained by [DBC](#dbc)

### DBC
[DBC](http://www.dbc.dk/english) (English: Danish Library Center) is a public company, owned by [Local Government Denmark](#kl--local-government-denmark) and and the [Ministry of Culture](#ministry-of-culture-denmark). 
DBC’s main task is to develop and maintain the bibliographic and IT infrastructure in the Danish libraries on the national level:

* By taking care of registration of books, music, AV materials, Internet documents, articles and reviews in newspapers and magazines in the National Bibliography.
* By developing and maintaining DanBib, the union catalogue of the Danish libraries and the infrastructure for the interlibrary loan. It comprises the national bibliography and the holdings of the libraries.
* By developing and maintaining bibliotek.dk, which is the citizen’s access to all Danish publications and to the holdings of the Danish libraries.
* DBC can with these solutions support the goal of the libraries: “to encourage enlightenment, education and cultural activities”. DBC’s solutions can comply with the needs of the knowledge society for comprehensive quality information of current interest, thereby contributing to innovation in the society.
(Source: [DBC](http://www.dbc.dk/english) )

### ISIL
Libraries and branches are identified by a unique [ISIL](https://english.slks.dk/libraries/library-standards/isil/)-number. This ID is the only unique ID to reference a library or a branch. 
ISIL is an international standard. ID for danish libraries are requested from [Danish Agency for Culture and Palaces](https://english.slks.dk/libraries/). 
Please refer to the [documentation](https://slks.dk/biblioteker/biblioteksstandarder/biblioteksnumre/) (in danish only)

> **NOTE!** 
> <br>
> _NO_ other ID's (local or branch defined) are allowed!
> <br>
> The use of other ID's can break the structure in the databases and corrupt the interlibrary loan system.

Danish ISIL-numbers uses a "DK-" prefix followed by 6 digits. First digit is a type indicator:

| Indicator | Type | Scope |
| --- | --- | --- |
| 9 | Nordic libraries | National |
| 8 | Educational or research libraries | ISIL |
| 7 | Public libraries *1 | ISIL |
| 6 | Educational learning centers (i.e. School libraries) | ISIL |
| 5 | Private libraries (Corporate or [Gymnasium](https://en.wikipedia.org/wiki/Gymnasium_(school)) ) | National |
<!--
| 4 | For internal use (DBC) | National |
| 3 | Not used |  |
| 2 | For internal use (DBC) | National |
| 1 | Hidden or deleted libraries | National |
--->

<!---
Høgskolen i Telemark (911069)
Biblioteket
N-3800 BØ i Telemark
Telefon: +4735952548
Email: bibbo@hit.no

BibHit (150003)
c/o Karen Williams 
Silkeborg Bibliotek 
Hostrupsgade 41 A
8600 Silkeborg
Telefon: 87 22 19 91

329 Ringsted
Biblioteksnummer Betjeningssted
280341 Byskovskolen

Oticon A/S. Biblioteket (500069)
Kongevejen 243
3070 Snekkersten
Telefon: 42223522

--->


For public libraries the type is followed by a three digit municipality number (ref!) and a two digit branch code. Main libraries is always indicated by branch code "00" and the type option "H" in /libraries (ref!).

Example:

| ISIL      | Name |
| ---       | --- |
| DK-820040 | The Royal Library, Roskilde University Library 	| 
| DK-726500 | Roskilde Bibliotek 	| 
| DK-625503 | Margretheskolen, Roskilde | 

These ISIL numbers will expand to:

| ISIL | Country code 	| Type 			| Municipality	| Branch |
| --- 		| --- 			| --- 		| --- 			| --- 		|
| DK&#8209;820040 | DK&#8209;&nbsp;(Denmark)	| 8&nbsp;(Research&nbsp;library)	| 2004&nbsp;(The&nbsp;Royal&nbsp;Library)	| 0&nbsp;(Roskilde&nbsp;University&nbsp;Library) |
| DK&#8209;726500 | DK&#8209;&nbsp;(Denmark)	| 7&nbsp;(public&nbsp;library)	| 265&nbsp;(Roskilde) 	| 00&nbsp;(Main&nbsp;library) |
| DK&#8209;625503 | DK&#8209;&nbsp;(Denmark)	| 6&nbsp;(School)		| 255&nbsp;(now&nbsp;Roskilde) 	| 00&nbsp;(Main&nbsp;library) |

### KL / Local Government Denmark 
Kommunernes Landsforening 
http://www.kl.dk/English/

### MARC

Refer to: [danMARC2](#danmarc2)

### Ministry of Culture (Denmark)
The [Ministry of Culture Denmark](http://kum.dk/english) (Danish: Kulturministeriet) is a ministry of the Danish Government, with responsibility for culture, sport and media.

### PID
abbreviation of "Persistent IDentifier". 
The intention to give digital objects a unique and permanent ID, which makes it possible to refer uniquely to the object. The PID concept also contains mechanisms that ensure that the object can always be found independently of changes in the object's location and organizational ownership.
PID in the Data Well is combined of three elements: Library ID, collection and FAUST number (**ID**-_collection_:_**FAUST**_).

| PID | Description |
| --- | --- |
| **870970**-_basis_:_**45578097**_ | Record from the Danish National Bibliography ("basis") produced by DBC ("870970") |
| **726500**-_katalog_:_**110221959**_ | Local catalogue record ("katalog") from Roskilde Libraries ("726500") |

A local variant may have the same ID number as a basic entry. This variant will normally only be exposed the that specific library - default is the "basis" record.

There are three types of records:

| Type | Content | Level |
| --- | --- | --- |
| Community record <br>(Fællesskabspost)| General meta record shared with all libraries. | Full cataloguing. |
| Add-on record <br>(Påhængspost)| Local additions to a community record. | Partial cataloguing of local data |
| Local record <br>(Lokalpost)| Meta record for a strictly local cataloguing - not to be shared with other libraries | Full cataloguing |






### RDA
[Resource Description and Access (RDA)](https://en.wikipedia.org/wiki/Resource_Description_and_Access) is a standard for descriptive cataloguing initially released in June 2010,[1] providing instructions and guidelines on formulating bibliographic data. Intended for use by libraries and other cultural organizations such as museums and archives, RDA is the successor to Anglo-American Cataloguing Rules, Second Edition (AACR2).
(Source: [Wikipedia](https://en.wikipedia.org/wiki/Resource_Description_and_Access))
