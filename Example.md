```javascript
Width=1
Height=1
function main(){
	var img=visual_root();
	var rect0=rectangle();
	rect0.IsStroke=false
	rect0.StrokeWidth=0.0025;
	rect0.Size.x=0.5
	rect0.Size.y=0.5
	rect0.Position.x=0.25
	rect0.Position.y=0.25
	rect0.Color=color3(1,1,1)
	img.add(rect0);
	return img;
}
```