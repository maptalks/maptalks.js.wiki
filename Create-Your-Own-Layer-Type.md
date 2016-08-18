Layers stand in the middle of the stage of maptalks. A TileLayer draws tiles, a VectorLayer draws geometries, and you can create your own layer to visualize data, do interactions, etc.

To create a layer, you need 2 steps:

1. extend maptalks.Layer and add some interface methods:

   * **onAdd**:  optional, a callback method when the layer is added to a map. In **onAdd**, you can stop the rendering by returning false when you need to do some works before rendering like query a service / loading some resources, etc.
   * **onRemove** : optional, a callback when the layer is removed from map.
   * **toJSON** : required, a method to serialize the layer to a profile JSON object.
   * **fromJSON** : required and **static**, a static method to deserialize a profile JSON to the layer's instance.

2. create one or more renderers for the layer.

A renderer is a class taking over layer's display, interactions and listening to map's events. You can use any techs to implement a renderer for a layer like Canvas 2d, WebGL, SVG, or HTML + CSS. A layer can have more than one renderers: e.g. a TileLayer can be renderered by either "dom" or "canvas" which is decided by layer's **options.renderer**.

The default renderer for maptalks's Layer is **"canvas"**. The reason is Canvas 2d is easy, fast and enabling maps with many capabilities such as pixel manipulation, image exporting, server-side rendering that other techs like SVG, HTML don't have.

We provide a [common Canvas renderer](https://github.com/MapTalks/maptalks.js/blob/master/src/renderer/Renderer.js) which contains utility methods for canvas renderering. You can extend it to create a "canvas" renderer easily.

Here is an example layer which draws "hello world" in the center of the map, you can view it in the [link](#):

```javascript
maptalks.MyLayer = maptalks.Layer.extend({
  options : {
    'textColor' : 'Red'
  },

  //id is required, layer's identifier
  initialize: function (id, content, options) {
    this.setId(id);
    this._content = content;
    maptalks.Util.setOptions(this, options);
  },

  getContent: function () {
    return this._content;
  },

  // serialize the MyLayer to a profile json
  toJSON: function () {
    return {
      'type'    : 'MyLayer',
      'id'      : this.getId(),
      'options' : this.config(),
      'content' : this.getContent()
    };
  }
});

// deserialize the profile json to a MyLayer instance.
maptalks.MyLayer._fromJSON = function (json) {
  return new maptalks.MyLayer(json.id, json.content, json.options);
}

//create a canvas renderer by extending maptalks.renderer.Canvas
var MyLayerRenderer = maptalks.renderer.Canvas.extend({

  //constructor
  initialize:function (layer) {
      //required to set layer to this.layer
      this.layer = layer;
  },

  draw: function () {
    var map = this.getMap(),
      size = map.getSize();
    //prepare canvas, create or clear it
    this.prepareCanvas();
    //convert center coordinate to containerPoint
    var point = map.coordinateToContainerPoint(map.getCenter());

    this.context.fillStyle = this._layer.options['textColor'];
    this.context.font = 'bold 15px arial, sans-serif';
    this.context.fillText(this._layer.getContent(), point.x, point.y);
    //execute to ask layer and map to draw.
    this.completeRender();
  }

});

//register the renderer as a "canvas" renderer, the default renderer of all layers.
maptalks.MyLayer.registerRenderer('canvas', MyLayerRenderer);

map.addLayer(new maptalks.MyLayer('my', 'Hello MyLayer', {
  'textColor' : 'Green'
}));

```
