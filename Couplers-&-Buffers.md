# Default Buffer Models
Dummy coupler/buffer rigs are provided in the car template. These must stay at X=0.0 and Y=1.05 (to align with other cars), and then should be aligned to the ends of your model along the Z axis. Once aligned, you should delete the children under `[coupler_rig_front]` and `[coupler_rig_rear]`, leaving just the parents. This will save file size when you export your car later, but it won't harm anything if you leave the dummy visual parts of the coupler rig in your model.

<details>
<summary>Vanilla buffer models</summary>

<table width="100%">
  <thead><tr>
    <th width="33%">Buffer02</th>
    <th width="33%">Buffer03</th>
    <th width="33%">Buffer04</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/8a9bfc8c-b34a-4bc1-9fa0-fa6f4e5b7d39"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/46629a7f-f43e-4fd5-bbea-935de7441cd3"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/4675762a-f55b-4004-b489-e7e69f3d196a"/></td>
  </tr>
  <tr>
    <td><ul>
      <li>Boxcar</li>
    </ul></td>
    <td><ul>
      <li>Stock</li>
      <li>DE2</li>
      <li>DH4</li>
      <li>DM3</li>
    </ul></td>
    <td><ul>
      <li>Gondola</li>
      <li>S060</li>
    </ul></td>
  </tr></tbody>
</table>

<table>
  <thead><tr>
    <th width="33%">Buffer05</th>
    <th width="33%">Buffer06</th>
    <th width="33%">Buffer07</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/579a0eb7-a633-45f7-885a-18a3428ce3b9"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/280c1663-bae4-47e2-b224-fa4d47c90793"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/cd798913-cfa5-4f35-9c4e-10c5f56fb99e"/></td>
  </tr>
  <tr>
    <td><ul>
      <li>DE6</li>
      <li>DE6 Slug</li>
      <li>BE2 (Microshunter)</li>
    </ul></td>
    <td><ul>
      <li>Boxcar Military</li>
      <li>Refrigerator</li>
    </ul></td>
    <td><ul>
      <li>Caboose</li>
      <li>Tank</li>
      <li>Short Tank</li>
    </ul></td>
  </tr></tbody>
</table>

<table>
  <thead><tr>
    <th width="50%">Buffer08</th>
    <th width="50%">Buffer09</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/69b49cb1-bbb5-4059-ab27-3171c6f15423"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/de52d9e3-4bed-491d-863f-9e712fad50b8"/></td>
  </tr>
  <tr>
    <td><ul>
      <li>Passenger</li>
    </ul></td>
    <td><ul>
      <li>Autorack</li>
      <li>Flatbed</li>
      <li>Flatbed Military</li>
      <li>Flatbed Stakes</li>
      <li>Hopper</li>
      <li>Nuclear Flask</li>
    </ul></td>
  </tr></tbody>
</table>

<table>
  <thead><tr>
    <th width="50%">S282A</th>
    <th width="50%">S282B</th>
  </tr></thead>
  <tbody><tr>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/5095a023-db32-4f04-b4e9-65efc9b47e7f"/></td>
    <td><img src="https://github.com/derail-valley-modding/custom-car-loader/assets/9304724/b2cd6827-828a-4389-9348-f4e1233313ec"/></td>
  </tr>
  <tr>
    <td><ul>
      <li>S282A (only front side)</li>
    </ul></td>
    <td><ul>
      <li>S282B (only rear side)</li>
    </ul></td>
  </tr></tbody>
</table>

</details>

![Coupler Rig Alignment](https://foxden.cc/static/derail_valley/CCL/coupler_rig.png)

> [!IMPORTANT]
> The coupler rigs *must* be part of your car prefab and *must* have the names `[coupler_rig_front]` and `[coupler_rig_rear]`. As usual, the "front" side of the model is in the +Z direction.

> [!NOTE]
> The buffer stems are not included in the vanilla models, as they have set positions that cannot be changed. You must provide your own stems.

# Custom Buffer Models
The models of the buffer pads (the spring-loaded mushroom-shaped plates) are replaceable by the modder. These objects are the Buffer_FL, Buffer_RR etc. transforms under [coupler_rig_front] and [coupler_rig_rear]. The meshes on these can be replaced with your own, but make sure to keep the original names (and check that there are no trailing spaces) as the CCL loader expects to find the buffers by name. Don't forget to set the buffer dropdown to "Custom".

![Buffer Plate Objects](https://foxden.cc/static/derail_valley/CCL/buffer_plate.png)

Once your new models are added and aligned, the final step is to adjust the buffer anchors to match the pad positions. These are "buffer anchor left" and "buffer anchor right" under the BuffersAndChainRig child of the coupler rigs. Adjust the Z position so that the anchor is just outside the pad surface, but leave the X and Y dimensions at their original values. The buffer anchors control how the buffers interact with each other while driving, and it seems to be important that they line up along the X axis between different cars.

![Buffer Anchor Alignment](https://foxden.cc/static/derail_valley/CCL/buffer_anchor.png)

# Custom Hose Positions
The default car template contains both the air hose and MU connector in each coupler rig. If "Use Custom Hose Positions" is checked (the custom buffers must also be enabled), CCL will use the hose positions provided in your prefab instead of the default locations. If your car is not an MU capable locomotive, the MU connector can be ignored or deleted. Care must be taken when adjusting the connector positions to ensure that the cables can still connect properly in-game.

![Hose Adjustments](https://foxden.cc/static/derail_valley/CCL/hose_adjust.png)