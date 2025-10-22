# Career Manager

To add a career manager, it must be placed under an object named `[persistent interior]`, which is itself in the main prefab of your vehicle.

<img width="148" height="42" alt="image" src="https://github.com/user-attachments/assets/413af715-fc65-47b2-9e53-5a3b91a96c76" />

The career manager itself is just an empty script, and a preview of the model will be drawn.

<img width="773" height="469" alt="image" src="https://github.com/user-attachments/assets/a0465aee-eaa1-42a8-832e-6f7920760c13" />

# Job Trash Bin

This one can be placed on either the interior or interactables. Just like the career manager, it is an empty script that draws a preview of the model.

# Bed

A bed can be created from the context menu at `CCL > Add Bed`. This will create the necessary setup.

The pillow should be placed where the player's head will be during sleep, and the `Highlight Tag Proxy` script should be filled with your bed mesh. Adjust the collider to match the top of the bed too.