Thursday, January 18, 2024 @ 1-2pm ET (virtual)

[recording](https://www.youtube.com/watch?v=D6Sgyxjvzm4) | [slides](https://github.com/dotbts/BPA/blob/main/documents/meeting-slides/20240118_Follow_Up_Meeting.pdf)

### Facilitators
[Bureau of Transportation Statistics](https://www.bts.gov/)

* Derald Dudley, Transportation Theme Lead of the National Spatial Data Infrastructure
* Justyna Goworowska, Spatial Transportation Data Analyst
* Jay Davis, Presidential Innovation Fellow
* Grace Bowen, ORISE Fellow
* Cyrus Chimento, ORISE Fellow

### Agenda
1. Welcome
2. Situation assessment findings
3. Review draft collaboration framework
4. GitHub activity
5. Discussion: Develop ground rules for decision-making
6. Discussion: collaboration purpose and scope
7. Closing

### Notes

1. Welcome

2. Situation assessment findings (referencing output documents from the [situation assessment](https://github.com/dotbts/BPA/wiki/2023-12-01-Situation-Assessment-Meeting#meeting-outputs))
- The most difficult thing about collaborations is getting started 
- Indicators of successful collaborations 
    - System Context: is the context amenable to collaboration? 
        - Public resource/service condition 
            - There is a challenging public resource/service condition that one organization cannot solve alone (e.g., transportation networks that are not sufficiently mapped) 
            - Solving this challenging would have social benefits (e.g., on mobility, public health, environment, etc.) 
        - Policy and legal frameworks
            - [The Geospatial Data Act](https://www.fgdc.gov/gda), [OMB Circular A-16](https://www.fgdc.gov/policyandplanning/a-16), [EO 12906](https://www.fgdc.gov/policyandplanning/executive_order), and the [E-Government Act](https://www.archives.gov/about/laws/egov-act-section-207.html)) support geospatial data management and collaborating to improve geospatial data 
            - BTS has the legal authority to establish this collaboration 
        - Socioeconomic and cultural characteristics  
            - The public resource condition (e.g., inadequately mapped transportation networks) impacts different populations differently 
            - These impacts influence representation in the collaboration, which we need to be aware of and try to address gaps 
        - Social and organizational network characteristics 
            - Some networks already exist (e.g., FHWA, OSM) within this group 
            - We can improve the strength of networks through this collaboration 
        - Political dynamics and power relations 
            - Heavy Federal representation and resource imbalances lead to power asymmetries 
            - We can build standard operating procedures for this collaboration that even out these asymmetries 
        - History of conflict 
            - No known history of conflict within social and organizational networks 
    - Collaboration Drivers: is there conditions that would push stakeholders towards, rather than away from, collaborating? 
        - Uncertainty 
            - Many participants have the same uncertainties about how these data get funded, modeled, produced, used, maintained, licensed, and more 
        - Interdependence
            - Work on and with bicycle, pedestrian, and accessibility infrastructure data often is often cross-organizational and cross-sector 
        - Consequential Incentives 
            - Potentially large impacts on transportation, public health, environment, etc. 
        - Initiating Leadership 
            - BTS is committed to administering the group and multiple stakeholders have offered to take on leadership roles

3. [Review draft collaboration framework](https://github.com/dotbts/BPA/blob/main/documents/drafts/CollaborationFramework.md)
- The framework is the standard operating procedures of how we’ll do business in this collaboration; it’s a living document 
- This collaboration is situated under the authority of the Federal Geographic Data Committee’s (FGDC) Transportation Subcommittee 
- The details of the framework will be developed together 
    - Purpose
    - Scope 
    - Objectives 
    - Activities 
- We have legal coordination and reporting responsibilities to FGDC 
- Membership is open to anyone, but there are specific criteria for involvement in bike, pedestrian, and accessibility data 
- One vote per participating organization, to reduce power asymmetries

4. GitHub activity
- Tutorial ([see recording](https://www.youtube.com/watch?v=D6Sgyxjvzm4&t=597s))
    - Create an account on GitHub 
    - Follow the GitHub repository 
    - Join a discussion 
- Things to know 
    - GitHub is public and our use of it is meant to enhance transparency 
    - You can edit and delete comments after posting. Edit history stays visible. Deleted comments fully disappear. 

5. Discussion: Develop ground rules for decision-making
- We need to agree on ground rules in order to move forward with the collaboration 
- The proposed ground rules are taken from the [Work Zone Data Exchange (WZDx)](https://www.transportation.gov/av/data/wzdx) working group within the FGDC Transportation Subcommittee 
- [Discussion on ground rules](https://github.com/dotbts/BPA/discussions/6)
    - Is it implicit in these ground rules that we are working on a specification – is that true? How do we coordinate a specification effort with others that are working on similar efforts? 
        - BTS’ goal is to develop or adopt a vendor and platform-independent specification that everyone can convert to or convert from 
        - There are pockets of specification development already happening; part of the goal of this collaboration is for these efforts to coordinate and align, which may involve some compromise content, physical manifestations, etc. 
    - General Modeling Network Specification lesson learned: one concept that was useful was that of lazy approval – you don’t want to get stuck not moving forward because you can’t get quorum
    - Subcommittees requiring four producers is too high. Some producers provide intermittent support for these data, like adding a curb ramp here and there, while others create datasets for entire regions; depending on whether both of these organizations would be considered producers, the bar may be too high.
    - We want to formally adopt ground rules in the next meeting 

6. [Discussion: collaboration purpose and scope](https://github.com/dotbts/BPA/discussions/5)
- Purpose will impact the collaboration framework, the objectives that this group pursues, and language we can use in communicating about this collaboration and it’s aims
- What do you think is the most important thing for this collaboration to make progress on? 
    - Is the overall aim of the data we are interested in to make them routable or just digital representations? These are two pretty different lines of work.
        - BTS isn’t going to make an a priori determination about this; it’s up to those participating in this collaboration to decide on the direction 
    - These data are an under-resourced setting: lots of stakeholders with a slightly different use case and needs to integrate data with different datasets but have very few resources to update and maintain these data over time. So, the most important things are to: 
        - Build a core specification that is extendable for different use cases 
        - The specification must incorporate connectivity (i.e., be a network, not just a digital representation) because that is what is needed for the use cases 
        - Provide multiple tools for data collection (not just LiDAR, satellite imagery, etc., because producers have vastly different capabilities) 
    - Long-term, the most important thing is to have data from as many places as we possibly can. But, before a specification, we have to know what characteristics we’d like to have an understanding of; begin to define what are the data that we would like to see in the non-motorized space nationwide. 
    - How do we create a spec based that doesn’t privilege a given commercial provider 
    - Where and how we collect data is an important equity question 
    - Typically, these data come in two formats that lead to very different questions; we need to have a discussion about whether we are talking about both types of data representations or just one of them? 
        - Polygon: accurately delineate space for pedestrians and bicyclists 
        - Network: centerlines of polygons or spaces that are topologically connected 
    - Three major things 
        - Fundamental elements that will be used by many different user cases 
        - The data format 
        - Application and research gaps around these data (e.g., how to measure quality, image training database) 
    - It seems like there is agreement: a specification that we all use (which implies widespread adoption); spec and adoption 
        - Doing that involves identifying user needs, existing specs, prioritization, etc. 
        - This conversation is jumping to individual perspectives on what needs to happen for spec development 
    - Adoption: fear is that we’d spend time and resources developing a spec and nobody would use it 
        - How do we get adoption? 
        - Who will be adopting it? 
        - Why will they adopt it?
    - Is there a way to federate local statewide data aggregation efforts? This would help local agencies feel like the data they are contributing are going towards a national effort 
        - A simple win for this collaboration: provide guidance for local agencies 

7. Closing