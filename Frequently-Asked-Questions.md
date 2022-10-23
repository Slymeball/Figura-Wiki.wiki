# The Unofficial (Rewritten) Figura FAQ

> **:information_source: Note**  
> This FAQ only features questions and answers relating to the rewrite of Figura.

## General Questions

### Where can I download Figura?

As of the last update of this page, the rewrite of Figura is only available through the Discord server. To access it, [join the Discord server](https://discord.gg/ekHGHcH8Af), click on the [#:sparkler:丨releases](https://discord.com/channels/805969743466332191/959863825581101116) channel, and click on the latest download.

If you would like to make sure that you never miss an update to Figura, you can turn on release pings by clicking on the [:book:丨roles](https://discord.com/channels/805969743466332191/956623772352389120) channel, scrolling up to the "Miscellaneous" embed, and reacting with both :bookmark: and :eyes: for full releases and pre-releases respectively.

### Where can I find avatars to download and use?

To find pre-release specific avatars, you can click on the [#:test_tube:丨rewrite-avatars](https://discord.com/channels/805969743466332191/976527692549726258) channel in the [Discord server](https://discord.gg/ekHGHcH8Af) and browse the avatars shown in there.

Some creators would like for their creations to be visible but not downloadable. For instance, it may be a commission work and the commissioner wishes for their product to be private, or the avatar may be of an OC which the creator would not like to share the download of. This is okay and allowed. Try looking for one that supplies a ZIP file with the showcase.

A better way of finding Figura avatars is coming soon to the rewrite. This involves an avatar browser that can be accessed in-game.

### Why isn't Optifine/Optifabric not working?

Figura ***does not*** support Optifine due to its closed-source nature and overall uncompatable rendering engine. Instead, [try some alternatives](https://lambdaurora.dev/optifine_alternatives/).

## Modeling Questions

<!-- todo: get toast's help with this, he seems like the kind of person who knows about modeling -->

### How do I make my avatar glow?

Although you cannot make your avatar use the [Glowing effect](https://minecraft.fandom.com/wiki/Glowing) using Figura, you *can* give it an emission texture.

There are two ways to give an avatar an emission texture. You can either set the name of a texture to `%texturename%_e` where `%texturename%` is the name of a non-emissive texture or you can right click on a texture, enter the "Render Mode" menu, and set the type to Emissive.

## Scripting Questions

### How do I hide the player model?

To put it simply, you can disable everything (player, armor, cape, elytra, and held items) by inserting the following into a script.

```lua
vanilla_model.ALL:setVisible(false)
```

To disable a whole group of objects, use one of the commands below.

```lua
vanilla_model.PLAYER:setVisible(false) -- Player Model
vanilla_model.INNER_LAYER:setVisible(false) -- Player Model: Inner Layer
vanilla_model.OUTER_LAYER:setVisible(false) -- Player Model: Outer Layer

vanilla_model.ARMOR:setVisible(false) -- Armor
vanilla_model.CAPE:setVisible(false) -- Cape
vanilla_model.ELYTRA:setVisible(false) -- Elytra
vanilla_model.HELD_ITEMS:setVisible(false) -- Held Items
```

If you would like even more control, check the list of vanilla model objects by typing `/figura run printTable(vanilla_model)` into Minecraft. This way, you can see every cube and part that makes up the default model and you can insert it into your script.

### Where can I find official documentation for Figura's scripting?

Figura actually provides a documentation command in-game! Just type `/figura docs` and let auto-completion help you find your code inquiries.

Instead of launching the game every time you want to get a result, you can type `/docs` into the [#bot-junk](https://discord.com/channels/805969743466332191/824741434078396468) channel on the [Discord server](https://discord.gg/ekHGHcH8Af). Although it may be clunkier, it works well in support scenarios.

If you would like something that implements directly into Visual Studio Code, Manuel_ provides a Figura extension with built-in documentation. You can download it on the VSC marketplace using the built-in extensions tab or by using [this link](https://marketplace.visualstudio.com/items?itemName=Manuel-Underscore.figura).

A community member with the name applejuice has an online webpage that delivers the content from the in-game documentation and places it in an easier to read format. You can find it at <https://applejuiceyy.github.io/figs/>

### How can I get support?

You can ask a question at any time through the [#:grey_question:丨figura-hellp Forum](https://discord.com/channels/805969743466332191/1019675294237466734) (yes, it is spelt hellp) in the [Discord server](https://discord.gg/ekHGHcH8Af). People are usually on stand-by and can help you with any issue you have.

Alternatively, you can request an avatar, script, model, or texture using the [#💌丨avatar-requests](https://discord.com/channels/805969743466332191/880450932247261215) channel. People fill requests out of their own free time and will, so please do not rush them and please be grateful of their work. 