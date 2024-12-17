Welcome to the KMixin crash course!

## Basic Mixin
```kotlin
@file:JvmName("LocalPlayerMixin")
@file:Mixin(LocalPlayer::class)

package com.example.mixin

import net.minecraft.client.player.LocalPlayer
import org.spongepowered.asm.mixin.Mixin
import org.spongepowered.asm.mixin.injection.At
import org.spongepowered.asm.mixin.injection.Inject

@Inject(method = ["respawn"], at = [At("TAIL")])
private fun respawn(ci: CallbackInfo) {
    println("Player respawned!")
}
```
Here we immediately notice some differences from Java mixins; instead of creating a mixin *class*, we create a mixin *file*. At the top we have our first annotation: `@file:JvmName("LocalPlayerMixin")`. In Kotlin, you can annotate files as well as classes. This annotation simply tells the compiler to generate the classfile corresponding to the file with the name `LocalPlayerMixin` (assuming the file is named `LocalPlayerMixin.kt`, the compiler would otherwise generate a classfile called `LocalPlayerMixinKt`). Next, we come to the `Mixin` annotation. I'm not going to explain the ins and outs of mixins, there's plenty of other places to learn on the internet.

After that follow the package declaration and imports, then we get to the juicy stuff. This is a standard `@Inject`, injecting into the end of the `respawn` method. All Kotlin mixin methods *have* to be `private` standalone functions. Let us take a look at the generated Java code:

```java
@Mixin({LocalPlayer.class})
public final class LocalPlayerMixin {
    @Inject(
        method = {"respawn"},
        at = {@At("TAIL")}
    )
    private static final void respawn(CallbackInfo var0) {
        com.example.mixin-impl.LocalPlayerMixin.respawn(var0);
    }
}
```
Ok, I'll admit it. I lied. The plugin does not generate *Java* code per se, it generates a Java *class file*. That means that the Java output I'm showing you is simply the decompiled output of that class file. Anyway, you will notice that that `println` call is nowhere to be found. This is because the plugin generates code that simply forwards the arguments to the "real" function, which has been relocated into `mixin-impl`.

This forwarding poses a problem. The mixin injector usually optimizes away unused `CallbackInfo` objects. But it cannot do that here since it cannot confirm that our `respawn` function does not use the `CallbackInfo`. So in order to help the injector, KMixin allows you to omit the `CallbackInfo` parameter, like so:
```kotlin
// --- snip ---
@Inject(method = ["respawn"], at = [At("TAIL")])
private fun respawn() {
    println("Player respawned!")
}
```
The generated code will still have a `CallbackInfo` parameter, but it will be unused, allowing the injector to optimize it away, as well as getting rid of that annoying IDE inspection :stuck_out_tongue: 

## Injecting into returns

Sponge also provides a `CallbackInfoReturnable` for functions which return stuff. You can use the standard method:
```kotlin
@file:JvmName("FontMixin")
@file:Mixin(Font::class)

package com.example.mixin

import net.minecraft.client.gui.Font
import org.spongepowered.asm.mixin.Mixin
import org.spongepowered.asm.mixin.injection.At
import org.spongepowered.asm.mixin.injection.Inject

@Inject(method = ["adjustColor"], at = [At("RETURN")], cancellable = true)
private fun modifyAlpha(cir: CallbackInfoReturnable<Int>) {
    // stuff goes here
}
```

However, for optimization reasons, KMixin also allows you to simply give a return type to your mixin method, and it will automatically add it to your generated Java wrapper:
```kotlin
// -- snip ---
@Inject(method = ["adjustColor"], at = [At("RETURN")], cancellable = true)
private fun modifyAlpha(argb: Int): Int {
    // does anyone actually notice these
}
```

Generated Java code:
```java
@Mixin({Font.class})
public final class FontMixin {
    @Inject(
        method = {"adjustColor"},
        at = {@At("RETURN")},
        cancellable = true
    )
    private static final void modifyAlpha(CallbackInfoReturnable var0) {
        // the return value is automatically boxed, the decompiler just doesn't show it
        var0.setReturnValue(com.example.mixin-impl.FontMixin.modifyAlpha(var0.getReturnValueI()));
    }
}
```

## Accessors
Fortunately for us, accessor interfaces need little modification to work in Kotlin.
```kotlin
package com.example.mixin

import net.minecraft.client.gui.components.AbstractWidget
import org.spongepowered.asm.mixin.Mixin
import org.spongepowered.asm.mixin.gen.Accessor

@Mixin(AbstractWidget::class)
interface AbstractWidgetAccessor {

    @get:Accessor
    @set:Accessor
    var alpha: Float
}
```

The generated Java code is trivial:
```java
@Mixin({AbstractWidget.class})
public interface AbstractWidgetAccessor {
    @Accessor
    float getAlpha();

    @Accessor
    void setAlpha(float var1);
}
```

As a quality of life feature, any receiver arguments on a mixin method will automatically have the mixin's `this` cast to the receiver type. This is very useful in working with accessor interfaces:
```kotlin
@file:JvmName("AbstractWidgetMixin")
@file:Mixin(AbstractWidget::class)

package com.example.mixin

import net.minecraft.client.gui.components.AbstractWidget
import org.spongepowered.asm.mixin.Mixin
import org.spongepowered.asm.mixin.injection.At
import org.spongepowered.asm.mixin.injection.Inject

private var oldAlpha = 0f

@Inject(method = ["render"], at = [At("HEAD")])
private fun AbstractWidgetAccessor.startRender() {
    println("Alpha: " + this.alpha)
}
```

The generated Java casts `this` to `AbstractWidgetAccessor`:
```java
@Mixin({AbstractWidget.class})
public final class AbstractWidgetMixin {
    @Inject(
        method = {"render"},
        at = {@At("HEAD")}
    )
    private final void startRender(CallbackInfo var1) {
        com.example.mixin-impl.AbstractWidgetMixin.startRender((AbstractWidgetAccessor)this);
    }
}
```

## Redirectors
Redirectors are simple:
```kotlin
@file:JvmName("GameRendererMixin")
@file:Mixin(GameRenderer::class)

package com.example.mixin

import net.minecraft.client.renderer.GameRenderer
import net.minecraft.world.entity.LivingEntity
import org.spongepowered.asm.mixin.Mixin
import org.spongepowered.asm.mixin.injection.At
import org.spongepowered.asm.mixin.injection.Redirect

@Redirect(
    method = ["getFov"],
    at = At(value = "INVOKE", target = "Lnet/minecraft/world/entity/LivingEntity;isDeadOrDying()Z")
)
@Suppress("unused")
private fun cancelZoomOnDeath(entity: LivingEntity): Boolean {
    return false
}
```

## Inline mixins
Sometimes, for reasons, you may want the plugin to *not* generate a wrapper and instead copy the entire mixin verbatim. To do this, simply add an `inline` modifier to the method. **THIS COPIES THE ENTIRE METHOD, KOTLIN CODE AND ALL, INTO THE JAVA MIXIN. THIS WILL HAVE A TENDENCY TO BREAK ANYTHING AND EVERYTHING FOR ALL BUT THE SIMPLEST OF MIXINS. YOU HAVE BEEN WARNED.**
```kotlin
@Inject(
    method = ["bobHurt"],
    at = [At(
        value = "FIELD",
        target = "Lnet/minecraft/world/entity/LivingEntity;deathTime:I",
        shift = At.Shift.BEFORE
    )],
    cancellable = true
)
private inline fun cancelDeathTilt(ci: CallbackInfo) {
    ci.cancel()
}
```
In this case, the method was inlined in order for the `CallbackInfo` to be optimized away. 