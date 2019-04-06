# Alpha shapes and recoloring transformed skeletons

```js

  CATMAID.AlphaShapeVolume.prototype.filterMesh = function() {
    if (!this.intervalMesh) {
      return;
    }

    // Our alpha is already the inverse (1/a)
    var faces, alpha = this.alpha;
    if (this.filterTriangles) {
      faces = this.intervalMesh.cells[2].filter(function(c, i) {
        // Allow only faces on the boundary
        return this.b[i] < alpha;// && this.i[i] > alpha;
      }, this.intervalMesh.meta[2]);
    } else {
      var cells = this.intervalMesh.cells[3].filter(function(c, i) {
        // Allow only tetraheda that have a circumradius < alpha. We can't use
        // the interval based filtering here, because tetrahedrea are (in 3D) by
        // interior to the alpha shape by definition. Therefore all tetraheda
        // are filtered by their radius and the resulting boundary set is
        // computed.
        return this.r[i] < alpha;
      }, this.intervalMesh.meta[3]);
      faces = GeometryTools.simplicialComplexBoundary(cells);
    }

    return faces;
  };

  //

  var colorFnMine = d3.scale['category10']();

  slts = function(v3d, landmarkTransformId, colorFn) {
    var transform = v3d.loadedLandmarkTransforms[landmarkTransformId];
    if (!transform) {
      return;
    }

    // Use colorizer with simple source shading (see above)
    let options = v3d.options.clone();
    options['shading_method'] = 'none';
    options['color_method'] = 'actor-color';
    var colorizer = CATMAID.makeSkeletonColorizer(options);

    for (let i=0; i<transform.length; ++i) {
      // Update actor color
      let data = transform[i];
      data.skeleton.actorColor.setStyle(colorFn(i));
      data.skeleton.updateSkeletonColor(colorizer);
    }

    v3d.space.render();
  };

  slts(a, '77cdd51c-6bbc-4fae-8111-b833c3d63fc8', colorFnMine);
```

# Activating labels by coordinates in stack viewer

```js
var asl = function (x, y) {
	let sv = project.getStackViewers()[0];
	let sl = sv.getLayer('StackLayer57');
	var arr = sl.pixelValueInScaleLevel(x, y, 0);
	var mutarr = Float32Array.from(arr).map(v => v/255.0);
	var int = CATMAID.PixiLayer.Filters.arr2int(mutarr);
	console.log(arr, int, mutarr, CATMAID.PixiLayer.Filters.int2arr(int));
	CATMAID.LabelAnnotations.get(sl.stack).activateLabel(int);
};
```