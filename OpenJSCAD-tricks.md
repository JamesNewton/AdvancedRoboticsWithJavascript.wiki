To produce a 2D slice through a 3D object:
````
/// cut the given CSG object using a plane along the Y axis
// o - object to cut
// y - Y offset of the cut (optional)
// r - reverse the cut, returning the upper half (optional)
function cutY(o,y,r) {
    if (y === undefined) y = 0;
    if (r === undefined) r = false;
    var p = CSG.Plane.fromPoints([100,y,0],[0,y,-100],[-100,y,100]);
    if (r === true) p = p.flipped();
    return o.cutByPlane(p);
}
function projectY(o) {
    var p = CSG.OrthoNormalBasis.GetCartesian("X","Z");
    return o.projectToOrthoNormalBasis(p);
}

function main() {
    var x = CSG.sphere( {radius: 10} );
// create a 2D cross section of the sphere
    var c = cutY(x);
    c = cutY(c,-1.0,true);
    c = projectY(c);
    return c;
}
````

See also:
- https://joostn.github.io/OpenJsCad/
- https://github.com/johnwebbcole/jscad-utils
- https://github.com/jakesgordon/bin-packing/blob/master/js/packer.js a "bin packer" that places 2D objects on a grid according to their .x and .y parameters. This is ideal for positioning 2D parts for lasercutting.
- https://openjscad.org/#https://raw.githubusercontent.com/JamesNewton/AdvancedRoboticsWithJavascript/master/cad/EndEffectorStart.jscad 