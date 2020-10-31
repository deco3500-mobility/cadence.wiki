# Domain Research

A literature review was conducted for research publications which explored a variety of facets of online music collaboration and communities, including collaboration success factors, collaboration leadership, social structure, and mutual engagement. Among these publications, the work by Settles and Dow (2013) became the primary, academic basis for our project. The model, which was developed through a study of the February Album Writing Month online community, makes use of a social graph of the community in order to predict the likelihood that two given users will form a
collaboration. This graph-based representation offers a relatively sophisticated view of the ways in which members of an online music community form social connections; rather than merely describing direct user-to-user relationships (i.e. “A is following B”), it also captures alternative indicators of musical-social connectivity, including post tags, messaging behaviours, community tenure, and demographic attributes. The authors also present a number of mechanisms by which collaborations are formed (e.g. “One person produces a ‘partial work’ and recruits another to help complete the project... [or] the partner stumbles upon a partial work and volunteers to help”). 

# User Testing

## Initial Phase

We conducted a number of user interviews in the initial phase of the project regarding the factors that musicians believe contribute and do not contribute to the success of music collaborations. 5 people were selected to be interviewed in total, each of which had differing musical backgrounds and interests. By selecting a diversity of interview participants, we were able to gain a more varied view of the problem space, and ensure that are system accommodated the needs of a variety of users. 

In these interviews, we posted questions about both the online and "offline" music collaboration experiences of the participants. For both of these spaces, the questions sought to target what the participants' looked for in music collaboration experiences. Many of the participants indicated that they sought collaborations with people they believed they could trust (i.e. that were as committed to any musical ventures as they were), and had similar musical interests and musical skill levels. These results were generally consistent with what we had identified in the relevant literature. 

## Observational Research

In order to get a greater look at how the online music community works, and how collaborations are currently created; we have looked at multiple websites that enable the community. 

In order to gain insight into online music collaboration, we conducted an observational analysis of a number of online music platforms. These included platforms that explicitly target music collaboration (e.g. FAWM), and other, more generalised platforms which musicians use to communicate about and discuss music creation and collaboration (e.g. Discord). The platforms analysed were:

- [February Album Writing Month (FAWM)](https://fawm.org/)
- [Discord](https://discord.com/guild-discovery)
- [Twitch]( https://www.twitch.tv/)
- [SongTree](https://songtr.ee/login.php#/)
- [SoundCloud](https://soundcloud.com/discover)

Although each of these websites were significantly different in how they each facilitated collaboration formation, they exhibited a number of similarities regarding representations of their users. The commonalities included that the users each had could have a small bio (or similar) stating what instruments the user plays, what genre of music they are interested and how experienced they are. On SongTree and FAWM, the user has could have a statement of their level of reputation within the community. 

On platforms such as Discord, we observed that users would create spaces (e.g. "collab" channels) in which they could seek out potential collaborators. Users would often make posts in which they would advertise themselves (e.g. "I'm a singer who creates folk songs"), or indicate that they were looking for a specific type of musician with whom to create music (e.g. "I'm looking for a rapper..."). If another member of the community was interested in their post, they could then send a direct message to that user. Due to the message-based, IRC-style format of Discord channels, these posts would rapidly become "stale" (particularly in larger, active communities) as they were replaced by newer posts. The platform did not offer a sophisticated way in which to browse these posts, requiring the users read each of them individually or use the search functionality to seek out specific types of posts. 

Conversely, platforms like SongTree and FAWM allowed users to browse posts and songs by genre and other characteristics. On SongTree, users are also able to engage in music collaborative activities directly by creating an adding an "overdub" to an existing song. As such, it is possible for users to pursue collaborations without actually communicating with their collaborations, eliminating what is a traditionally a central element of the music collaboration process. 

## User Survey

We also conducted an [online survey](https://forms.gle/BRZuH5QgdBgFC5XQ7) in order to collect a larger volume of qualitative data regarding music collaborations, which was created and distributed using Google Forms. Within the survey, questions were divided into three sections: 

1. General questions about what the users’ musical experience, 
2. Online music Collaboration
3. Offline music Collaboration

The survey was uploaded in a number of channels of Discord servers related to music production and creation, in Twitch streams in which users made music live, and on heavily trafficked SoundCloud discussions. 

## Website Testing 

Over the course of the project, we developed a series of iterations of a high-fidelity prototype, for which we conducted user testing at various stages. Initially the user was only able to connect with one person at a time so to not be confusing for the user. 

An early version of the prototype required that the user going access each of their connections one by one. Our testing revealed that this method was tiresome for the user, and could be rather overwhelming if the list of collaborators was large. This, in combination with other research, informed our shift to the final. graph-based representation. Users indicated that this alternative representation was easy to navigate, and we observed that users were able to traverse and view individual profiles without being prompted. Users also indicated that they enjoyed the visual appearance of this representation. 