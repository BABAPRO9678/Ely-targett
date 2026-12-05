
plugins {
    id 'fabric-loom' version '1.14-SNAPSHOT'
}

version = '1.0.0'
group = 'com.elytarget'

base {
    archivesName = 'elytarget'
}

repositories {
    maven { url = 'https://maven.fabricmc.net/' }
    mavenCentral()
}

dependencies {
    minecraft 'com.mojang:minecraft:1.21.11'
    mappings 'net.fabricmc:yarn:1.21.11+build.4:v2'
    modImplementation 'net.fabricmc:fabric-loader:0.18.1'
    modImplementation 'net.fabricmc.fabric-api:fabric-api:0.139.4+1.21.11'
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

tasks.withType(JavaCompile).configureEach {
    options.release = 21
}

def javaSource = '''
package com.elytarget;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.rendering.v1.HudElementRegistry;
import net.fabricmc.fabric.api.client.rendering.v1.VanillaHudElements;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.gui.DrawContext;
import net.minecraft.entity.LivingEntity;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.util.Identifier;
import net.minecraft.util.hit.EntityHitResult;

public class ElyTarget implements ClientModInitializer {
    private static final Identifier HUD_ID =
        Identifier.of("elytarget", "target_hud");

    private float animatedHealth = 0;

    @Override
    public void onInitializeClient() {
        HudElementRegistry.attachElementAfter(
            VanillaHudElements.CHAT,
            HUD_ID,
            (context, tickCounter) -> render(context)
        );
    }

    private void render(DrawContext context) {
        MinecraftClient mc = MinecraftClient.getInstance();

        if (mc.player == null || mc.world == null) return;
        if (!(mc.crosshairTarget instanceof EntityHitResult hit)) return;
        if (!(hit.getEntity() instanceof LivingEntity target)) return;
        if (target == mc.player) return;

        int width = 180;
        int height = 64;
        int x = context.getScaledWindowWidth() / 2 - width / 2;
        int y = context.getScaledWindowHeight() / 2 + 35;

        context.fill(x, y, x + width, y + height, 0xEE101020);
        context.fill(x, y, x + width, y + 2, 0xFF00D9FF);
        context.fill(x, y + height - 2, x + width, y + height, 0xFF8A2BFF);

        context.drawText(mc.textRenderer, target.getName(),
            x + 10, y + 8, 0xFFFFFFFF, false);

        float health = target.getHealth();
        float maxHealth = Math.max(1, target.getMaxHealth());

        context.drawText(mc.textRenderer,
            String.format("%.1f / %.1f HP", health, maxHealth),
            x + 10, y + 22, 0xFF00FFAA, false);

        if (animatedHealth == 0) animatedHealth = health;
        animatedHealth += (health - animatedHealth) * 0.15f;

        int barX = x + 10;
        int barY = y + 40;
        int barWidth = width - 20;

        context.fill(barX, barY, barX + barWidth, barY + 8, 0xFF333333);

        float percent = Math.max(0, Math.min(1, animatedHealth / maxHealth));

        context.fill(barX, barY,
            barX + (int)(barWidth * percent), barY + 8, 0xFF00FFAA);

        if (target instanceof PlayerEntity) {
            String distance = String.format("%.1f m",
                mc.player.distanceTo(target));

            context.drawText(mc.textRenderer, distance,
                x + width - mc.textRenderer.getWidth(distance) - 10,
                y + 8, 0xFF00D9FF, false);
        }
    }
}
'''

tasks.register('generateModFiles') {
    doLast {
        def javaFile = file('src/main/java/com/elytarget/ElyTarget.java')
        javaFile.parentFile.mkdirs()
        javaFile.text = javaSource

        def modJson = file('src/main/resources/fabric.mod.json')
        modJson.parentFile.mkdirs()
        modJson.text = '''{
  "schemaVersion": 1,
  "id": "elytarget",
  "version": "1.0.0",
  "name": "Ely Target",
  "environment": "client",
  "entrypoints": {
    "client": ["com.elytarget.ElyTarget"]
  },
  "depends": {
    "fabricloader": ">=0.18.0",
    "minecraft": "1.21.11",
    "java": ">=21",
    "fabric-api": "*"
  }
}'''
    }
}

tasks.named('build') {
    dependsOn 'generateModFiles'
}
