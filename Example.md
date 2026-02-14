```javascript
Width=1
Height=1
function main(){
	var img=visual_root();
	var rect0=rectangle();
	rect0.IsStroke=false
	rect0.StrokeWidth=0.0025;
	rect0.Size.x=Width
	rect0.rx=0.015
	rect0.ry=0.015
	rect0.Size.y=Height
	rect0.Position.x=0
	rect0.Position.y=0
	rect0.Color=color3(0,0,0)
	img.add(rect0);
	return img;
}
```