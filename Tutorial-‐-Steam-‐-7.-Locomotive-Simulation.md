# 1. Simulation

We can now add the simulation. Using the wizard once again, we select the most relevant.

> [!NOTE]
> If you've been making a tank engine, then the simulation will contain the tender components in addition to the regular ones.

You might notice that in addition to the regular sim components, the wizard added a `Magic Shovelling Proxy` to the prefab. This is what makes shovelling from the HUD work, so leave it there.

Now let's go over the sim components we have, to remove what we don't need, and add others we do need. Once again, it's better to remove the components one at a time. Since the simulation is more complex, we should check the `Sim Connection Wizard` (there's a button to open it in the connections definition) to see what might be disconnected by the removal of some components. In this example, we're getting rid of the dynamo, so we check which connections it has:

<img alt="32 1-connection" src="https://github.com/user-attachments/assets/9856415d-5a25-43c7-91b3-2a91b489064e" />

This connection will be severed once we delete the dynamo, but that calculator (which simply adds the steam consumption of all sources together) will now have an extra entry. So we'll have to go in there and remove it. You may also realise that this calculator is where you can add more steam consumption sources for either appliances or even more steam engines.

<img alt="32 2-calculator" src="https://github.com/user-attachments/assets/1d9f88c9-3c53-4444-a024-87eb2dbc3d22" />

Also note that ports are not automatically removed from the "Neutral State Setters" of the `Base Controls Override Proxy`. The validator will warn you about it just in case. I will also remove the headlight decoder as this loco does not have headlights.

This locomotives features 2 independent injectors. We could simplify it and either make one unusable, or have both control the same port. It's a bit eh though, so let's instead use one of CCL's components that can double a control into 2 additive ones. We don't want to destroy connections the injector has however, so before deleting let's disable the automatic connection removal.

<img alt="33 3-auto_clear" src="https://github.com/user-attachments/assets/643207d9-9c6b-4f54-a0f8-5e146fcd6aa2" />

Now, we can delete the `External Control Definition Proxy` and add a `Doubled Control Definition`. Back in the connections definition, we can reenable the automatic removal. If you added it to the original object, it'll have kept the same ID as the original, so any ports that were the same still work.

You may notice that our new control now appears at the bottom of the list, and there may be a missing one where the original injector was. Since we want to preserve execution order, we could manually drag the entry to its old place, and remove the old one. CCL makes it easier with the "Auto Sort From Hierarchy" button at the top of the component, which will sort the execution order based on the order of the GameObjects themselves, and move any missing entries to the top so that they're easily visible.

At the bottom of the execution order, you may have noticed I left the 2 "lamp" components in. This is because they're not actually going to be physical lamps, they'll just be dummies for the HUD to read the lubrication status of the locomotive. This may often be the case on custom locos that don't have certain features physically, yet we should still warn the players through the HUD. Lubrication doesn't have its own indicator, so it'd be unfair to not show it in some way to comfort players.

The only thing left is adding the miscellaneous control ports, but we'll add them as needed when we get to the interactables. Let's validate the pack and see if anything is missing.

<img alt="33 4-validation" src="https://github.com/user-attachments/assets/a3f5c674-3c25-4f6c-92a8-634a92033047" />

We got 1 error that we'll take care of in the next section, and invalid connections for the injector. As it turns out, the port's name is slightly different, but we can just check in the list of connections and fix it in the dropdown. We also fix it in the neutral state setters.

<img alt="33 5-port_fix" src="https://github.com/user-attachments/assets/de3ea96f-abd2-463c-895f-aced2deadfea" />

Now, let's go over the various sim components.

### Components and Stats

To finalise the core simulation of the loco, we need to give the loco it's "real stats". We'll take this chance to understand the components a bit more too.

[`<< PREVIOUS STEP <<`](https://github.com/derail-valley-modding/custom-car-loader/wiki/Tutorial-%E2%80%90-Steam-%E2%80%90-6.-Locomotive-Prefab-Basics)