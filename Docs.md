Convert a single black&white texture to any color/gradient/theme!

**Features:**
* A drag & drop tool - Extremely easy to use
* Super optimized - all calculations are on the GPU. (Shader included)
* Support shadows/alpha pixels
* Support partially colored textures!
* Works with Unity's CanvasGroup
* Works with Unity's Masks
* Supports mobile, PC and all other platforms
* Can be used for UI or 2D games (including either Unity UI, Sprites, Tilemaps, Particle Systems or 3D Quads)

*Not tested on URP or HDRP

# Using Smart-Coloring
![image](https://user-images.githubusercontent.com/67230965/205441701-bb25c093-53f8-4aca-b5dc-8bc46903d8d3.png)

## Color Section:
![image](https://user-images.githubusercontent.com/67230965/205441791-ab4e6ec3-841e-477f-b7be-b583536abd57.png)
<br>_Blacks, Grays and Whites_ are the colors you wish to assign to their respective values.
<br>_For example, **setting** the Blacks value to red will color all the black pixels with red._

![image](https://user-images.githubusercontent.com/67230965/205441883-d729dc10-b693-410e-85aa-b39111c49812.png)
<br>_Blacks Threshold, Grays Threshold_ and _Whites Threshold_ **are** the ranges in which a pixel is considered as it's respective value.

## Alpha Section:
![image](https://user-images.githubusercontent.com/67230965/205442112-1ebebead-f877-481b-9224-29c9e8df7f5d.png)
<br>_Alpha Clipping_ **sets** the value in which a pixel will be **discarded**
<br>_Alpha Ignoring_ **sets** the value in which a pixel will **not** be colored, thus ignored.

![image](https://user-images.githubusercontent.com/67230965/205442765-acb2b5a5-4690-4e30-adca-7c32662c4d12.png)
<br>**The top button is set to ignore certain alpha values, thus not coloring shadows. The bottom one is not.**
## Grayscale Section:
![image](https://user-images.githubusercontent.com/67230965/205442232-28f11d38-3604-4f85-aa3f-fefc6e867113.png)
<br>Toggle _Support Partially Colored_ if your texture has some color values that should not be colored.
<br>_We can call them static as they will remain the same color through all iterations._
![image](https://user-images.githubusercontent.com/67230965/205442310-7ae0d391-f17f-4d89-988b-cd5a3948af7e.png)
<br>_The golden parts in the above textures are static._
<br>_Partially Colored Interval_ is the threshold where a color is considered colored.

![image](https://user-images.githubusercontent.com/67230965/205442440-2e8b26d9-8e52-4306-af0b-04d0159ecc82.png)
<br>_For example, this light pink color might be considered white and be colored, or be considered colored and be ignored._
<br>_Whiteness Ignore_ **is** the value where a color is considered white.

### Other Section:
![image](https://user-images.githubusercontent.com/67230965/205442510-27e154df-10a7-4b1c-8197-806c66a862e2.png)
<br>_Support Canvas Group_ **can* *be toggled if a CG is controlling this Image's alpha channel.
<br>_Multiple Images_ is yet to be implemented.


# **Basic steps:**
![1](https://user-images.githubusercontent.com/67230965/205441745-7539b19e-36d4-453a-bd1a-112c1ad7fb81.png)

![2](https://user-images.githubusercontent.com/67230965/205441748-370cd3c9-ff73-4c53-93a8-5109fc7b248e.png)

![3](https://user-images.githubusercontent.com/67230965/205441749-9bf310fc-5415-471b-9159-a8334764124f.png)

![4](https://user-images.githubusercontent.com/67230965/205441750-82414763-5c92-4728-987c-58d619d87b76.png)

![5](https://user-images.githubusercontent.com/67230965/205441751-e80a62ad-2ae1-4a9a-a67b-1ba7bb6ea064.png)
