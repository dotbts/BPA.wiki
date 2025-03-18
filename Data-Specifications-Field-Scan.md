# About
The following is a survey of data specifications and related projects that are likely of relevance to the National Collaboration on Bicycle, Pedestrian and Accessibility Infrastructure Data (NC-BPAID).

By understanding the broad landscape of data initiatives related to the bicycle, pedestrian, and accessibility data space, we can work together to improve data standardization and support a range of use cases, including asset management, routing, safety, network analysis, AI and automation, and more.

Mapping out these existing efforts can help us understand:
1. Which efforts are most similar to ours?
1. Where do we need to design for interoperability and interchangeability?
1. What efforts have scale we can build on? Where are our target users already gathering, and what specifications are they already using?

This document highlights the most widely adopted, similar, and overlapping initiatives in depth. It continues with a more extensive list of related specifications.

The insights gained from this survey will inform future initiatives and support the overall goal of advancing bicycle, pedestrian, and accessibility infrastructure data.

# Specifications with Overlapping Scope
The following specifications and projects have the most overlapping scope with the vision of NC-BPAID. No scope has 100% overlap. Most only handle select aspects of bike, pedestrian, and accessibility data. Many lack granularity. Adoption varies.

These specifications may provide inspiration to NC-BPAID, and are good candidates for crosswalks and other approaches to enable easy exchange of data between formats.

## GMNS (General Modeling Network Specification)
<html>
<body>
<table>
  <tr>
    <th>Project website</th>
    <td><a href="https://zephyr-data-specs.github.io/GMNS/">zephyr-data-specs.github.io/GMNS/</a></td>
  </tr>
  <tr>
    <th>Project community</th>
    <td><a href="https://github.com/zephyr-data-specs/GMNS/">github.com/zephyr-data-specs/GMNS/</a></td>
  </tr>
  <tr>
    <th>Founded</th>
    <td>2020</td>
  </tr>
  <tr>
    <th>Adoption status</th>
    <td>The General Modeling Network Specification (GMNS) has seen limited adoption, primarily in an academic and open-source setting. Users include the Arizona State University transportation program and the Volpe Resilience and Disaster Recovery Tool Suite. A GMNS importer has been developed for the AequilibraE open-source travel modeling suite of tools. Volpe has <a href="https://github.com/zephyr-data-specs/GMNS/tree/main/examples/Cambridge_Multimodal_Network">demonstrated bicycle / pedestrian access-to-destination capabilities</a> in a small network derived from OpenStreetMap.</td>
  </tr>
  <tr>
    <th>Standards recognition</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Function</th>
    <td>Facilitate multi-resolution and multi-modal data exchange among projects and agencies, to avoid developing networks from scratch with every new project. It is an extensible specification aimed at describing the entire transportation space, including physical elements, traffic controls and time varying policy elements.</td>
  </tr>
  <tr>
    <th>Transportation scope</th>
    <td><p>GMNS includes representations of the physical transportation space (e.g., links, lanes, intersections, sidewalks, points of interest along a link), traffic controls (including signals) and time-varying policy elements (e.g., part-time lanes, restrictions on link or lane usage).</p>

<p>It covers bicycle and pedestrian data at varying degrees of detail depending on data availability. Bicycle and pedestrian facilities may either be modeled as attributes of a road link or as their own links. Extensions would be needed to cover accessibility in detail.</p>
</td>
  </tr>
  <tr>
    <th>Openness</th>
    <td>The specification is publicly available. Project is under the auspices of the <a href="https://zephyrtransport.org/">Zephyr Foundation</a>, a non-profit whose mission is to advance “rigorous transportation and land use decision-making for the public good by advocating for and supporting improved travel analysis, and facilitating its implementation.” The Volpe Center provides day-to-day support under a project sponsored by the FHWA Office of Planning.</td>
  </tr>
  <tr>
    <th>Data representation</th>
    <td>Graph, with linear referencing elements within links to locate points of interest (e.g., pocket lanes, bus stops).</td>
  </tr>
  <tr>
    <th>Scale (data coverage or users)</th>
    <td>Unclear; projects in Arizona and San Francisco area may be mapping locally.</td>
  </tr>
