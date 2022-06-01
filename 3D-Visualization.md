# Visualization Step
* 3D model loading 
* Collision detection
* Brushing Animation
* Mirroring (Mirror reflection)

## 1. Model loading

![image](https://user-images.githubusercontent.com/76028541/171479873-75231f17-3c09-4db2-8ea7-b264d5097a28.png)
![image](https://user-images.githubusercontent.com/76028541/171479753-a2699765-eff3-4457-ada8-2fb3a951b198.png)

[[https://free3d.com/3d-model/-toothbrush--95306.html]]



Scale it to be similar to the actual size

## 2.Collision detection
![image](https://user-images.githubusercontent.com/76028541/171480929-55588222-c47b-4ec3-b657-ba4376761f6d.png)

Collision detection with light ray going forward from tooth brush model.

![image](https://user-images.githubusercontent.com/76028541/171481184-6f9e35ba-6b88-4c88-b18c-4f22966ccc9c.png)

[Segmentation example]

To subdivide the brushing area, the tooth model was subdivided into 2 to 3 areas,  
and each was objectified.

![image](https://user-images.githubusercontent.com/76028541/171481540-6f11f9ce-88b9-4aa5-9b78-31f314990c1f.png)

As much as a collision is detected, the RGB value of the teeth increases by 0.5.   
After then, Output information on conflicting objects to console. 

## 3. Brushing Animation

![image](https://user-images.githubusercontent.com/76028541/171482157-f5f2eb95-e476-4020-9c4e-429b2988426d.png) 

Through the animation of brushing teeth,   which is made according to the 16 tooth brushing areas that were previously classified,   
When a tag event enters the input, the zone is visualized.   
The animation consists of changes in rotation and position values of the toothbrush model for 140 frames.

## 4. Mirroring

It has a mirror effect to give users a similar experience to the actual brushing environment.  
[Cameras and Objects construction]  
<img width="385" alt="스크린샷 2022-06-02 오전 4 03 38" src="https://user-images.githubusercontent.com/76028541/171482332-26b2b8d5-5cbc-410f-a248-b7731c55041e.png">

There is a main camera that illuminates the actual tooth model and a cube object that renders the reversed image.   
And the second camera that looks at this cube will eventually be displayed.

[Actual execution screen]  
![image](https://user-images.githubusercontent.com/76028541/171483037-a509b5ff-74a6-47ef-aa7b-c20b24fac0df.gif)

# Function
## Animation
## User feedback