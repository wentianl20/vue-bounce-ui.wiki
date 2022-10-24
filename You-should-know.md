Welcome to the vue-bounce-ui wiki!

As this component is used for horizontal lists, some guys prefer to choose the flex box layout. 
Please assign flex-direction with column, flex-wrap with warp, overflow-x with auto, and height with xxx px. 

For example, 
```
.slide-container {
  width: 100%;
  display: flex;
  flex-wrap: wrap;
  height: 300px;
  overflow-x: auto;
  overflow-y: hidden;
  flex-direction: column;
}
```