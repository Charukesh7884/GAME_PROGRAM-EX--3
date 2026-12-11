## EX No : 3 
## Change the third person character mesh and add animations
### Name : CHARUKESH S
### Reg No : 212224230044
## Aim
To replace the default third person character mesh with a custom skeletal mesh and apply new animations using an animation blueprint.

## Procedure
#### 1. Import New Character Mesh and Animations:
In the Content Browser, import a new Skeletal Mesh along with its Animations (FBX files).

Ensure the mesh is rigged correctly (ideally to the UE4 Mannequin Skeleton or compatible with it).

#### 2. Replace Character Mesh:
Open the ThirdPersonCharacter Blueprint (usually found in ThirdPersonBP/Blueprints).

Select the Mesh component.

In the Details Panel, change the Skeletal Mesh to the newly imported mesh.

#### 3. Set Animation Blueprint:
If available, assign a matching Animation Blueprint in the Details Panel under the Animation section.

If not available, create one:

Right-click in the Content Browser → Animation → Animation Blueprint.

Choose the correct skeleton.

In the AnimGraph, set up state machines or direct animation nodes.

Compile and save.

#### 4. Preview and Test:
Place the character in the level.

Press Play to test idle, walk, and run animations based on character movement.

### Screenshots

**1. Animation Blueprint – AnimGraph**

![Animation Graph](https://github.com/user-attachments/assets/fa4a93be-97d5-4c02-99a2-eb98508399a0)

**2. Ninja Character – Idle Animation**

![Ninja Idle Animation](https://github.com/user-attachments/assets/bfefd552-753d-461e-9ad0-e65dad94d59b)

**3. Blend Space – Walking Animation**

![Walking Blend Space](https://github.com/user-attachments/assets/a985277a-8cb7-42ca-9c4a-e4cde6deb8a6)


## Result
Successfully replaced the default Third Person Character mesh with a custom Ninja character and implemented idle and walking animations using Animation Blueprints, AnimGraphs, and Blend Spaces in Unreal Engine.
