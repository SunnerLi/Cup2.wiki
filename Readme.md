# Cup2

<p align="center">
  <img src="https://raw.githubusercontent.com/SunnerLi/Cup2/master/img/readme_img/cup_recog.gif?token=AK99R1f9GVRjjumWtjfFQAIUJOVFj0Wvks5ZQpqAwA%3D%3D" width=480 height=270/>
</p> 


Abstract
---

This is the final program of computer vision. First, the program should draw the boundary of the gate, flower or other building. Second, the program should draw the bounding box toward each object. Next, the program might capture the butterfly. The last acquirement is recognizing the types of the object.    

Idea
---
![](https://github.com/SunnerLi/Cup2/blob/master/img/readme_img/cup_structure.jpg)

<br/>

The whole tasks can be divide as two parts: segmentation and classification. This program refer the UNet structure to build a de-convolutional neural network which can get the segmentation graph. Next, the thinking of YOLO is used to build the convolutional neural network that the grids should predict the object scores. 

In the implementation of scoring model, there're two structure we have provided: simple one and simplified VGG16. You can set the `use_VGG` flag to switch the structure. 


Usage
---
Train the segmentation model:
```
$ cd train
$ python unet_train.py
```

Train the classification model:
```
$ cd train
$ python scorenet.py
```

Run demo:
```
$ python main.py
```