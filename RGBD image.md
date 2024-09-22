# RGBD image generation

As we work in a 3D scene, we would like to create 3D images, such as RGBD images, where D is depth.
The idea is that text-to-3D models are not great, while text-to-image and image-to-RGBD models work well.

## Direct RGBD image creation

As we will work in a 3D scene, a direct RGBD image generation would be great.
Yet I know no model that acheives it greatly, so I created a created a small pipeline of image generation and depth from image generation to circumvent it.
In the futur, using a real text-to-RGBD model would be more efficient.

## Depth from an image

I have tried several models, with a final choice of Marigold.
The advantage of this model is that the results are very stable: the depth map does not change a lot when regenerating it, and the "model behavior" is the same from one image to another.
The most interesting characteristic of this model is that it always represents the sky with an increasing depth from top-to-bottom, which simplifies the segmentation task greatly.

## Segmentation

For the segmentation task, we want to classify voxels between three categories: skybox, terrain and 3D objects (if any).
The use of an RGBD image gives great information for the segmentation, especially when compared to direct semantic segmentation on a RGB AI-generated image.

### Skybox

To segment the skybox, we use the following definition: the skybox represents the background.
So, we only need to segment the distant voxels, for instance the voxels with D > 80% of maximum depth.

### Terrain

This segment is more complexe, as some objects have the same depth as the terrain.
To solve it, we also use the vertical derivative (or gradient) of the terrain.
When it is negative or null, it does not represent terrain pixels.
Using this filter segmentation is acheived.

### 3D elements

When the skybox and the terrain are segmented, the 3D elements are what remain.
