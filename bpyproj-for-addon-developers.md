**bpyproj** was designed as a general library which can be used by any Blender addon dealing with geographical data. It is distributed as a separated Blender addon and can be easily accessed by any Blender addon.

A typical usage scenario assumes that **bpyproj** is installed and activated as an ordinary Blender addon. It is also assumed that if **bpyproj** is deactivated, it should not be used by another Blender addon.

**bpyproj** exposes two public functions for other Blender addons:
* `draw(context, layout)` to provide a GUI for projections:
    * `context` is a Blender [Context](https://docs.blender.org/api/blender_python_api_current/bpy.context.html) object
    * `layout` is a Blender [Layout](https://docs.blender.org/api/blender_python_api_current/bpy.types.UILayout.html) object
* `getProjection(lat, lon)` to get a Python projection object:
    * `lat` and `lon` are geographical coordinates (in degrees) of origin of the Blender global coordinate system

Here is a sample code to get **bpyproj** GUI in your addon:
```python
class PanelMyBpyProj(bpy.types.Panel):
    bl_label = "Projection"
    bl_space_type = "VIEW_3D"
    bl_region_type = "TOOLS"
    bl_context = "objectmode"
    bl_category = "my category"
    
    @classmethod
    def poll(cls, context):
        return "bpyproj" in context.user_preferences.addons
    
    def draw(self, context):
        import bpyproj
        bpyproj.draw(context, self.layout)
```