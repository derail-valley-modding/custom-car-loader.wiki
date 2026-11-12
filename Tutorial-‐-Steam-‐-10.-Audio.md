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
* Lubricator

We use the `Copy Vanilla Audio System` component to, quite literally, copy the audio system from the game. We just select which one we need, and then select the ports.

<img alt="43 1-copy_audio" src="https://github.com/user-attachments/assets/7e796b4b-7869-4485-8a35-191d531a3289" />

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

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-9.-HUD,-Cab-and-Particles)