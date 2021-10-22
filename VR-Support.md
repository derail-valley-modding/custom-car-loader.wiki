By default, Unity only packages assets for non-VR mode. In order for your car to display properly in VR headsets, you must enable extra settings in your car creation project. Fauxnik was kind enough to provide a tutorial on how to activate these settings:

![Project Settings Menu](https://foxden.cc/static/derail_valley/CCL/vr_project_settings.jpg)

In the project settings, open the Player tab. Expand the XR settings group and make sure that "Virtual Reality Supported" is checked and that the SDKs you want to support are added to the list (you should include OpenVR and Oculus - use the + button to add another SDK). Set the rendering mode to Single Pass.

![Enable VR Support](https://foxden.cc/static/derail_valley/CCL/vr_enable_render.jpg)