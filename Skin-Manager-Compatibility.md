Custom cars are fully compatible with the functionality of Skin Manager. SM will look for custom car skins in two different locations: within SkinManagerMod/Skins/, and inside of each custom car folder. For the first method, skins for a car with identifier "Foo" are placed inside SkinManagerMod/Skins/Foo/ (the identifier for a car is listed in car.json).

The second method looks for a Skins/ folder inside each custom car folder:

- DVCustomCarLoader
  - Cars
    - Custom_Car_Name
      - Skins
        - Your_Skin_Name_Here
          - a_texture.png
        - Another_Skin
          - a_texture.png