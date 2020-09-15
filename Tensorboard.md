# Tensorboard

To connect to Tensorboard to see your TensorFlow output map the container's port 6006 to your local host port. 
```
      docker run -it -p 5901:5901 -p 6901:6901 -p 6006:6006 grendel61/ros-visualization:[Docker_tag] 
```
<a href="../wiki/pics/tensorboard.png"><img src="../wiki/pics/tensorboard.png" align="center" width="100%" ></a>