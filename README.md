package com.lumina.client;

import com.lumina.client.gui.ClickGuiScreen;
import com.lumina.client.module.ModuleManager;
import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.fabricmc.fabric.api.client.rendering.v1.HudRenderCallback;
import net.fabricmc.fabric.api.event.player.AttackEntityCallback;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.option.KeyBinding;
import net.minecraft.client.util.InputUtil;
import net.minecraft.util.ActionResult;
import org.lwjgl.glfw.GLFW;

/**
 * Lumina Client — чисто косметический клиентский мод.
 *
 * Что внутри: кастомный HUD, декоративные партиклы вокруг себя,
 * визуальный kill-эффект (партиклы+звук) после убийства.
 *
 * Чего НЕТ и не будет: ESP/wallhack, chams, увеличенный hitbox,
 * killaura, x-ray и любые модули, дающие нечестное преимущество
 * над другими игроками или обходящие защиту серверов (anticheat).
 */
public class LuminaClient implements ClientModInitializer {

    public static final String MOD_ID = "lumina-client";
    public static ModuleManager moduleManager;

    private static KeyBinding openMenuKey;

    @Override
    public void onInitializeClient() {
        moduleManager = new ModuleManager();

        openMenuKey = KeyBindingHelper.registerKeyBinding(new KeyBinding(
                "key.lumina-client.open_menu",
                InputUtil.Type.KEYSYM,
                GLFW.GLFW_KEY_RIGHT_SHIFT,
                "key.categories.lumina-client"
        ));

        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            while (openMenuKey.wasPressed()) {
                client.setScreen(new ClickGuiScreen());
            }
            moduleManager.tick(client);
        });

        HudRenderCallback.EVENT.register((drawContext, tickCounter) ->
                moduleManager.renderHud(drawContext, MinecraftClient.getInstance()));

        // Фиксируем, по кому ударил игрок — нужно только для косметического
        // kill-эффекта (партиклы после смерти цели). Никак не влияет на урон,
        // хитбоксы или попадания.
        AttackEntityCallback.EVENT.register((player, world, hand, entity, hitResult) -> {
            moduleManager.onAttack(entity);
            return ActionResult.PASS;
        });
    }
}
