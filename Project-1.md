# Problem:
There are people who enjoy reading poetry, and there are some who write their own pieces, which, unfortunately, never get published. As a result, many poems fail to reach interested audience and make their impact on readers’ lives. 

# Proposed Solution:
The purpose of our project is to create a web platform that would allow people not only access famous/classic poems online, but also post their own compositions, receive feedback from others, edit someone else’s work, translate poems into their own languages (to expand the audience), or simply enjoy reading master pieces of art from talented people around the globe.

# Co-developers:
* Bauyrzhankyzy, Gauhar
* Ogandzhanyan, Anton
* Reddy, Shravali

# Domain Objects:
1.	Poems – since the domain of this project is poetry, poems are the primary domain object    
2.	Public Poems – all visitors regardless of their user type would be able to look up poems of their particular interest that have been published  
3.	Private Poems – works in progress that have not yet been published and which are not necessarily available to the general public 
4.	Reviews – private reviews or editorial suggestions made by users  
5.	Translated Poems – poems that are translated from the original version to the translator’s native/proficient language 
6.	Categories – categories provide literary grouping for poems 
7.	Discussions - discussions allow users to talk about or discuss pieces of poetry

# Human Users
1.	Administrator
2.	Anonymous
3.	Logged-in Users

# Goals for Human Users

## 1.	Administrator (CRUD = create/read/update/delete):
a.	CRUD users – create/update/delete reader/author and editor/translator users
b.	CRUD domain objects – create/read/update/delete/ reject poems, various lists, comments, etc.

## 2.	Anonymous:
a.	Browse through public poems 
b.	Are NOT allowed to write comments, post poetry or participate in discussions

## 3.	User (user’s roles vary):

### a.	Reader:
* i.	Read public poems 
* ii.	Leave comments
* iii.	Start discussions regarding particular topics

### b.	Author: 
* i.	Composes private poems (option to publish and release it for public views, as opposed to private access)
* ii.	Has access to Reader functionalities 

### c.	Editor:
* i.	 Reviews private poems (content, grammar, etc.)
* ii.	Has access to Reader functionalities 

### d.	Translator:
* i.	Translate public poems
* ii.	Has access to Reader functionalities 

# User-to-User Relationships:
1.	Users can follow each other
2.	Users might partner with each other (author might write a poem, and editor might make corrections, or translate it to a different language)
3.	Related to #2, author may request a support of an editor/translator 
4.	Many-to-many relationship: an author can work with several editors/translators, and an editor or translator can work with several authors

# User-to-Domain-Object Relationships:
1.	Users can save their favorite poetry and create lists of their favorite items
2.	Users can publish their own poetry
3.	Users can comment/review/translate poetry 
4.	Users can post discussions about poetry

# Domain-Object-to-Domain-Object Relationships:
1.	The "poem" domain object is a parent object of public poems. 
2.	The "poem" domain object is a parent object of private poems. 
3.	The "poem" domain object is a parent object of translated poems. 
4.	Public poems can be categorized in multiple categories.
5.	Private poems can be categorized in multiple categories.
6.	Translated poems can be categorized in multiple categories.
7.	Reviews are associated with a poem object.
8.	Discussions are associated with a poem object.
9.	Translated poems are associated with another poem object.

Please take into consideration: the above is a current plan/idea that is subject to change, since the project is going to be developed over time.

