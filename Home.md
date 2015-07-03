#Welcome to the Gimmick wiki!


##What Component Entity Systems are?

Component/Entity Systems are an architectural pattern used mostly in game development. A CES follows the Composition over Inheritance principle to allow for greater flexibility when defining entities (anything that's part of a game's scene: enemies, doors, bullets) by building out of individual parts that can be mixed-and-matched. This eliminates the ambiguity problems of long inheritance chains and promotes clean design. However, CES systems do incur a small cost to performance.

For more information visit [official Entity Systems Wiki](http://entity-systems.wikidot.com/)

## What "Gimmick" framework is

Gimmick is the fast and simple CES framework for ActionScript3 (and js in future)

##Main goals of "Gimmick" development
* Fast and ease ECS framework
* Smart and rapid filtration of entities by their components getEntities(ComponentType1, ..., ComponentTypeN)
* Consistency and homogeneity of components in memory
* Operations with parallel systems( ActionScript Workers support )

