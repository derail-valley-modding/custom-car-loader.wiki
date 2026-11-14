Audio is the final component to make a locomotive truly alive. In the case of steam engines, we have the benefit of being able to adapt the game's audio to any custom locomotive without any difficulty, as most sound effects are just variants of steam sounds, and the chuffing is made to be adaptable to most setups. Let's start by creating a new empty prefab, and linking it in locomotive's car type.

> [!NOTE]
> Audio is per car *type*, not per livery.

# 1. Base Game Audio

CCL will automatically add the wheel sounds to anything it exports automatically. This include the rolling sound, wheelslip, and braking. If there is a brake valve, that sound will also be automatically added, so applying independent/train brakes will play audio without any setup from mod creators. This means that we don't need to do anything for the tender.

The previous things apply to the locomotive too of course, but since we have a prefab, we have more freedom to adjust them. So let's start by adding a `Vehicle Audio Controller` to the root of the prefab.

> [!NOTE]
> All fields there are optional. If left empty, the default positions will be used (bogies for the wheels, origin for the others).

On a steam locomotive, we usually don't have the normal bogies. Instead, it is recommended to set the wheels to the left and right wheel set, rather than the bogies. So let's create 2 empty objects and place them slightly above where our middle drivers touch the rails. It doesn't matter whether 1 or 2 is left or right, just that we can only have 2.

The brake cylinder exhaust is where the air leaves the brake system. The brake airflow meanwhile, should be placed where you brake stand is, and is where the air flowing (like when refilling the brakes) plays.

After this, let's add a new child, and name it `[sim] Engine`. This is where we'll add the rest of the audio.

### Audio Copies

These are the simplest audio objects you can have. For each audio you want, you should add a child to that `[sim] Engine` object. Let's see which audios we can add quickly:

* Coal Dump
* Fire
* Firebox Wind (air flow through the firebox)
* Sand
* Safety Valve
* Blowdown
* Steam Chest Admission
* Cracked Cylinder
* Injector
* Valve Gear (mechanism, damaged and no oil)
* Crownsheet
* Dynamo
* Compressor
* Lubricator

We use the `Copy Vanilla Audio System` component to, quite literally, copy the audio system from the game. We just select which one we need, and then select the ports. It can be used for whistles and bells too, but usually those are the ones you want to change to custom the most.

<img alt="43 1-copy_audio" src="https://github.com/user-attachments/assets/13e62eba-01b9-4cf6-af38-8ea00eee014d" />

> [!NOTE]
> You will get the following warning in the console: `Enum VanillaAudioSystem has multiple entries with the same display name, this prevents selection in EnumPopup.`
>
> It is safe to ignore it, as it is the effect of a limitation of the editor.

Some options will have a section for audio source positions. This is because the system itself is made up of multiple audio sources, and you can position each one individually. If you leave them empty, they will play where the copier is.

### Cylinder Cocks

For the cylinder cocks, we require special setup, to ensure they remain synchronised with the physics. For each cylinder, we add a child, and just use the `Copy Vanilla Audio System` to get the cylinder cock audio.

### Chuffs

The chuff setup is extremely complex, if done manually. There will be an overview below about it, but here we will instead use the `Copy Chuff System` component. This is instead just linking ports, and will work with most locomotives (even with more than 2 cylinders).

# 2. Custom Audio

To use custom audio, we 3 things: the audio definition, the port reader, and the layers. The first one, the `Layered Audio Proxy`, is what holds it all together, and sets the basic settings. Layers can override these individually. The `Layered Audio Port Reader` lets the simulation control the audio, the same way we have control or indicator readers. It also lets you map a value from the simulation into one more suited for the audio without requiring more sim components or big math.

<img alt="44 1-layered_audio" src="https://github.com/user-attachments/assets/734ea9a3-325e-4399-9774-7aa631904678" />

Now, we can add the audio layers, using the button in the layered audio. This will create a child a with the `Audio Layer Proxy` (which will have the settings), the audio source that plays it, and a `Doppler Proxy`. That last one is required for the audio to pitch up and down when it approaches or goes away from the camera, so leave it there. In the previous section, where there were optional fields for the audio source positions, it was because of these layers.

Now, to prepare the whistle, I want to use at least 2 layers: one for the steam sound effect, and another for the whistle itself. This way, I can make the steam sound start before the whistle itself, and give it different range properties, so that it is only heard closer to the locomotive. For the steam sound, I'll use a sound grabber on the audio source to get the one from the base game.

<img alt="44 2-steam_layer" src="https://github.com/user-attachments/assets/0493b350-15f2-4d57-8aa0-cc5e516fb9df" />

The steam has a volume spike before fading out and rising again. This will make it sound before the whistle itself, then lowers so that the whistle is heard, and gets boosted once more to show the full force of steam.

For the whistle itself, I want it to start playing just after the steam does, and it is a stronger volume raise. This audio source also has a much larger range than the steam, so it'll be heard from further away.

<img alt="44 3-chime_layer" src="https://github.com/user-attachments/assets/1a0d81a2-6ae7-4f6a-8f1e-9fac5859a011" />

It also features a pitch curve, so a weaker whistle will sound lower pitched than a full blast one.

> [!WARNING]
> DV does not support ambisonic audio. If you use it, be prepared for errors in the log.

### Custom Chuffs

To setup custom chuffs, we have the `Chuff Clips Sim Reader Proxy`. This is a rather large component which expects a lot of different sound clips. We need:

* Chuff clips: these are individual chuff clips that play at lower speeds, so we can afford individual sound effects. They are divided into low, medium and high pressure versions.
* Water chuff clips: similar to the chuffs, but these are played when there is water in the cylinders.
* Ash chuff clips: ditto, but this time used when ashes are being sucked (reversed reverser).
* Chuff/water/ash loops: because playing individual sound clips for every single chuff overwhelms the audio engine, you must fall back to a looping sound. These should have 4 beats per loop, and you can configure at which frequency they should play.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-9.-HUD,-Cab-and-Particles)