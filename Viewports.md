(WIP)

A viewport is how the engine represents different off-screen framebuffers.
A viewport is associated to a `Camera`, and *can* be associated to a `Render::Graph` to do the rendering in the corresponding viewport.


The engine automatically create a viewport called the Main Viewport `Engine::getMainViewport()`. 

Outside of being used to present the final rendering output, the Main Viewport is also used to update different rendering systems when the `onFrame(const Render::Context&)` methods are called. For instance, Acceleration Structures are rebuilt, or the `Render::MaterialSystem` is updated.

## Note
The order in which viewports are rendered is not guaranteed.
*The only guarantee is that the Main Viewport is rendered **last**.*