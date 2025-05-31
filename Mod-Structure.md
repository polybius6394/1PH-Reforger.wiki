The mod structure we use is a little complicated at first glance, but here's the jist of it:

We try to keep our mod structure as modular as possible, so we will rarely load every in-house mod at once - we only load what we need.

In general, our mods fall into three categories;

- **Core mods**. These contain all of the small tweaks and universal changes/equipment/scripts/whatever for an entire modpack. As an example, we use 1PH - Core to add green tracers to Soviet ammunition, and to have unmarked ALICE webbing as a resource for other mods. These have no in-house dependencies.
- **Faction mods**. These contain all of the unique equipment, prefabs, configs, etc. for a specific faction. For example, 1PH - Corbec has a bunch of equipment in Corbequais Tigerstripe, faction configs to add the Corbequais Legions faction, etc. These rely on core mods, and occasionally other faction mods.
- **Campaign mods**. These are unique to specific campaigns, and contain the world files, small campaign-related tweaks, etc. for a specific set of missions. Ex: 1PH - Democracy's Sentinel (legacy) made small tweaks to the FIA faction to give them slightly different equipment, and modified certain vehicles to be up-armored specifically for that campaign. These will almost always rely on in-house faction mods, which also means they rely on core mods.

Any of these may also rely on third-party addons, such as RHS: Status Quo, for content. Generally, we try to keep as much content as possible in-house, so that we can edit it the way we like, and to prevent others from tampering with it at bad times (we've had a few bad experiences with last-minute updates).

In general, the lower in the in-house structure one of our mods is, the smaller the third party dependencies get. A core mod may have one or two big dependencies, but a campaign mod may have five very small ones - it varies.

Confused? Here's an example chart. Anything in blue is an in-house mod, green is vanilla, and red is a third-party (workshop) mod.

![Untitled-1](https://github.com/user-attachments/assets/83fcedd6-030b-4f47-acbe-958530af9e94)

There are about a billion reasons we do things this way, and while I could type up an entire essay as to why we do things this way, my hands are already getting tired. If you're confused or have questions, reach out to me (poly) or any of the other contributors, and we can talk about it.