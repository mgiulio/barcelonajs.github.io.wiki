These (ongoing)commits are mainly for [issue #4](https://github.com/BarcelonaJS/barcelonajs.github.io/issues/4)

A quick tour, starting from the home:

## Home
	
Preview of featured talks:

* Shortened the talk description with an excerpt generated with truncation
* Added a link button to the relative talk page for full details
* Some typographics changes: justified description text and more prominence to talk title.

Previous talks in the Info section:

* Added a 'View All' link button to the talk archive page(/talks)

![home](https://cloud.githubusercontent.com/assets/99207/16953246/9ed3dab0-4dcc-11e6-80f3-5ef20593008c.jpg)
	
## Talks archive page

At `/talks` we get the list of all talks. At the moment it is only a raw link list, with no pagination

![](https://cloud.githubusercontent.com/assets/99207/16953360/01b094d4-4dcd-11e6-90b8-25bee64ef5c5.jpg)

## Talk page

Now the talk html is wrapped in a new custom Handlebar layout:

![talk-00](https://cloud.githubusercontent.com/assets/99207/16953369/0b09368a-4dcd-11e6-860f-4c1c53255068.jpg)
![talk-01](https://cloud.githubusercontent.com/assets/99207/16953375/12d1bd10-4dcd-11e6-8013-a31723181371.jpg)
![talk-02](https://cloud.githubusercontent.com/assets/99207/16953860/f6d47010-4dce-11e6-843c-51cc2f527791.jpg)


This is a first idea, just to get the ball rolling. 
It's a three cols grid, with two equal sized fixed width sidebars and a fluid main central colum, implemented with Flexbox.

In the main column, after the talk title and description there is a section for the talk material, if any: slides, code and video. If it is possible they are automatically embedded(under construction).

The left sidebar shows the speaker profile and the talk meta data(under construction)

THe right sidebar:

* Link to the super event page
* Social sharing buttons
* Sponsors?

## Permalinks

* Pages: /about, /code-of-conducts, ...
* Talks: /talks
* Talk: /talks/20160622-build-and-manage-a-serverless-api-in-js/

## Misc

Along the way I fixed something here and there, like cross platform file path separators: I experienced some troubles on my Windows machine.
	
See the [commits log](https://github.com/mgiulio/barcelonajs.github.io/commits/development) for details

