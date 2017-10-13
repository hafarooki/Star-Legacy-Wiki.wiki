### Pipes

Pipes are useful tools that allow you to easily transport and organize items. You can use pipes for managing factories and furnace systems and for unloading/loading items onto ships.


### Extracting items

To extract items using pipes, you need a container with an extractor **(Crafting Table)**. The items inside the container will be extracted and moved through the pipes.


### Glass Pipes

Glass pipes are used to make long and potentially complicated systems. Glass pipes attempt to put items into inventory blocks next to them if available and also move onto connected pipes. If there are inventory blocks touching it that can fit the item, then it puts the item there. If there are pipes touching it, then first it checks if there is one in the direction it was already going. Otherwise, it picks a random one. If there is nothing, it stops.

_Glass panes may also be used in place of glass blocks_

### Stained Glass Pipes 

If you use stained glass pipes, then the pipes don't mix with stained glass pipes of other colors even if they are touching.

Example:
![Exhibit A](https://i.imgur.com/WiOAyZW.png)
In this simple diagram, the contents of the left chest is being extracted to the right chest.
![Exhibit B](https://i.imgur.com/IAyEmTh.png)
Here is an example of a pipe system being looped. The hopper pulls out the content of the small chest to the large chests. The nearest chest (the bottom one) will first to be filled up, while the second chest (the top one) fills after the bottom one is full. The extractors pull the items to the small chest through the red pipe without conflicting and getting mixed with the blue pipe.