# The LRNG Table of Elements

In LRNG we have 4 foundational elements: `Resource`, `XP`, `Badge`, and `Playlist`. Below is the beginning of documentation that provides _definitions_ for the elements and their _relationships_ within the LRNG system.

## tl;dr
A learner consumes `resources` as part of engaging `XPs` which are then completed to earn `badges` as proof of progress through larger `playlists` of learning that are connected as part of a larger `learning map` (the sum of all playlists). 

A learner __uses__ a `resource` in order to __do__ an `XP` in order to __prove__ they have earned a `badge` in order to __move__ to the next step in the `playlist`. 

`Resources` are __nouns__ you consume, `XPs` are __verbs__ requiring activity, `Badges` are __proof__ you acquire and `Playlists` are curated __learning narratives__ that connect groups of content. 

---

## 0. Resources
### Definition
A `resource` is a tool or self-contained piece of media content that can be consumed or used by the learner. 
e.g. a video on YouTube, an image, a piece of software, a book, a game, a twitter feed, or an article.

### Primary Types
1. `General` - The default type of learning resource, usually a type of media; a `Thing > CreativeWork` as defined by [Schema.org](http://schema.org/CreativeWork)
2. `Stitch` - a special type of resource that has a single-use as a segue between two other elements. `Stitches` are especially used to craft a cohesive story within a Playlist made up of content that may have had multiple Authors. A `stitch` can also be used to segue between two separate `playlists`.
3. `Tool`- a type of learning resource that is _used_ rather than _consumed_; could be a piece of software, a mechanical tool, or supplies used for learning; usually a `Thing > Product > IndividualProduct` as defined by [Schema.org](http://schema.org/IndividualProduct)

### Attributes
- Referenced by a unique URL
- Links to external content or is internally authored
- Can be free-standing or associated with one or many other elements
    - Can be associated with any other element, including another `resource`
- Uses Linked Data - [JSON-LD](http://json-ld.org/) to define an `@context`, `@id`, and `@type`
- At minimum, has the following properties:
    - `id`
    - `name`
    - `description` : character limited
    - `tags` : related to category, interest, etc.
    - `image` : externally or internally hosted
    - `url` : external or internal URL
    - `type` : set list of medium types that help to define styling classes, icons, etc.
    - `duration` : estimated or defined length of time required to adequately consume resource
    - `difficulty`** : level of expertise required to understand or use the resource content
        - _**Note: `difficulty` could be replaced by a HO.MA.GO. property_
        - Like other elements, a `resource` should have either a `local` or `global` scope; most `resources` will have a `global` scope.

### Uses
- Although `Resources` do not necessarily have significant learning outcomes, they are often featured in the Discovery feed as a way to engage youth; these `resources` are often of the "Hanging Out" variety.
- Should be easily shareable by learners
- Should be easily repurposed or, in some cases, remixed by educators in the creation of new `XPs`, etc
- Learners can mark a `resource` as "Complete", adding it to an archive containing all of their consumed content; similar to a bookshelf containing all the books you have read
- Resources can be rated by learners
- An `OpportunityUnlocked` through the completion of an `XP`, `badge`, or `playlist` could result in the `earning` of a `resource:tool`. e.g. if you complete the "Photoshop Master" `Badge` you could earn one free month of the Adobe Creative Suite.

### Considerations (Things to Test)
- How do we design the UX so that LRNG provides value beyond building a "wrapper" for external content?
- How do we build and design for community activity at the resource level? e.g. Resource sharing or remixing.
- Can learners submit and share their own resources? What are the content guidelines for these?
- How do we design the UX so that external Resources don't lead learners away from the LRNG platform?
- What are the limits of our Fair Use and referencing of externally hosted content? Especially the use of externally hosted images and externally captured written copy?
- Can we develop our internal `resource` authoring tools in a way that encourage or require the Creative Commons licensing of content so that other educators can benefit from an expanding library of youth-facing learning resources?
- It may make sense to associate `Resources` with other `Resources`; for example, an educator may want to reference the first part of a three-part documentary and, therefore, only add the first part as a resource. The other two parts, however, they would also add and associate with the first part. Leaving them separate, but associated as a group will ensure discrete parts can be referenced but still understood as a related whole.

### Implications for Staff (a.k.a. Work to Do)
- Develop a taxonomy for `type` and other properties; probably something that references existing semantic-web definitions on [schema.org](http://schema.org) or the [Learning Resource Metadata Initiative](http://www.lrmi.net/) 
- Build an Add `Resource` Tool so that educators can add external resources, author internal resources, and associate them with other elements.
    - _Note: The internal authoring tools should probably be further down the roadmap for late 2016, especially given the substantial hosting requirements._
- Develop a quick set of content guidelines to encourage quality Resource submissions as part of the Resource Builder.
- Possibility to use `Tools` as a sponsorship opportunity for corporate partners e.g. Adobe could highlight their Creative Suite software as a `resource:tool` you might use to complete a certain `XP`

---

## 1. XPs
### Definition
An `XP` is an activity that asks the learner to participate and provides instructions on how to engage.

### Primary Types
- There are 3 core properties that define the type of `XP`:
    1. `Local` or `Global`  - Is the XP published to the entire LRNG universe, or only to a certain geography?
    2. `Online` or `InPerson` - Does the learner have to go to a website or a physical location?
    3. `Scheduled` or `Unscheduled` - Does the learner have to engage at a specific time?
    	- Note that `Scheduled` `XPs` can either have single time, or a complex schedule.
- There are 8 combinations of these properties that result in different types of `XPs`:
    1. An `XP` that is  `Local`, `Scheduled`, and `InPerson` is a real life `Event` or `Program` and requires the event builder (which is housed as part of the `XP` Builder)
    2. An `XP` that is  `Local`, `Unscheduled`, and `Online` would be something like an asynchronous online meetup in a City or a digital learning activity created just for a local audience.
    3. An `XP` that is  `Local`, `Scheduled`, and `Online` would be a web `Event` or `Program` that was just created for a local audience; this would utilize the non-geographic parts of the event builder
    4. An `XP` that is  `Local`, `Unscheduled`, and `InPerson` would be something like a self-driven, team-based scavenger hunt activity intended for a specific local audience. e.g. "Scavenger Hike by the Allegheny River"
    5. An `XP` that is `Global`, `Unscheduled`, and `Online` is a self-directed digital activity open to anyone in the world and requires thorough instructions to enable the learner to engage on their own
    6. An `XP` that is `Global`, `Scheduled`, and `Online` is any kind of web event, time-centric call to online action, webinar, etc.
    7. An `XP` that is `Global`, `Unscheduled`, and `InPerson` is a self-driven non-digital activity that requires other people and is not tied to a specific geography.
    8. An `XP` that is `Global`, `Scheduled`, and `InPerson` is a big event where many people in many different cities are asked to participate in the same activity on the same day. e.g. a flash mob or hosting a [Feast on Good](http://feastongood.com/host-a-feast-dinner/) on the scheduled day Feast Day or attending any other scheduled event with distributed locations across many cities.

    _Note: types #1 and #5 should be the most common. By narrowing the `XP` creation process to one of these different `XP` types from the outset, the `XP` Builder can easily adapt the form inputs to match the `XP` type._

### Attributes

- `XPs` can be freestanding, associated with other elements, or connected to other `XPs` in an ordered sequence or unordered set
- `Scheduled` `XPs` must have the ability to list multiple scheduled instances and stay listed even no instances are scheduled (in case a learner wants to sign up for future instances)
- In order to mark an `XP` as complete, a learner must submit an artifact
    - Artifact requirements for `XPs` can be very simple, like submitting an image of your work product
- Instructional content on how to complete the XP
- Each `XP` should be tagged with the `HO.MA.GO` taxonomy
- Each `XP` should be tagged with any `competency` (i.e. Skills, Knowledge, Dispositions, etc.) that it aims to develop in the learner
- Each `XP` should be tagged with one or more `topics`
- `XPs` have associated `resources` that are utilized to _do_ the `XP`; `resources` are not required for an `XP` but the UI should design to encourage their addition.
- Each `XP` should be small enough that learners do not need to record partial progress. `XP` accomplishments are recorded simply as `Completed = True`
- All `XPs` should result in at least one `artifact` which will serve as proof of the completion of the `XP`

### Uses 
- `XPs` are used by educators to showcase activities and are a featured element on the platform
- Local, in-person `XPs` are one of the unique offerings of LRNG and should be featured prominently 
- In content feeds, there should be a good mix of different types of `XPs`
- Different types of `XPs` should be visually distinct in content feeds
- An `OpportunityUnlocked` through the completion of an `XP` could result in the unlocking of other elements on the system; the completion of an `XP`, `badge`, or `playlist` could result in the availability of an `XP`. e.g. if you complete the "EA Games" `Playlist` you could be eligible for an Internship `XP` at EA Games.

### Considerations (Things to Test)
- How do we design small learning communities around each `XP`?
- Test if organizations are confused by the name `XP` Builder, rather than "Create an Event"
- The design of activity instructions needs to __not__ be just a boring to-do list, but rather an awesome media package that walks learners through the tutorial of the activity, like good game design
- Learners should be able to "skip" the tutorial if they don't want or need it
- `XPs` that have a `Global` scope should be subject to a serious curation process to ensure the quality of content; `XPs` that have a `Local` scope could be curated by the City anchor organization or through a peer review interface.
-  Is it too heavy a lift for every XP to result in an artifact? Can we imagine useful XPs that won't result in an artifact that we wouldn't want to exclude? Particularly "hanging out" XPs.
### Implications for Staff (a.k.a. Work to Do)
- Develop an __`XP` Builder__
    - Develop __`XP` Builder__ with smart form logic to streamline creation process
        - e.g. if, as an Admin, I choose to build a `local` and `scheduled` `XP`, I am asked to input information in a way that uses the basic "Event Builder" UI
    - Build tools and content guidelines for creating `XP` tutorials
    - Add ability for admins to associate Resources with `XPs`

------

## 2. Badges
### Definition
A `badge` is a publicly shareable digital credential that provides evidence of a substantive learning outcome and unlocks opportunities.

### Attributes
- While `badges` _can_ stand alone in the system, the Admin UX should encourage that all published badges have at least 1 associated `XP` and `resource`; Each `badge` should aim to have 3-5  associated `XPs` and should aim to represent around 20 or more hours of learning time.
- A `badge` should have a `progress` attribute that shows % complete, tracking the number of completed `XPs` and `resources` that are associated with the badge.
- Where possible, every `badge` should map to a relevant `competency` in order to create relationships between `badges` that share learning outcomes and to help track overall progress towards `competencies`.
- Some `badges` can operate with a prerequisite structure, requiring that other badges be earned first before another `badge` is available to be earned.
- The `badge` specification is built on the [Open Badges Standard](http://openbadgespec.org) which defines a `BadgeClass` as the "idea" of the `badge` as created by the `Issuer` and a `badge` `Assertion` as the specific `badge` as owned and earned by a unique learner.
- A `badge` `Assertion` should have all evidence baked into it from all associated `XPs` as well as additional evidence required solely for the `badge`.
    - In order to build out necessary properties of `badges` within the LRNG system, `Extensions` will need to be build for the Open Badges Standard that allow for things like:
        - Versioning
        - Relationships between badges (and prerequisite structures)
        - Associated `competencies`
        - Differentiating between a `badge` `Issuer` and a `BadgeClass` `Creator`
- Like other elements, a `badge` should have either a `Local` or `Global` scope

### Uses 
- In the LRNG system completed `badges` are the primary element that result in `OpportunityUnlocked`; however, the completion of any element could unlock opportunities
- `BadgeClasses` can be shared between organizations and issued by multiple parties.
- `Badges` are not frequently shown in the Discovery feed, rather `badges` show up as connected to `XPs` and `resources` as an invitation to "Geek Out" in an area for which a learner might just be watching a video or playing a game.
- `Badges` are the primary elements in `playlists`

### Considerations (Things to Test)
- In order to build community around `badges`, the platform could have real Badge Experts associated with badges to which learners can pose questions and have asynchronous conversations.
- An increased focus should be placed on creating exemplary `BadgeClasses` that are truly mapped to competencies and can be used by organizations across the country. While small organizations can still create their own custom badges, we can up-level the overall quality by providing global `badgeclasses` for their use and remixing.
- While the majority of `badges` should represent significant learning outcomes, there could be a small percentage of `badges`---especially those you can earn globally and online---that are easy to earn "Hanging Out" badges. These motivational badges could serve as a easy entry point for new learners and help them ease their way in to the LRNG system and the concept of earning `badges` as credentials.
- `Badges` that have a `Global` scope should be subject to a serious curation process to ensure the quality of content; `Badges` that have a `Local` scope could be curated by the City anchor organization or through a peer review interface. 
- Many learners and educators have expressed interest in acquiring physical `badges`. LRNG could form a partnership with a patch manufacturer to streamline the creation of physical badges that partner organizations can purchase to distribute to badge earners at the end of their programs. Possible manufacturers include [Hero Patches](http://heropatches.com/) and [The Studio](http://www.thestudio.com/patches/).
- What are the types of badges? There is already some work being done in the Open Badges community around Badge Taxonomies: [(1)](https://medium.com/@kayaelle/taxonomy-for-connected-open-badges-5d17b7ba07f5#.s9gf1nsil), [(2)](http://www.learningfutures.eu/2015/09/openbadges-taxonomies-and-shopping-lists/), [(3)](http://dougbelshaw.com/blog/2015/05/20/badge-taxonomy/).
- What about licensing for `BadgeClasses`? Which `BadgeClasses` can be shared and remixed? What about the `BadgeClass` images?
### Implications for Staff (a.k.a. Work to Do)
- To upgrade the `Badge` Builder in a manner that reflects the above attributes and uses, especially focusing on connecting Badges to associated `XPs` and `resources`.
    - The new `Badge` Builder should encourage the inclusion of an `OpportunityUnlocked` for each badge, either as an incentive or as a prerequisite structure
- The LRNG team needs to engage more with the Badge Alliance and [Open Badges Standards working group](http://www.badgealliance.org/open-badges-standard/) to build extensions and up-level the OB standard in a way that fulfills the requirements of the LRNG system.
    - Of high priority is building an extension that distinguishes between Creators and Issuers and provides the ability to "Endorse" other organizations to issue a `BadgeClass`, e.g. if EA creates an EA Game Design badge but wants to extend the issuing ability for that `BadgeClass` to the Chicago Public Libraries.
- The content manager needs a function by which an organization admin can share a `BadgeClass` with another organization

-------

## 3. Playlists
### Definition
A `playlist` is a curated group of `resources`, `XPs`, and `badges` stitched together into a compelling media-rich narrative around a common theme. Playlists craft a story that connects learning to interests and communities while unlocking real-world opportunities.

### Attributes
- `Playlists` can contain all other other element types; we should design the UI such that the `Badge` Builder strongly encourages the inclusion of multiple `XPs` (and their associated `Resources`). However, we may want to leave the technical possibility for users to create `Badges` that have no associated `XPs` in the system. 
- The best `playlists` have a good balance of elements and a balance of `InPerson` and `Online` `XPs`.
- A `playlist` should encourage a minimum of 3 associated `badges` as well as additional `XPs` and `resources`
- Within the context of a `playlist`, `resources` and `XPs` can be freestanding and not directly associated with any other elements except the `playlist` in which they are contained
- Should have tags and properties to associate it with one or more `topic`
- The `difficulty` and `duration` of a `playlist` is defined by a combination of the `duration` of its elements and the `difficulty` of those elements. Elements could express "(`difficulty` x `duration`) = `intensity`" and then the total of all elements `intensity` would equal `PlaylistItensity`
- `Playlists` utilize short media-rich `stitches` (a type of `resource`) as a segue between elements of sections within in a `playlist`.
- A `playlist` should have a `progress` attribute that shows % complete, tracking the number of completed `badges`, `XPs`, and `resources` that are associated with the badge.
- The `Playlist` Builder should encourage the connection of one `playlist` to another; connections between `playlists` will also be an emergent property if 2 `playlists` share common elements or map to the same `competencies`
- Can be both linear and non-linear and can include some optional and some required elements within a loose or strict prerequisite structure
- All `playlists` should be encouraged to order content in a way that corresponds with increasing learner engagement through the `HO.MA.GO` framework
- Learners should be able to provide feedback and ratings

### Uses 
- In the same way as `badges`, `playlists` can result in `OpportunityUnlocked`
- `Playlists` are used to showcase sets of elements that focus on a common theme or complex problem.
- `Playlists` are not frequently shown in the Discovery feed, rather they can be searched/browsed for and show up as connected to `Badges`, `XPs`, and `resources` as an invitation to "Geek Out" in an area for which a learner might initially be pursuing a simpler engagement.
- When a learner completes a `playlist` their summative progress is highlighted on a larger `Learning Map`
- Admin users should be able to remix `playlists` that others have curated
- `Playlists` should engage learners in a community, either online or through real world `XPs` by prompting them to challenge their friends to do a `playlist` collaboratively
- `Playlists` will be used by Cities to create learning paths that span multiple local organizations
- Emergent "playlists"--those defined by actual user paths rather than prescribed `playlists`--should be tracked in order to influence the creation of new curated `playlists` that support those emergent paths.
    - As emergent `playlists` become tracked, learners could see the emergent `playlists` of others and follow the paths of other learners.
- Multiple organization admins within cities or even across multiple cities can collaborate on a common `playlist`

### Considerations (Things to Test)
- `Playlists` that have a `global` scope should be subject to a serious curation process to ensure the quality of content; `Playlists` that have a `local` scope could be curated by the City anchor organization or through a peer review interface. 
- In order to build community around a `playlist`, they could have associated mentors or human experts that engage in the social aspects around the `playlist`
- `Playlists` should be design to encourage and allow for failure. What happens when a learner "fails"?
?- What does a `playlist` made up entirely of `resources` look like? What is its use case and value in the system?
- `Playlists` do not result in the earning of a "Super" `Badge`, learners just earn the `badges` contained in the `playlist` OR we could design "Super" `Playlist` `Badges` if we can figure out how to differentiate them enough from more elemental `badges` and ensure that the "Super Playlist Badges" equal more than just the sum total of the `badges` contained within the `playlist`. 
- Should allow for digression points and design for ways to redirect youth who stall out on progressing through the `playlist`
- To start all `playlists` will be created by administrators, how do we allow learners to create and share their own?
- `Playlists` and the elements they contain should be created to map to `competency` maps that are defined by experts, university, and corporate partners to ensure that `playlists` connect to relevant post-secondary and workforce `competencies`.
- Consider the best to way to connect `playlists` from a UI perspective; how do we create a big `Learning Map` that showcases the larger network/graph of learning and starts to align related elements based on the `competencies` that they constitute.
- How can we design for truly "Choose your own adventure" playlists that have lots of option and are extremely non-linear?
- Does a learner choose to "enroll" or "start" a `playlist` or do they do that automatically by engaging with one of the elements within the `playlist`?
- Will organizations use the `Playlist` Builder to craft an in-person course or program that contains multiple related `XPs` and `badges` and `resources`?
### Implications for Staff (a.k.a. Work to Do)
- Develop a `Playlist` Builder
	- Needs to be built in a way that allows and encourages the creation of `playlists` that craft a narrative and include rich multimedia content from beginning to end.
- Need to create really excellent content guidelines for `playlists` and integrate these into the Builder
- Need to create `Playlist` Design Handbook that trains up partners on the creation of compelling `playlists`

--------

# Other Key Objects
### 1. Learning Map 
The sum total of all content shown in a network via their relationships, using `competencies` to align similar content into the same nodes or areas.
### 2. OpportunityUnlocked
An event that takes place when a learner completes an element, this event unlocks the next element in a prerequisite structure or some kind of incentive.
### 3. Competencies
A standardized set of learning outcomes that highlight the kinds of skills, knowledge, and dispositions that learners can acquire through their completion of `resources`, `XPs`, `badges`, and `playlists`. e.g. by completing the `Bullseye Badge` I have shown progress towards the `Archery:Ability` competency. 
- We will use `competency` alignment in order to collapse similar elements on the `Learning Map` so that learners can browse that map and see _all_ elements related to the `Archery:Ability` competency in one place, rather than having all of the Archery elements spread out across the network.
    - `Competencies` are also how we map customly created `badges`, `XPs`, and `playlists` to the more standardized criteria existing in schools, career paths, and postsecondary admissions. e.g. they allow us to align the "Improv Extraordinaire" `badge` with the "Public Speaking" `competency` in order to link that achievement to the requirements or categories on a job or college application. 
    - `Badges` provide a creative container for creators to define and provide proof for the whole scope of a learning experience, while the role of `competencies` is to call out standard outcomes.
    - For more discussion on the complexity of the relationship between `badges` and `competencies` read [this post](https://medium.com/sprout-stories/the-atomic-elements-of-learning-18bd51c7884#.exrjkemyf).