We will divide our project into 2 tasks, namely coding part and documentation part. For the coding part we divide it into five sub-tasks. The tasks including capture data, convert data, build hand models, mapping data into hand models,and rescale hand models then fit into body models.
 
**Coding Part:**

_Capture data (by Chris Wang)_
 
In this part, we will write a python program, which able to detect hands in details include the coordinate bones for each fingers, palm and wrist. Then our program will record motions of hands and fingers and create output files that contain the information of movements. 

_Convert data (by Di Meng)_

Once having output data from previous step, we will need to convert them into the format that is compatible for Motionbuilder. It will require some programming work in order to achieve this process.  
 
_Building hand models (by Hong Wang and Ghazal Jangani)_

We will use MotionBuilder to build our own hands models. It is necessary for us to  simplify both hands into bones and joints. To be more specific, we will use points to represent joints of hand and lines for bones. 

_Mapping data into hand model (Teamwork)_

What we want to do in this part is to build and model a hand to track all its movement and interactions with objects in real world space. We will do that by using Motion Builder to load the data that we converted from different images of a hand, and it will generate all the captured motion that we observed. In other words software demo brings these two worlds together by projecting the raw images of the hands into a 3D mesh that can interact with other objects in reality. So, we can observe the whole animations and find any motion that is unnatural, and modify the data until the whole motions looks natural. 

_Rescale hand models and fit into human model (Teamwork)_

In this part, we are going to combine both hand models to the body model. The difficulty of this part is finding a proper algorithm that allow hands, and the rest of whole body move integrally. We need to do a lot of adjustments in order to make two separate pieces into one coordinate, natural piece. 

**Documentation part: (Teamwork)**

The documentation includes project proposal, literature review and final report. For each part, we all members of team will work together. In order to generate good ideas and complete decent literature works, any member is free to write and edit any part of the documentation. 
