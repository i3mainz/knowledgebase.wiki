# Genutzte Ontologie

Die RDF Modellierung basiert auf der [euroCRIS](http://eurocris.org) (Euro Current Research Information Systems) CERIF (Common European Research Information Format Ontology) Ontologie.

CERIF baut sich aus folgenden Ontologien zusammen:

![](http://eurocris.org/ontologies/cerif/1.3/context.png)

Quelle: http://eurocris.org/ontologies/cerif/1.3/context.png

CERIF nutzt grob folgende Strukturen:

![](http://eurocris.org/ontologies/cerif/1.3/cerifOntology0-2.png)

Quelle: http://eurocris.org/ontologies/cerif/1.3/cerifOntology0-2.png

euroCRIS is a not-for-profit association with offices in The Hague, The Netherlands, that brings together experts on research information in general and research information systems (CRIS) in particular. The organisation has 200+ members, mainly coming from Europe, but also from some countries outside of Europe. The main activities of euroCRIS are:
* The development and curation of the international standard data model for research information called CERIF: the Common European Research Information Format. 
* The promotion of cooperation and exchange of expertise between stakeholders in the research information domain, more notably by getting into Strategic Partnership with other international organisations active in the research information domain and by organising International Conferences (biennial) and Membership Meetings (biannual).
(Quelle: http://eurocris.org/what-eurocris)

**Weiterführende Links**

* http://eurocris.org
* http://eurocris.org/what-eurocris
* http://eurocris.org/cerif/main-features-cerif
* http://eurocris.org/ontology
* http://eurocris.org/ontologies/cerif/1.3/
* http://eurocris.org/ontologies/semcerif/1.3/

# Mapping der Beispielattribute zu CERIF

Ein mögliches Mapping könnte wie folgt aussehen:

![](https://raw.githubusercontent.com/i3mainz/knowledgebase/master/img/knowledgebaseOntologie_CERIF.png)

## Prefixes

* @prefix cerif: <http://eurocris.org/ontologies/cerif/1.3#>
* @prefix dc: <http://purl.org/dc/elements/1.1/>
* @prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
* @prefix semcerif: <http://www.eurocris.org/ontologies/semcerif/1.3/#>

## Attribute

* Projektname: `cerif:name`
* ID: `cerif:internalIdentifier`
* Akronym: `cerif:akronym`
* Website: `cerif:uri`
* Projektbeschreibung: `cerif:abstract`
* Start[Jahr]: `cerif:startDate`
* Ende[Jahr]: `cerif:endDate`
* geogr. Raum: `dc:coverage`
* Lat[Koordinate]: `geo:lat`
* Lon[Koordinate]: `geo:lon`
* Lizenz: `dc:rights`
* Datentyp: `dc:format`
* Disziplin: `dc:subject`
* Epoche: `dc:date`
* Projektleitung: `cerif:linksToPersion a cerif:Persion cerif:linksToEntity a cerif:Relationship cerif:role a semcerif:Head.`
* Mitwirkende: `cerif:linksToPersion a cerif:Persion cerif:linksToEntity a cerif:Relationship cerif:role a semcerif:Head.`
* Fördersumme[Euro]: `cerif:linksToFunding a cerif:Funding cerif:funding.`
* Förderer: `cerif:linksToFunding a cerif:Funding cerif:name.`
* Institut: `cerif:linksToOrganisationUnit a cerif:OrganisationUnit cerif:linksToEntity a cerif:Relationship cerif:role a semcerif:Organisation.`
* Projektpartner: `cerif:linksToOrganisationUnit a cerif:OrganisationUnit cerif:linksToEntity a cerif:Relationship cerif:role a semcerif:Partner.`

## Beispiel-RDF

![](https://raw.githubusercontent.com/i3mainz/knowledgebase/master/img/rdfexample2.png)

# Implementiertes Mapping der Beispielattribute zu CERIF

Das Mapping aller Attribute ist als komplex anzusehen. Für den Prototypen wurde die Ontologie daher vereinfacht und mit Attributen aus dem fixtiven Namespace cerifX ergänzt, sodass komplexere Modellierungen wie Personen, Organisationen und Förderer mit einem String abgebildet werden können.

Ein mögliches Mapping könnte wie folgt aussehen:

![](https://raw.githubusercontent.com/i3mainz/knowledgebase/master/img/knowledgebaseOntologie.png)

## Prefixes

* @prefix cerif: <http://eurocris.org/ontologies/cerif/1.3#>
* @prefix dc: <http://purl.org/dc/elements/1.1/>
* @prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#>
* @prefix cerifX: <http://eurocris.org/ontologies/cerifX/1.3#>
* @prefix semcerif: <http://www.eurocris.org/ontologies/semcerif/1.3/#>

## Attribute

* Projektname: `cerif:name`
* ID: `cerif:internalIdentifier`
* Akronym: `cerif:akronym`
* Website: `cerif:uri`
* Projektbeschreibung: `cerif:abstract`
* Start[Jahr]: `cerif:startDate`
* Ende[Jahr]: `cerif:endDate`
* geogr. Raum: `dc:coverage`
* Lat[Koordinate]: `geo:lat`
* Lon[Koordinate]: `geo:lon`
* Lizenz: `dc:rights`
* Datentyp: `dc:format`
* Disziplin: `dc:subject`
* Epoche: `dc:date`
* Projektleitung: `cerifX:head`
* Mitwirkende: `cerifX:staff`
* Fördersumme[Euro]: `cerif:funding`
* Förderer: `cerifX:sponsor`
* Institut: `cerifX:organisation`
* Projektpartner: `cerifX:partner`

## Beispiel-RDF

![](https://raw.githubusercontent.com/i3mainz/knowledgebase/master/img/rdfexample.PNG)

# Weitere Ideen

* FRAPO (basierend auf CERIF)
  * https://semanticpublishing.wordpress.com/2013/06/27/frapo/
  * http://purl.org/cerif/frapo/
  * http://purl.org/spar/pro/
* VIVO
  * http://www.vivoweb.org/
  * http://lov.okfn.org/dataset/lov/vocabs/vivo
  * https://wiki.duraspace.org/display/VIVO/VIVO-ISF+Ontology
  * http://vivoweb.org/sites/vivoweb.org/files/vivo-isf-public-1.6.owl