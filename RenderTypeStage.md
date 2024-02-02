# Render Type Stages

New `RenderStateShard` can be added to any `RenderType` using `RenderTypeStageRegistry`. This allows fully custom or
vanilla render type shards to be added to anything.

### Example

```java
import foundry.veil.api.client.render.RenderTypeStageRegistry;
import net.minecraft.client.renderer.GameRenderer;
import net.minecraft.client.renderer.RenderStateShard;
import net.minecraft.client.renderer.RenderType;

public class CoolMod {

    public static void initClient() {
        // This adds arbitrary code to setup/clear for the solid render type
        RenderTypeStageRegistry.addStage(RenderType.solid(), new RenderStateShard("coolmod:debug", () -> System.out.println("Setting up solid blocks"), () -> System.out.println("Clearing up solid blocks")) {
        });

        // Regular states can be added too
        RenderTypeStageRegistry.addStage(RenderType.cutout(), RenderType.TRANSLUCENT_TARGET);

        // This adds the particle shader to all render types that don't define a shader
        RenderTypeStageRegistry.addGenericStage(renderType -> renderType.state().shaderState == RenderType.NO_SHADER, new RenderStateShard.ShaderStateShard(GameRenderer::getParticleShader));

        // Other mods can also have their render types modified if a string is used
        RenderTypeStageRegistry.addStage("coolmod:custom_render_type", RenderType.TRANSLUCENT_TARGET);
    }
}
```

# Fixed Buffers

Vanilla Minecraft uses a small set of "fixed" buffers when rendering to allow multiple things to be put into render
buffers at the same time. However, these buffers are hardcoded and must be finished manually or else they will draw at
the wrong time.

Veil adds `VeilRegisterFixedBuffersEvent` to allow render types to be added to the fixed buffer map. The stage defined
is used to automatically end the batch when a specific render stage has passed.

### Example

```java
import foundry.veil.api.event.VeilRenderLevelStageEvent;
import foundry.veil.platform.services.VeilEventPlatform;

public class RenderingClass {

    private static final RenderType CUSTOM_RENDER_TYPE = ...;
    private static final RenderType COOL_CUSTOM_RENDER_TYPE = ...;

    public static void init() {
        VeilEventPlatform.INSTANCE.onVeilRegisterFixedBuffers(registry -> {
            // This will make it so anything using this render type will be batched together and drawn after particles
            registry.registerFixedBuffer(VeilRenderLevelStageEvent.Stage.AFTER_PARTICLES, CUSTOM_RENDER_TYPE);

            // This will register the render type as a fixed buffer, but will not end it
            // It is up to the programmer to finish this render type when it needs to finish
            registry.registerFixedBuffer(null, COOL_CUSTOM_RENDER_TYPE);
        });
    }
}
```

# Level Stage Rendering

Veil implements the `RenderLevelStageEvent` for Fabric, but custom stage registration is not supported. This should be
used as a last-resort to draw things that must be drawn at a specific time (for example, transparency). Fixed buffers
should cover most cases.
### Example

```java
import com.mojang.blaze3d.vertex.VertexConsumer;
import foundry.veil.api.event.VeilRenderLevelStageEvent;
import foundry.veil.platform.services.VeilEventPlatform;

public class RenderingClass {

    private static final RenderType CUSTOM_RENDER_TYPE = ...;
    private static final RenderType COOL_CUSTOM_RENDER_TYPE = ...;

    public static void init() {
        // This will draw custom things after particles have drawn
        VeilEventPlatform.INSTANCE.onVeilRenderTypeStageRender((stage, levelRenderer, bufferSource, poseStack, projectionMatrix, renderTick, partialTicks, camera, frustum) -> {
            if (stage == VeilRenderLevelStageEvent.Stage.AFTER_SKY) {
                VertexConsumer builder = bufferSource.getBuffer(CUSTOM_RENDER_TYPE);
                // Draw things
                // don't end buffer because it's a fixed buffer. It will be automatically finished after particles
            } else if (stage == VeilRenderLevelStageEvent.Stage.AFTER_PARTICLES) {
                VertexConsumer builder = bufferSource.getBuffer(COOL_CUSTOM_RENDER_TYPE);
                // Draw things
                // End buffer because it is not a fixed buffer
                bufferSource.endBatch(COOL_CUSTOM_RENDER_TYPE);
            }
        });
        
        // Fixed buffers and arbitrary drawing can be combined
        // Buffers defined to end after a specific event will always finish after the event fires
        VeilEventPlatform.INSTANCE.onVeilRegisterFixedBuffers(registry -> {
            // Fixed buffers can also be used to allow arbitrary drawing without ending the buffer
            registry.registerFixedBuffer(VeilRenderLevelStageEvent.Stage.AFTER_PARTICLES, CUSTOM_RENDER_TYPE);
        });
    }
}
```