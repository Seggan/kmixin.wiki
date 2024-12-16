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
Ok, I'll admit it. I lied. The plugin does not generate *Java* code per se, it generates a Java *class file*. That means hat the Java output I'm showing you is simply the decompiled output of that class file. Anyway, you will notice that that `println` call is nowhere to be found. This is because the plugin generates code that simply forwards the arguments to the "real" function, which has been relocated into `mixin-impl`.

This forwarding poses a problem. The mixin injector usually optimizes away unused `CallbackInfo` objects. But it cannot do that here since it cannot confirm that our `respawn` function does not use the `CallbackInfo`. So in order to help the injector, KMixin allows you to omit the `CallbackInfo` parameter, like so:
```kotlin
// --- snip ---
@Inject(method = ["respawn"], at = [At("TAIL")])
private fun respawn() {
    println("Player respawned!")
}
```
The generated code will still have a `CallbackInfo` parameter, but it will be unused, allowing the injector to optimize it away, as well as getting rid of that annoying IDE inspection :stuck_out_tongue: 

