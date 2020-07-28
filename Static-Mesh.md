# Table of content
- [Custom Lightmaps](#custom-lightmaps)
- [Custom Collision](#custom-collision)
  * [Create From Vertices](#create-from-vertices)
  * [Create From Mesh](#create-from-mesh)
- [Limitation](#limitation)

# Static Mesh

## Custom Lightmaps

Select Mesh > Object Data Properties > UV Maps > New > Name It "Lightmap" > Now You Can Adjust in UV Mode

## Custom Collision

### Create From Vertices

Select Mesh > Edit Mode > Select 2 or More Vertices > UE4Workspace > Object Panel > Custom Collision > Create Collision

### Create From Mesh

Add New Mesh > Select Mesh > UE4Workspace > Object Panel > Custom Collision > Collision Picker > Select New Mesh > Convert

## Limitation

- Do not rename the mesh, because it will not rename the custom collision name - **solved in version 1.3**
- Do not **Hide** or **Disable in Viewports** Custom Collision **Collection** - **solved in version 1.3**