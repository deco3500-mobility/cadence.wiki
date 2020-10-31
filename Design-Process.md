# Research

## Domain Research

A literature review was conducted for research publications which explored a variety of facets of online music collaboration and communities, including collaboration success factors, collaboration leadership, social structure, and mutual engagement. Among these publications, the work by Settles and Dow (2013) became the primary, academic basis for our project. The model, which was developed through a study of the February Album Writing Month online community, makes use of a social graph of the community in order to predict the likelihood that two given users will form a collaboration. This graph-based representation offers a relatively sophisticated view of the ways in which members of an online music community form social connections; rather than merely describing direct user-to-user relationships (i.e. “A is following B”), it also captures alternative indicators of musical-social connectivity, including post tags, messaging behaviours, community tenure, and demographic attributes. The authors also present a number of mechanisms by which collaborations are formed (e.g. “One person produces a ‘partial work’ and recruits another to help complete the project... [or] the partner stumbles upon a partial work and volunteers to help”).

## User Testing

### Interviews 

We conducted a number of user interviews in the initial phase of the project regarding the factors that musicians believe contribute and do not contribute to the success of music collaborations. 5 people were selected to be interviewed in total, each of which had differing musical backgrounds and interests. By selecting a diversity of interview participants, we were able to gain a more varied view of the problem space, and ensure that are system accommodated the needs of a variety of users.

In these interviews, we posted questions about both the online and "offline" music collaboration experiences of the participants. For both of these spaces, the questions sought to target what the participants' looked for in music collaboration experiences. Many of the participants indicated that they sought collaborations with people they believed they could trust (i.e. that were as committed to any musical ventures as they were), and had similar musical interests and musical skill levels. These results were generally consistent with what we had identified in the relevant literature.

Interviewees 1 and 2 considered age to be an insignificant factor when collaborating with other musicians (Interviewee 2 said that “even if they’re younger than me I don’t care, you can make some banging tunes even if you were 50 years old”). It is evident these musicians tend to overlook a person’s demographic qualities, rather focusing on their musical expertise.

We found that approximately half of our interviewees said that location is an important factor. Interviewee 5 suggested that ”It can be tough (to collaborate) because of the distance and where they live. And collaborating through the digital space just doesn’t feel the same as in real life... So it’s hard to get in sync with each and create good music.” Interviewee 6 felt that “...meeting online would be cool, but getting the timing and location that fits for everyone can be pretty tough unfortunately.” However, Interviewee 1 stated “I don’t really care about location because I would genuinely enjoy meeting people from around the world.” Interviewees also expressed interest in participating in musical scenes in other countries to which they don’t have physical access  (Interviewee 2 said that they would “...be down to break into the Dutch scene”). While our project will primarily seek to target distributed musical collaboration in an online setting, these insights indicate that there is scope to explore how both the user matching system may give rise to collocated collaboration. 

### Observational Research

In order to get a greater look at how the online music community works, and how collaborations are currently created; we have looked at multiple websites that enable the community.

In order to gain insight into online music collaboration, we conducted an observational analysis of a number of online music platforms. These included platforms that explicitly target music collaboration (e.g. FAWM), and other, more generalised platforms which musicians use to communicate about and discuss music creation and collaboration (e.g. Discord). The platforms analysed were:

- February Album Writing Month (FAWM)
- Discord
- Twitch
- SongTree
- SoundCloud

Although each of these websites were significantly different in how they each facilitated collaboration formation, they exhibited a number of similarities regarding representations of their users. The commonalities included that the users each had could have a small bio (or similar) stating what instruments the user plays, what genre of music they are interested and how experienced they are. On SongTree and FAWM, the user has could have a statement of their level of reputation within the community.

On platforms such as Discord, we observed that users would create spaces (e.g. "collab" channels) in which they could seek out potential collaborators. Users would often make posts in which they would advertise themselves (e.g. "I'm a singer who creates folk songs"), or indicate that they were looking for a specific type of musician with whom to create music (e.g. "I'm looking for a rapper..."). If another member of the community was interested in their post, they could then send a direct message to that user. Due to the message-based, IRC-style format of Discord channels, these posts would rapidly become "stale" (particularly in larger, active communities) as they were replaced by newer posts. The platform did not offer a sophisticated way in which to browse these posts, requiring the users read each of them individually or use the search functionality to seek out specific types of posts.

![Example discord channel](https://scontent.fbne8-1.fna.fbcdn.net/v/t1.15752-9/123047962_385260305848570_325638705042345384_n.png?_nc_cat=109&ccb=2&_nc_sid=ae9488&_nc_ohc=1UdDUdzXTqkAX-Z3XWN&_nc_ht=scontent.fbne8-1.fna&oh=c0c21f2f9550ee2a689f3795035c1aef&oe=5FC1CD13)

Conversely, platforms like SongTree and FAWM allowed users to browse posts and songs by genre and other characteristics. On SongTree, users are also able to engage in music collaborative activities directly by creating an adding an "overdub" to an existing song. As such, it is possible for users to pursue collaborations without actually communicating with their collaborations, eliminating what is a traditionally a central element of the music collaboration process.

### User Survey

We also conducted an online survey in order to collect a larger volume of qualitative data regarding music collaborations, which was created and distributed using Google Forms. Within the survey, questions were divided into three sections:

- General questions about what the users’ musical experience,
- Online music Collaboration
- Offline music Collaboration

The survey was uploaded in a number of channels of Discord servers related to music production and creation, in Twitch streams in which users made music live, and on heavily trafficked SoundCloud discussions.

![Survey results](https://lh6.googleusercontent.com/feSj0WMlJaGZx2enGQvCmYTZtdm5aOIjCIv6IdFds6BiCFo42i9S_3VuXTi-bBs_13IeEVhYvEW-dVHgm9wW=w1920-h938)

### Website Testing

Over the course of the project, we developed a series of iterations of a high-fidelity prototype, for which we conducted user testing at various stages. Initially the user was only able to connect with one person at a time so to not be confusing for the user.

An early version of the prototype required that the user going access each of their connections one by one. Our testing revealed that this method was tiresome for the user, and could be rather overwhelming if the list of collaborators was large. This, in combination with other research, informed our shift to the final. graph-based representation. Users indicated that this alternative representation was easy to navigate, and we observed that users were able to traverse and view individual profiles without being prompted. Users also indicated that they enjoyed the visual appearance of this representation.