</table>
</body>
</html>

2024 updates:
* GMNS is a reference specification in the  upcoming version 2 of the [Applications of Enterprise GIS for Transportation (AEGIST) Guidebook | FHWA](https://highways.dot.gov/safety/data-analysis-tools/rsdp/rsdp-tools/applications-enterprise-gis-transportation-aegist), targeting State DOTs.

Arizona State University and the Metropolitan Transportation Commission (San Francisco area MPO) received a large National Science Foundation grant, under NSF’s Pathways to Open-Source Ecosystems (POSE) program, to enhance GMNS and promote its adoption. Planned activities include pedestrian, bicycle and transit enhancements as well as integrating GMNS with Network Wrangler, a version control tool for managing project-related updates to travel networks.

## IMDF (Indoor Mapping Data Format)
<html>
<body>
<table>
  <tr>
    <th>Project website</th>
    <td><a href="https://register.apple.com/resources/imdf/">register.apple.com/resources/imdf/</a></td>
  </tr>
  <tr>
    <th>Project community</th>
    <td>No central platform.</td>
  </tr>
  <tr>
    <th>Founded</th>
    <td>2019</td>
  </tr>
  <tr>
    <th>Adoption status</th>
    <td>Several big tech consumer apps, likely hundreds of data producers.
<li>Data consumers: <a href="https://static.au-uw2-prd.autodesk.com/Additional_Class_Materials_BLD322245_Peter_Costanzo.pdf">Apple Maps</a>, <a href="https://support.google.com/mapcontentpartners/answer/144284?hl=en#zippy=%2Cbicycle-facilities%2Cbicycle-facility-definitions%2Cindoor-mapping-data-format-imdf">Google Maps</a>, <a href="https://learn.microsoft.com/en-us/microsoft-365/places/setting-up-maps-in-places">Microsoft Places</a>.
<li>Data producers: various large indoor venues across North America and Europe. Consumers are likely also producing data for their own use. NYC DoITT is a user.
<li>Data tools: <a href="https://www.esri.com/arcgis-blog/products/arcgis-indoors/indoor-gis/1948632-2/">Esri ArcGIS Indoor</a>, GoodMaps, several others (list compiled by Apple).
<li>Publicly available repository of data: none known.</td>
  </tr>
  <tr>
    <th>Standards recognition</th>
    <td>Open Geospatial Consortium recognized IDMF 1.0.0 as a Community Standard from 2021-02.</td>
  </tr>
  <tr>
    <th>Function</th>
    <td>Indoor mapping. Primarily used to create accurate, geo-referenced digital maps of indoor spaces. It’s often adopted for use in buildings like airports, malls, stadiums, arenas, and other complex indoor environments.</td>
  </tr>
  <tr>
    <th>Transportation scope</th>
    <td>Pedestrian and accessibility.
</td>
  </tr>
  <tr>
    <th>Openness</th>
    <td><p>No open governance. Some open use allowed.</p>
<p>Project under custom <a href="https://register.apple.com/resources/imdf/">free use terms</a>.
<p>Most data appears to be licensed proprietarily.</p></td>
  </tr>
  <tr>
    <th>Data representation</th>
    <td>Linear (GeoJSON) w/ Graph-like relationships between spaces (e.g. various stories of a building). Output is a .zip folder of GeoJSON files.</td>
  </tr>
  <tr>
    <th>Scale (data coverage or users)</th>
    <td>Large venues, e.g. stadiums, museums, airports, malls, etc. 
NYC Dept. of Technology.
</td>
  </tr>
</table>
</body>
</html>

2024 updates:
* Spec is stable (still in version 1.0.0). No changes, nor public conversations about changes.
* Adoption rapidly expanding to additional data consuming applications including [Microsoft Places](https://blog.mapspeople.com/maps-in-microsoft-places#:~:text=Not%20exactly.,on%20only%204%20file%20types).

## OpenSidewalks
<html>
<body>
<table>
  <tr>
    <th>Project website</th>
    <td><a href="https://tcat.cs.washington.edu/opensidewalks/">https://tcat.cs.washington.edu/opensidewalks/</a></td>
  </tr>
  <tr>
    <th>Project community</th>
    <td><a href="https://github.com/OpenSidewalks">github.com/OpenSidewalks</a></td>
  </tr>
  <tr>
    <th>Founded</th>
    <td>2016</td>
  </tr>
  <tr>
    <th>Adoption status</th>
    <td>The <a href="https://www.accessmap.app/">AccessMap</a> app is the initial primary data consumer. The <a href="https://github.com/OpenSidewalks/opensidewalks-data/tree/main/cities">public repository of data</a> on the project Github appears outdated. There are no other known public repositories. The AccessMap app has coverage of areas of cities in California, DC, Maryland, North Carolina, Oregon, Ohio,  Washington, Brazil, Chile, and Ecuador: all may be using OpenSidewalks.</td>
  </tr>
  <tr>
    <th>Standards recognition</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Function</th>
    <td>Internationally distributed pedestrian/bike transport graph layer, including infrastructure data for accessibility, safety, and pedestrian preferences. Includes extended attributes for advanced accessibility and route planning features. Builds on OSM's tagging schema and community mapper model.</td>
  </tr>
  <tr>
    <th>Transportation scope</th>
    <td>Bicycle, pedestrian, and accessibility data covered in detail.
</td>
  </tr>
  <tr>
    <th>Openness</th>
    <td>Project owned and governed by the University of Washington; feedback is solicited on tools and schema.</td>
  </tr>
  <tr>
    <th>Data representation</th>
    <td>Graph</td>
  </tr>
  <tr>
    <th>Scale (data coverage or users)</th>
    <td>Based on Open Street Maps, with enhanced data. 
</td>
  </tr>
</table>
</body>
</html>

## OSM (OpenStreetMap)
<html>
<body>
<table>
  <tr>
    <th>Project website</th>
    <td><a href="https://www.openstreetmap.org/about">openstreetmap.org/about</a></td>
  </tr>
  <tr>
    <th>Project community</th>
    <td><p>Communities are organized <a href="https://www.openstreetmap.org/communities">decentrally</a>.<p>
<p><a href="https://openstreetmap.us">U.S. Community</a>.</p></td>
  </tr>
  <tr>
    <th>Founded</th>
    <td>2004</td>
  </tr>
  <tr>
    <th>Adoption status</th>
    <td><p>Global crowdsourced coverage on openstreetmap.org and consumer apps including Apple, Baidu, and VK.
</p>

<p>Data consumers: openstreetmap.org front end, <a href="https://wiki.openstreetmap.org/wiki/List_of_OSM-based_services">OSM's list</a>, and consumer apps as well as embedded third party services including Apple Maps (e.g. Booking.com), Mapbox (e.g. Uber, Strava), Baidu, VK.
</p>

<p>Data producers: OSM is generally crowd-sourced. Contributors have built global coverage quality of pedestrian, accessibility, and bicycle with wide variations in level of detail.</p></td>
  </tr>
  <tr>
    <th>Standards recognition</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Function</th>
    <td>Crowd-source a free, editable map of the world, widely used for various applications, including routing, research, and geographic analysis.</td>
  </tr>
  <tr>
    <th>Transportation scope</th>
    <td>OSM covers bicycle, pedestrian, and accessibility aspects. The quality of each can vary by contributor, geography and other factors. See the Pedestrian Working Group note below. 
</td>
  </tr>
  <tr>
    <th>Openness</th>
    <td>Open and independently hosted by the OpenStreetMap foundation. Many sensitive government and commercial applications find the shareback requirements of the ODbL license too burdensome to be worth using OSM and have challenged the community’s limited interest in expanding to additional uses of OSM data leading to the creation of projects like Overture Maps and Open Sidewalks.</td>
  </tr>
  <tr>
    <th>Data representation</th>
    <td>Linear reference system.</td>
  </tr>
  <tr>
    <th>Scale (data coverage or users)</th>
    <td>Global, city to entire countries.
</td>
  </tr>
</table>
</body>
</html>

OSM-related projects:
* [OSM BNA Guide](https://docs.google.com/document/d/11q2PzR5r8BYafKYmJypqElxPC6ddYXRUPNFsv3jHw-A/edit?tab=t.0) (OpenStreetMap Editing Guide for the Bicycle Network Analysis). Guide published by PeopleForBikes in 2018 on editing OpenStreetMap data to support the Bicycle Network Analysis, used to evaluate connectivity and safety of bicycle infrastructure.
* [OSM US Pedestrian Working Group](https://openstreetmap.us/news/2024/02/pedestrian-working-group/). US working group focused on improving pedestrian data and standards in OpenStreetMap, with aims to enhance mapping accuracy for pedestrian infrastructure. This effort is refining OSM’s pedestrian data structures and will provide new guidance for OSM contributors. 
* Overture Maps (elsewhere in this section).
* OpenSidewalks (elsewhere in this section).

## Overture Maps
<html>
<body>
<table>
  <tr>
    <th>Project website</th>
    <td><a href="https://docs.overturemaps.org/guides/transportation/">overturemaps.org</a></td>
  </tr>
  <tr>
    <th>Project community</th>
    <td><a href="https://github.com/OvertureMaps">github.com/OvertureMaps</a></td>
  </tr>
  <tr>
    <th>Founded</th>
    <td>2023</td>
  </tr>
  <tr>
    <th>Adoption status</th>
    <td>Major consumer apps are both contributing data and consuming data including Meta, Tom Tom, Microsoft, Esri, and Amazon.</td>
  </tr>
  <tr>
    <th>Standards recognition</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Function</th>
    <td>Create interoperable, open spatial data that allows for the use of multiple data inventories and standards.</td>
  </tr>
  <tr>
    <th>Transportation scope</th>
    <td>Footway (sidewalk) data is widespread internationally. Cycleway data is limited.
</td>
  </tr>
  <tr>
    <th>Openness</th>
    <td>The project is open and independently managed via a Linux Foundation subsidiary. Data licensing has been thoughtful.</td>
  </tr>
  <tr>
    <th>Data representation</th>
    <td>Linear reference system.</td>
  </tr>
  <tr>
    <th>Scale (data coverage or users)</th>
    <td>Based on OSM (elsewhere in this section); draws on OSM but includes enhanced data in limited places.
</td>
  </tr>
</table>
</body>
</html>

2024 updates:
* Numerous data releases containing hundreds of millions of entities.

## Additional Specifications and Projects
These specifications have seen more limited adoption than those listed above. 
* [Shared-row](https://github.com/d-wasserman/shared-row). Data standard for shared road infrastructure with designated pedestrian/bicycle areas. Led by David Wasserman. Implementation unknown.
* [Schéma de données d'aménagements cyclables](https://schema.data.gouv.fr/etalab/schema-amenagements-cyclables/) and Schéma de données pour le stationnement cyclable. Community-driven standardization project led by France Transport Ministry for bike data. Successful standardization of data achieved in about 2 years. Open source project eager to be internationalized. Project [GitHub](https://github.com/etalab/amenagements-cyclables/blob/master/schema_amenagements_cyclables.json). [Geovelo](https://geovelo.app/en/) has built a popular bike routing app consuming this data. 
* [Statewide Trails Data Standard (Massachusetts)](https://mapc365.sharepoint.com/:w:/s/DigitalServices/Ef9sIFA3T_hLi_Tmaf2975cB6dUfTLtjuT3K4kcK8d7VLg?e=gKq2v6). Schema offering a way of describing trails and sharing trails data that is simple at its core and useful for general (i.e., statewide) purposes, while remaining flexible/extensible enough for more specialized/local use cases. Implementation unknown.

In addition, [NCHRP 07-31](https://apps.trb.org/cmsfeed/TRBNetProjectDisplay.asp?ProjectID=4946) State DOT and Tribal Use of Active Transportation Data: Practices, Sources, Needs, and Gaps is delving into active transportation infrastructure data. While not focused on developing specifications, it will likely surface useful information for development, adoption and data management. USD $800k in grant funding, under active development.

# Specifications that Could Be Interoperable
These specifications are potentially good candidates for interoperability. They cover other types of transportation infrastructure, and they contain elements that may also appear in the specifications developed by NC-BPAID. These specifications have been widely adopted and are consistently maintained.

* [CityGML.](https://www.ogc.org/publications/standard/citygml/) International specification for virtual 3D city models that covers a range of urban features. Managed by the Open Geospatial Forum and can be easily imported into ESRI / ArcGIS and Autodesk. Integrates with Building Information Modeling (BIM) and digital twins, covers indoor and outdoor spaces, and can be used for navigation and other applications.
* [Curb Data Specification (CDS)](https://www.openmobilityfoundation.org/about-cds/). Data specification for expressing “dynamic curb zones” to improve parking, especially for delivery vehicles and passenger loading. Pilot implementations in about a dozen US cities. 
* [General Bike Feed Specification (GBFS)](https://gbfs.org/). GBFS represents the availability of docked and free-floating bikeshare, scootershare, and carshare. Connects data from bikeshare systems to consumer journey planning apps. Very widespread adoption by major journey planners like Moovit, Transit (app), Citymapper, Google Maps. Datasets for hundreds of bikeshare systems around the world.
* [GTFS-Pathways](https://gtfs.org/documentation/schedule/examples/pathways/) (General Transit Feed Specification). GTFS is the data specification used to relay data from 10,000 public transit agencies globally (over 1,000 in the US) to provide public transportation information in hundreds of consumer apps from most major tech companies. GTFS-Pathways data is available for a subset of those agencies and describes the layout and accessibility of transit stations.
* [Mobility Data Specification (MDS](https://github.com/openmobilityfoundation/mobility-data-specification)). API standard for public right-of-way management. MDS is focused on managing mobility services such as dockless scooters, bicycles, mopeds, car share, delivery robots, and passenger services. In use by [several dozen cities and mobility operators](https://www.openmobilityfoundation.org/mds-users/#cities-using-mds).
* [National Bicycle Network.](https://data.transportation.gov/stories/s/National-Bicycle-Network/88zh-3rqb/) Managed by the Federal Highway Administration and is working to compile bicycle route geospatial data for the entire nation, based on data released by public agencies. Has a data template available for download that covers suggested formatting and attributes, and FHWA has historically offered assistance with data standardization.

# Specifications and Projects in Other Spaces
These specifications and projects are worth keeping on our radar. They operate in different spaces or geographies than NC-BPAID’s vision but may have useful elements or practices.

* [APDS](https://www.allianceforparkingdatastandards.org/) (Alliance for Parking Data Standards). ISO-recognized standard in international use for parking data.
* [Architecture Reference for Cooperative and Intelligent Transportation (ARC-IT](https://www.arc-it.net/)). ITS-focused reference architecture for planners and engineers.
* [CDS-M](https://github.com/CDSM-WG/CDS-M) (City Data Specification for Mobility). Standardised way to communicate data between transport operators and the government departments on whose infrastructure they operate.
* [CurbLR](https://curblr.org/). Data standard for describing curb regulations. Last active development was in 2020.
* [INSPIRE](https://knowledge-base.inspire.ec.europa.eu/data-specifications-technical-guidelines_en). European data standard covering a range of geographic data.
* [ISO GDF 5.1](https://www.iso.org/standard/72494.html). Standardizes geographic data formats for Intelligent Transport Systems, ensuring interoperability between automated driving systems, Cooperative ITS, and multi-modal transport.
* [SAE J2735 V2X](https://www.sae.org/standards/content/j2735_202007/) Communications Message Set Dictionary. This SAE standard specifies a message set, and its data frames and data elements, for use by applications that use vehicle-to-everything (V2X) communications systems.
* [Transmodel](https://transmodel-cen.eu/) including NeTEx, SIRI, DATEX II. European Union imposed standards for multimodal journey planning. Adoption in a handful of European countries. Includes information on transit station accessibility.