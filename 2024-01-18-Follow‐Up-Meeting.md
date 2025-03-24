Thursday, January 18, 2024 @ 1-2pm ET (virtual)

[slides](https://github.com/dotbts/BPA/blob/main/documents/meeting-slides/20240118_Follow_Up_Meeting.pdf)

### Facilitators
[Bureau of Transportation Statistics](https://www.bts.gov/)

* Derald Dudley, Transportation Theme Lead of the National Spatial Data Infrastructure
* Justyna Goworowska, Spatial Transportation Data Analyst
* Jay Davis, Presidential Innovation Fellow
* Grace Bowen, ORISE Fellow
* Cyrus Chimento, ORISE Fellow

### Agenda
1. Welcome
2. Review draft collaboration framework
3. GitHub activity
4. Discussion: Develop ground rules for decision-making
5. Discussion: collaboration purpose and scope
6. Closing

### Notes

1. Welcome

2. [Review draft collaboration framework](https://github.com/dotbts/BPA/blob/main/documents/drafts/CollaborationFramework.md) _[NOTE added 3/24/2025: The version of the collaboration framework discussed in this meeting underwent further revision. See the approved version of the framework [here](https://github.com/dotbts/BPA/blob/main/documents/drafts/CollaborationFramework.md).]_
- The framework is the standard operating procedure of how we’ll do business in this collaboration; it’s a living document.
- This collaboration is situated under the authority of the Federal Geographic Data Committee’s (FGDC) Transportation Subcommittee 
- The details of the framework will be developed together:
    - Purpose
    - Scope 
    - Objectives 
    - Activities 
- We have legal coordination and reporting responsibilities to FGDC.
- Membership is open to anyone, but there are specific criteria for involvement in bike, pedestrian, and accessibility data.
- One vote per participating organization.

4. GitHub activity
- Tutorial ([see recording](https://www.youtube.com/watch?v=D6Sgyxjvzm4&t=597s))
    - Create an account on GitHub 
    - Follow the GitHub repository 
    - Join a discussion 
- Things to know 
    - GitHub is public, and our use of it is meant to enhance transparency.
    - You can edit and delete comments after posting. Edit history stays visible. Deleted comments fully disappear. 

5. Discussion: Develop ground rules for decision-making
- We need to agree on ground rules in order to move forward with the collaboration.
- The proposed ground rules are taken from the [Work Zone Data Exchange (WZDx)](https://www.transportation.gov/av/data/wzdx) working group within the FGDC Transportation Subcommittee.
- [Discussion on ground rules](https://github.com/dotbts/BPA/discussions/6)
    - Is it implicit in these ground rules that we are working on a specification? Is that true? How do we coordinate a specification effort with others that are working on similar efforts? 
        - BTS’ goal is to develop or adopt a vendor and platform-independent specification that everyone can convert to or convert from.
        - There are pockets of specification development already happening; part of the goal of this collaboration is for these efforts to coordinate and align, which may involve some compromise content, etc. 
    - General Modeling Network Specification lesson learned: one concept that was useful was that of lazy approval – you don’t want to get stuck not moving forward because you can’t get quorum.
    - Subcommittees requiring four producers is too high. Some producers provide intermittent support for these data, like adding a curb ramp here and there, while others create datasets for entire regions; depending on whether both of these organizations would be considered producers, the bar may be too high.
    - We want to formally adopt ground rules in the next meeting 

6. [Discussion: collaboration purpose and scope](https://github.com/dotbts/BPA/discussions/5)
- Purpose will impact the collaboration framework, the objectives that this group pursues, and language we can use in communicating about this collaboration and its aims.
- What do you think is the most important thing for this collaboration to make progress on? 
    - Is the overall aim of the data we are interested in to make them routable or just digital representations? These are two pretty different lines of work.
        - BTS isn’t going to make an a priori determination about this; it’s up to those participating in this collaboration to decide on the direction. 
    - These data are under-resourced. Many stakeholders have slightly different use cases and need to integrate data with different datasets but have very few resources to update and maintain these data over time. So, the most important things are to: 
        - Build a core specification that is extendable for different use cases. 
        - The specification must incorporate connectivity (i.e., be a network, not just a digital representation) because that is what is needed for the use cases. 
        - Provide multiple tools for data collection (not just LiDAR, satellite imagery, etc., because producers have vastly different capabilities). 
    - Long-term, the most important thing is to have data from as many places as we possibly can. But, before a specification, we have to know what characteristics we’d like to have an understanding of; begin to define what data we would like to see in the non-motorized space nationwide. 
    - How do we create a specification that doesn’t prioritize a given commercial provider?
    - Typically, these data come in two formats that lead to very different questions. We need to have a discussion about whether we are talking about both types of data representations or just one of them.
        - Polygon: accurately delineate space for pedestrians and bicyclists 
        - Network: centerlines of polygons or spaces that are topologically connected 
    - Three major things 
        - Fundamental elements that will be used by many different use cases 
        - The data format 
        - Application and research gaps around these data (e.g., how to measure quality, image training database) 
    - It seems like there is agreement: a specification that we all use, and its adoption. 
        - Doing that involves identifying user needs, existing specifications, prioritization, etc. 
    - Adoption: One fear is that we’d spend time and resources developing a specification and nobody would use it. 
        - How do we get adoption? 
        - Who will be adopting it? 
        - Why will they adopt it?
    - Is there a way to federate local statewide data aggregation efforts? This would help local agencies feel like the data they are contributing are going towards a national effort. 
        - A simple win for this collaboration: provide guidance for local agencies.

7. Closing