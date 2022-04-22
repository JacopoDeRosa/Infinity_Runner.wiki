# About Map Generation

## Memory fragmentation
Unity has a good [documentation page](https://docs.unity3d.com/Manual/performance-managed-memory.html) on Memory Fragmentation so I will be taking inspiration from some of their diagrams.

When a new object is Instantiated in unity a slot in the memory heap is reserved for it.
![Memory Assignment 1](https://user-images.githubusercontent.com/71598585/164651587-9eabcb13-2efe-4708-a483-785cda602add.png)

Should there not be enough space for the new object the heap will expand. 

When an object is destroyed the unity garbage collector will unload it from the heap, unity’s [GC system](https://docs.unity3d.com/Manual/performance-garbage-collection-best-practices.html#reusablepools) is non compacting meaning that when GC.Collect() is called holes will be left in the memory heap.
![Memory Assignment 2](https://user-images.githubusercontent.com/71598585/164652639-3ef2e750-431d-4772-8d0c-726c404853c6.png)

When a new object needs to be assigned to the heap it will assigned to next available space large enough for it meaning that these tiny holes can lead to some major memory loss

![Memory Assignment 3](https://user-images.githubusercontent.com/71598585/164662985-db8bf707-2841-477f-9900-f5d4e902b493.png)

To avoid this type of memory fragmentation, especially on mobile, object pooling is used, all necessary objects will be placed in the scene and loaded immediately and instead of destroying and re-instantiating them they will be disabled and recycled, like for example the map chunks, without instantiating any unnecessary objects at runtime.

## Map Chunks

Map chunks contain all the necessary gameobjects for the chunk to be initialized, from decorations to building to pickups all is already instantiated inside of the chunk, when a chunk is recycled its reset function is called and all the non essential GameObjects are disabled meaning they will not be impacting the render thread.


## Setting Started Chunks
The [Object Pool Pattern](https://en.wikipedia.org/wiki/Object_pool_pattern#:~:text=The%20object%20pool%20pattern%20is,operations%20on%20the%20returned%20object.) in unity requires all the starting objects assigned to the pool in a serialized collection. In the case of the Map Generator class this collection is called All Chunks and is an array of Map Chunks.
On Start the Game Map takes all of the chunks and places in a [Queue](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.queue-1?view=net-6.0) from which they are dequeued when they need to be initialized and queued again when they are recycled.

## Chunk Recycling

In order for a chunk to get back in the pool it needs to perform a full cycle. 
Chunks are initiated at a position chosen in the inspector and are added to the collection of moving chunks, every frame these chunks are moved and when a chunk goes over the maximum Z position it gets Recycled, when a chunk gets recycled its Reset method is called and all non essential objects are deactivated, after that the chunk is queued once again waiting to be of use in the pool, a queue is used for inactive chunks because of its nature as a collection allowing us to get a chunk and take it out of the collection with one operation, a [Stack](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.stack-1?view=net-6.0) could have been a good alternative however the queue’s [FIFO](https://www.geeksforgeeks.org/fifo-first-in-first-out-approach-in-programming/) system allows us to use all available chunks instead of just cycling through the first chunks to be activated.

## Moving Chunks

When a chunk is taken out of the queue it is placed in a List of active chunks, each update the chunks in the list are moved and checked for their Z position, if the Z position is lower than the provided minimum Z the chunk is marked for Recycle and is recycled outside of the foreach loop that handles chunk movement, since collections should not be modified in loops in c#.

## Map Prewarming

During Prewarming the map generator enterers a loop for the duration of one frame, during this loop it dequeues the chunks using the same function as with the regular chunk recycling however in this case once a chunk is spawned it moves by i which is the float variable of the loop, i is increased by chunkLength, then another chunk is spawned and the loop repeats as long as i is lower than the chunk spawn position.

## Decorations

A separate class called Map Decorator handles the decorations, when a new chunk is initiated the Map Generator Invokes the onChunkInit event, the Map Decorator Listens for this event and initializes the current chunk’s decorations, it uses a timer to instantiate the lights and a randomizer to initialize the buildings.








