# Lifecycle
In order:
* [Initialisation](#initialisation)
    * [Engine initialisation](#engine-initialisation)
    * [Game initialisation](#game-initialisation)
    * [Main render graph generation](#main-render-graph-generation)
* [Main loop](#main-loop)
* [De-initialisation](#de-initialisation)

# Initialisation

## Engine initialisation
1. (If VR is enabled) OpenXR initialisation.
2. Vulkan initialisation: getting the physical device, create a logical device
3. Renderer initialisation: create raytracing, UI, GBuffer, Dear ImGui resources

## Game Initialisation
Game Initialisation happens when the constructor for your `Carrot::CarrotGame` subclass is called.
`explicit CarrotGame(Carrot::Engine& engine)`

It is *allowed* to create rendering resources, reading files and so on.

## Main render graph generation
At this point, the engine will create a render graph describing how the game is rendered. While this is done at initialisation, it is possible to modify this graph later.

# Main loop

1. Poll events
2. Tick the entire engine (& game) via 0.01666666s increments (60Hz)
3. Prepare rendering. Calls `CarrotGame::onFrame(Carrot::Render::Context)`
4. Record the main command buffer (sent to Vulkan later) by executing the main render graph. Calls `CarrotGame::recordGBufferPass(vk::RenderPass pass, Carrot::Render::Context renderContext, vk::CommandBuffer& commands)`
5. Send the recorded command buffer to Vulkan and trigger rendering on the GPU.

# De-initialisation
The engine de-initialises when the destructor of `Carrot::Engine` is reached. This will first call `virtual Carrot::~CarrotGame()` before anything else, and you can cleanup your game there.