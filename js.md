ractive.js / React

https://troolee.github.io/gridstack.js/

```
map = null;
mapControl = {};

function test(){
  initMap();
}


function loadGeoJSON(e){
  if(map.getZoom() > 13){
    mapControl.alertedZoomLevel = false;
  
    if(mapControl.existedDataLayer){
      mapControl.existedDataLayer.clearLayers();
      map.removeLayer(mapControl.existedDataLayer);
    }
  
    var mapBounds = map.getBounds();
    $.ajax({
      method: "GET",
      url: "/lulc/SACLAJ/grefs/search_data.json",
      contentType: false,
      data: {
        "limit": 40000,
        "lat_s": mapBounds.getSouth(),
        "lat_e": mapBounds.getNorth(),
        "lon_s": mapBounds.getWest(),
        "lon_e": mapBounds.getEast()
      },
      dataType: "json",
      success: function(data, textStatus){
        mapControl.existedData = L.geoJson(data, {
          onEachFeature: function(feature, layer){
            var popupContent = feature.properties.popupContent;
            layer.bindPopup(popupContent, {autoPan: false});
          
            layer.on("dblclick", function(e){
              $("#primary_category").val(e.target.feature.geometry.properties.category);
              $("#primary_diameter").val(e.target.feature.geometry.properties.diameter);
          
              var lat = e.target.feature.geometry.coordinates[1];
              var lon = e.target.feature.geometry.coordinates[0];
          
              $("#c1").val(lat);
              $("#c2").val(lon);
              setMarker(lat, lon, parseFloat($("#primary_diameter").val()));
            });
          }
        });
        mapControl.existedDataLayer = L.layerGroup([mapControl.existedData]);
        map.addLayer(mapControl.existedDataLayer);
      },
      error: function(data, textStatus){
        console.log(textStatus);
      }
    });
  }else{
    if(!mapControl.alertedZoomLevel){
      alert("表示範囲を狭くしてください");
      mapControl.alertedZoomLevel = true;
    }
  }
}

    var InfoControl = L.Control.extend({
      options:{position:"topright"},
      onAdd:function(){
        var container = L.DomUtil.create('div',"leaflet-info-control");
container.innerHTML = "<a href='#' onClick='openGoogleMap(); return false;'>Google mapを開く</a>";

        L.DomEvent.on(container,"click",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousedown",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"dblclick",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousewheel",L.DomEvent.stopPropagation);

        return container;
      }
    });
    //2016/09/26
    var InfoControlBing = L.Control.extend({
      options:{position:"topright"},
      onAdd:function(){
        var container = L.DomUtil.create('div',"leaflet-info-control");
	container.innerHTML = "<a href='#' onClick='openBingMap(); return false;'>Bing mapを開く</a>";

        L.DomEvent.on(container,"click",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousedown",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"dblclick",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousewheel",L.DomEvent.stopPropagation);

        return container;
      }
    });
    var InfoControlYahoo = L.Control.extend({
      options:{position:"topright"},
      onAdd:function(){
        var container = L.DomUtil.create('div',"leaflet-info-control");
	container.innerHTML = "<a href='#' onClick='openYahooMap(); return false;'>Yahoo mapを開く</a>";

        L.DomEvent.on(container,"click",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousedown",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"dblclick",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousewheel",L.DomEvent.stopPropagation);

        return container;
      }
    });
    var InfoControlStreetView = L.Control.extend({
      options:{position:"topright"},
      onAdd:function(){
        var container = L.DomUtil.create('div',"leaflet-info-control");
	container.innerHTML = "<a href='#' onClick='openStreetView(); return false;'>Street Viewを開く</a>";

        L.DomEvent.on(container,"click",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousedown",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"dblclick",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousewheel",L.DomEvent.stopPropagation);

        return container;
      }
    });
    var InfoControlGoo = L.Control.extend({
      options:{position:"topright"},
      onAdd:function(){
        var container = L.DomUtil.create('div',"leaflet-info-control");
	container.innerHTML = "<a href='#' onClick='openGooMap(); return false;'>Goo mapを開く</a>";

        L.DomEvent.on(container,"click",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousedown",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"dblclick",L.DomEvent.stopPropagation);
        L.DomEvent.on(container,"mousewheel",L.DomEvent.stopPropagation);

        return container;
      }
    });


function initMap(){
  map = L.map('map3d').setView([36.082753, 140.111650], 18);
  var ggl = new L.Google('HYBRID');
  map.addLayer(ggl);
  
  var l = L.tileLayer('http://pen.agbi.tsukuba.ac.jp/~lulc/SACLAJ/jaxa_lulc/v1602/{z}/{x}/{y}.png', {maxNativeZoom: 13, tms: true, opacity: 0.35});

  L.control.layers({}, {"JAXA-LULC ver16.02": l}, {collapsed: false}).addTo(map);

  mapControl.LRLayer = L.layerGroup([]);

  L.control.scale().addTo(map);

  mapControl.alertedZoomLevel = false;
  map.on("moveend", loadGeoJSON);
  loadGeoJSON();

  var openGoogleMapControl = new InfoControl();
  map.addControl(openGoogleMapControl);
  //2016/09/26
  var openBingMapControl = new InfoControlBing();
  map.addControl(openBingMapControl);
  var openYahooMapControl = new InfoControlYahoo();
  map.addControl(openYahooMapControl);
  var openStreetViewControl = new InfoControlStreetView();
  map.addControl(openStreetViewControl);
  var openGooControl = new InfoControlGoo();
  map.addControl(openGooControl);

}


function getGoogleMapURL(lat, lng, zoom){
  //return "https://www.google.com/maps/@" + lat + "," + lng + "," + zoom + "z";
  return "https://www.google.com/maps?ll=" + lat + "," + lng + "&z=" + zoom + "&t=h&q=" + lat + "," + lng ;
}

function openGoogleMap(){
  var center = map.getCenter();
  window.open(getGoogleMapURL(center.lat, center.lng, map.getZoom()));
}
//2016/09/26
function openBingMap(){
  var center = map.getCenter();
  //window.open("http://bing.com/maps/default.aspx?cp=" + center.lat + "~" + center.lng + "&lvl=" + map.getZoom() + "&style=h");
  window.open("http://bing.com/maps/default.aspx?where1=" + center.lat + "," + center.lng + "&lvl=" + map.getZoom() + "&style=h");
}
function openYahooMap(){
  var center = map.getCenter();
  var zoom = map.getZoom() + 1;
  window.open("http://map.yahoo.co.jp/maps?lat=" + center.lat + "&lon=" + center.lng + "&z=" + zoom + "&mode=hybrid");
}
function openStreetView(){
  var center = map.getCenter();
  var curImageDirection = 0;
  //if( mapControl.Arrow.options != null ) {
  if( mapControl.Arrow != null ) {
    //console.log("mapControl.Arrow.options.rotationAngle : " + mapControl.Arrow.options.rotationAngle);
    curImageDirection = mapControl.Arrow.options.rotationAngle;
  }
  window.open("https://www.google.com/maps?layer=c&cbll=" + center.lat + "," + center.lng + "&cbp=2," + curImageDirection +  ",0," + map.getZoom() + ",0");
}
function openGooMap(){
  //日本測地系の宣言
  Proj4js.defs['EPSG:4301'] = "+proj=longlat +ellps=bessel +towgs84=-146.336,506.832,680.254,0,0,0,0 +no_defs";
  //Proj4jsエラー発生時の動作を登録
  Proj4js.reportError = function(msg) {alert(msg);}
  var center = map.getCenter();
  var zoom = map.getZoom() - 7;
  var src = new Proj4js.Proj('EPSG:4326');
  var dst = new Proj4js.Proj('EPSG:4301');
  var p = new Proj4js.Point(center.lng, center.lat);
  Proj4js.transform(src, dst, p);
  var e_w = 'E';
  if( p.x < 0 ){
    e_w = 'W';
  }
  var lon_abs = Math.abs(p.x);
  var lon_dd = Math.floor(lon_abs);
  var lon_mmm = (lon_abs - lon_dd)*60;
  var lon_mm = Math.floor(lon_mmm);
  var lon_sss = (lon_mmm - lon_mm)*60;
  var n_s = 'N';
  if( p.y < 0 ){
    n_s = 'S';
  }
  var lat_abs = Math.abs(p.y);
  var lat_dd = Math.floor(lat_abs);
  var lat_mmm = (lat_abs - lat_dd)*60;
  var lat_mm = Math.floor(lat_mmm);
  var lat_sss = (lat_mmm - lat_mm)*60;
  //http://map.goo.ne.jp/map/latlon/E140.7.52.241N36.3.47.636/zoom/12/?data=photo:map
  window.open("http://map.goo.ne.jp/map/latlon/" + e_w + lon_dd + "." + lon_mm + "." + lon_sss + n_s + lat_dd + "." + lat_mm + "." +  lat_sss + "/zoom/" + zoom + "/?data=photo:map");
}


var selIcon = L.icon({
    iconUrl: 'http://pen.agbi.tsukuba.ac.jp/~lulc/SACLAJ/cgi-bin/kml/SACLAJ-RS/v1402/img/sjr002.png',
    iconSize:     [48, 48], // size of the icon
    iconAnchor:   [16, 48], // point of the icon which will correspond to marker's location
    popupAnchor:  [12, -40] // point from which the popup should open relative to the iconAnchor
});

function setMarker(lat, lon, diameter){
  if(mapControl.HRLayer){
    mapControl.HRLayer.clearLayers();
    map.removeLayer(mapControl.HRLayer);
  }
  mapControl.HRMarker = L.marker([lat, lon], {draggable: true, zIndexOffset: 99999, icon: selIcon});
  mapControl.HRMarker.on("dragend", function(e){
    var lat = e.target.getLatLng().lat;
    var lon = e.target.getLatLng().lng;
    
    setMarker(lat, lon, parseFloat($("#primary_diameter").val()));
    
    $("#c1").val(lat);
    $("#c2").val(lon);
  });
  mapControl.HRCircle = L.circle([lat, lon], diameter/2);
  mapControl.HRLayer = L.layerGroup([mapControl.HRMarker, mapControl.HRCircle]);
  map.addLayer(mapControl.HRLayer);
}

function setArrow(lat, lon, rotation_angle){
  if(mapControl.ArLayer){
    mapControl.ArLayer.clearLayers();
    map.removeLayer(mapControl.ArLayer);
  }
  var arrowIcon = L.icon({iconUrl: 'http://pen.agbi.tsukuba.ac.jp/~lulc/SACLAJ/img/arrow-icon.png', iconSize: [50, 82], iconAnchor: [24, 82]});
  mapControl.Arrow = L.marker([lat, lon], {rotationAngle: rotation_angle, icon: arrowIcon});
  mapControl.ArLayer = L.layerGroup([mapControl.Arrow]);
  map.addLayer(mapControl.ArLayer);
}

var Qu = function(){
    this.store = [];
    
    this.deq = (function(){
      var tmp = this.store.shift();
      if(this.onDeq){
        this.onDeq();
      }
      return tmp;
    }).bind(this);
    
    this.enq = (function(val){
      var tmp = this.store.push(val);
      if(this.onEnq){
        this.onEnq();
      }
      return tmp;
    }).bind(this);
    
    this.dispose = (function(){
      this.store = [];
      return;
    }).bind(this);
};

var Runner = function(){
  this.queue = new Qu();
  
  this.enqueue = (function(item){
    this.queue.enq(item);
  }).bind(this);
}

var AddDataApp = function(){
  this.auth_token = null; // String
  this.photo_upload_url = null; // String
  this.current_idx = 0; //Integer
  this.numLocalProcess = 10; // Integer
}
var app = new AddDataApp();
app.auth_token = 'iYcF78ZKMa9dHlLwG12qfWbgY0/FrWF5LZU61MUdDuDSNEB0YeuMQ/4mEGfd3GQmbfNXb3jsO/XnW+3vlflxIA==';
app.photo_upload_url = '/lulc/SACLAJ/test_photos/tmp_up.json';
app.text_upload_url = '/lulc/SACLAJ/grefs/ajax_create.json';

var FieldPhoto = function(){
  this.remote = false;
  this.metadata = {
    token: null, // String
    gps: false, // Boolean
    latitude: null, // Float
    longitude: null, // Float
    image_direction: null, // Integer
    date_time: null // String
  };
  this.original_url = null; // String
  this.large_url = null; // String
  this.original_file_name = null; // String
  this.registered = false; // Boolean
  this.tmp_photo_uploaded = false; // Boolean

  this.createThumbnail = (function(){
    if(this.remote && this.metadata.token != null){
      var img = $("<img>").attr("src", "/lulc/SACLAJ/attachments/store/fill/100/100/"+this.metadata.token+"/image.jpg");
      img.attr("class", "thumbnail"); 
      return img;
    }else if(!this.remote && this.original_url != null){
      var img = $("<img>").attr("src", this.original_url);
      img.attr("class", "thumbnail"); 
      return img;
    }else{
      return null;
    }
  }).bind(this);

  this.readExif = (function(jqElement){
    var fp = this;
    EXIF.getData(jqElement.get(0), function() {
      var _lat = EXIF.getTag(this, 'GPSLatitude');
      var _lon = EXIF.getTag(this, 'GPSLongitude');
      var _dir = EXIF.getTag(this, 'GPSImgDirection');
      if(_lat && _lon){
      fp.metadata.gps = true;
      var lat = GeoMath.dms2deg(_lat);
      var lon = GeoMath.dms2deg(_lon);

      fp.setExif(lat, lon);

      fp.setDateTime(EXIF.getTag(this, 'DateTimeOriginal'));

//      console.log(EXIF.getTag(this, 'GPSImgDirectionRef')); // "T"
      fp.setImageDirection(parseFloat(_dir));
      }
    });
  }).bind(this);

  this.setExif = (function(lat, lon){
    this.metadata.latitude = lat;
    this.metadata.longitude = lon;
  }).bind(this);

  this.setDateTime = (function(dateTime){
    this.metadata.date_time = dateTime;
  }).bind(this);

  this.setImageDirection = (function(image_direction){
    this.metadata.image_direction = image_direction;
  }).bind(this);
}



function ajaxGetBlobFromBlobURL(blobUrl){
    return $.ajax({ // Get File from BlobURL
      method: "GET",
      url: blobUrl,
      xhr: function(){
        var xhr = new XMLHttpRequest();
        xhr.responseType = "blob";
        return xhr;
      },
    });
}

function ajaxGetAndAjaxPutBlob(options){
  return function(data, textStatus, jqXHR){
      var formData = new FormData();
      formData.append("test_photo[image]", data, options["filename"]);
      formData.append("authenticity_token", options["authenticity_token"]);
  
      return $.ajax({
        method: "POST",
        url: options["url"],
        processData: false,
        contentType: false,
        data: formData,
        xhr: function(){
          var xhr = new XMLHttpRequest();
          xhr.upload.addEventListener("progress", function(evt){
            if (evt.lengthComputable) {  
              var percentComplete = parseInt((evt.loaded / evt.total) * 100, 10);
              $("#h").html(percentComplete+"%");
            }
          }, false);
          return xhr;
        }
      });
  }
}

function processAt(idx){
  var target = $(".thumbnail[data-idx="+idx.toString()+"]");
  if(target){
    target.click();
  }else{
    return false;
  }
}

  $("#form_submit").on("click", function(evt){
    if($("#v2").get(0).checkValidity() == false){
      alert("未記入の項目があります");
      return false;
    }

    window.localStorage.setItem("name", $("#input_photographer").val());
    window.localStorage.setItem("contact", $("#input_email").val());

    var fpIdx = parseInt($("#photo_large_view").attr("data-idx"), 10);
    var fp = fieldPhotos[fpIdx];

    if(fp.registered){
      alert("登録済みです");
      return false;
    }else{
      fp.registered = true;
    }

    if(!fp.remote){
      if(fp.tmp_photo_uploaded){
        alert("アップロード処理進行中です");
        return false;
      }else{
        fp.tmp_photo_uploaded = true;
      }

//     $("#k").show();

      var formData = new FormData($("#v2").get(0));
      ajaxGetBlobFromBlobURL($("#photo_large_view").attr("src"))
      .then(ajaxGetAndAjaxPutBlob({
        filename: "test",
        authenticity_token: app.auth_token,
        url: app.photo_upload_url
      }))
      .then(function(data) {
        $("#h").html("");

        formData.append("gref[image_id]", data.token);
        formData.append("authenticity_token", app.auth_token);

        $.ajax({
          method: "POST",
          processData: false,
          contentType: false,
          data: formData,
          url: app.text_upload_url
        }).done(function(data){
          console.log(data);
        }).fail(function(data){
          alert("登録中にエラーが発生しました。お手数ですが R-LULC@restec.or.jp までご連絡ください");
          fp.registered = false;
          fp.tmp_photo_uploaded = false;
        });
      }).fail(function(data){
          alert("登録中にエラーが発生しました。お手数ですが R-LULC@restec.or.jp までご連絡ください");
          fp.registered = false;
          fp.tmp_photo_uploaded = false;
      });
  
    }else{

      $("#link_image_id").val(fp.metadata.token);

//      $("#k").show();
      // ToDo upload text data with token.
      var formData = new FormData($("#v2").get(0));
      formData.append("authenticity_token", app.auth_token);
      $.ajax({
        method: "POST",
        processData: false,
        contentType: false,
        data: formData,
        url: app.text_upload_url
      }).done(function(data){
        console.log(data);
      }).fail(function(data){
        alert("登録中にエラーが発生しました。お手数ですが R-LULC@restec.or.jp までご連絡ください");
        fp.registered = false;
        fp.tmp_photo_uploaded = false;
      });
    }
  });


  var r = new Runner();
  r.runTask = (function(){
      var tmp = this.queue.deq();
      console.log(tmp);
      doUpload(tmp, app.auth_token);
  }).bind(r);

  function multiProcess(fileObjects){
    var numLocalProcess = app.numLocalProcess;
    var remoteProcess = true;
    if(fileObjects.length <= numLocalProcess){
      numLocalProcess = fileObjects.length;
      remoteProcess = false;
    }

    for(var i = 0; i < numLocalProcess; i++){
      doLocal(fileObjects[i]);
    }
    
    if(remoteProcess){
      for(var i = numLocalProcess; i < fileObjects.length; i++){
        r.enqueue(fileObjects[i]);
      }
      r.runTask();
    }    
  }


  function doUpload(fileObject, authenticity_token){
    var formData = new FormData();
    formData.append("test_photo[image]", fileObject, fileObject.name);
    formData.append("authenticity_token", authenticity_token);

    $.ajax({
      method: "POST",
      url: app.photo_upload_url,
      processData: false,
      contentType: false,
      data: formData,
      xhr: function(){
        var xhr = new XMLHttpRequest();
        xhr.upload.addEventListener("progress", function(evt){
          if (evt.lengthComputable) {  
            var percentComplete = parseInt((evt.loaded / evt.total) * 100, 10);
            $("#d").html(percentComplete+"%");
          }
        }, false);
        return xhr;
      },
    })
    .done(function(data) {
      console.log(data);

      var fp = new FieldPhoto();
          fp.remote = true;
          fp.metadata = data;
          fp.original_url = "/lulc/SACLAJ/attachments/store/"+fp.metadata.token+"/image.jpg";
          fp.large_url = "/lulc/SACLAJ/attachments/store/limit/600/600/"
                         +fp.metadata.token+"/image.jpg";
          fp.original_file_name = fileObject.name;
          fp.tmp_photo_uploaded = true;

      var fpIdx = fieldPhotos.push(fp) - 1;

      var fpThumb = fieldPhotos[fpIdx].createThumbnail();
          fpThumb.attr("data-idx", fpIdx);
          fpThumb.on("click", setLatLonFromThumbnail);

      $("#c").append(fpThumb);
    })
    .always(function(){
      if(r.queue.store.length > 0){
        r.runTask();
      }else{
        $("#d").html("");
      }
    })
    .fail(function(data){
      alert("処理中にエラーが発生しました。お手数ですが R-LULC@restec.or.jp までご連絡ください");
    });
  }


  function setLatLonFromThumbnail(evt){
    var fpIdx = parseInt(evt.currentTarget.getAttribute("data-idx"), 10);
    var fp = fieldPhotos[fpIdx];

    $("#openSGLI").hide();

    if(!fp.registered){
      $("#openSGLI").show();
      $(".thumbnail").removeClass("current");
      $(".thumbnail[data-idx="+fpIdx.toString()+"]").addClass("current");
      app.currentIdx = fpIdx;
//      $("#k").hide();

      $("#c1").val("");
      $("#c2").val("");
      $("#primary_category").val("");
      $("#primary_category_details").val("");
      $("#note").val("");

      $("#input_date").val(fp.metadata.date_time);
      $("#photo_large_view").attr("src", "");
      $("#photo_large_view").attr("data-idx", fpIdx);
      $("#photo_large_view").attr("src", fp.large_url);

      $("#file_name").val(fp.original_file_name);

      if(fp.remote){
        var token = fp.metadata.token;
        $("#temporary_uploaded").val("1");
        $("#link_image_id").val(token);
        $("#j").hide();
      }else{
        $("#temporary_uploaded").val("0");
        $("#j").show();
      }

    if(fp.metadata.gps){
      var lat = fp.metadata.latitude;
      var lon = fp.metadata.longitude;

      if(!isNaN(lat) && !isNaN(lon)){
        $("#manual_latlon").hide();

        $("#c1").val(lat);
        $("#c2").val(lon);
      
        setMarker(lat, lon, 30);
        $("#primary_diameter").val(30);

        setArrow(lat, lon, fp.metadata.image_direction);

        map.setView([lat, lon]);
      }else{
        $("#manual_latlon").show();
      }
    }else{
      $("#manual_latlon").show();
    }

    }else{
      alert("登録済みです");
    }
  }
  
  function doLocal(fileObject){
    var fp = new FieldPhoto();
        fp.original_url = window.URL.createObjectURL(fileObject);
        fp.large_url = fp.original_url;
        fp.original_file_name = fileObject.name;

    var fpIdx = fieldPhotos.push(fp) - 1;

    var fpThumb = fieldPhotos[fpIdx].createThumbnail();
        fpThumb.attr("data-idx", fpIdx);
        fpThumb.on("click", setLatLonFromThumbnail);
        fpThumb.on("load", function() {
          fp.readExif($(this));
        });
    
    $("#c").append(fpThumb);
  }

var childWindow;

$(document).ready(function(){
  $("#a").on("change", function(e){
    console.log(e);
    multiProcess(e.target.files);
  });

  $("#photo_large_view").on("click", function(evt){
    var fpIdx = parseInt(evt.currentTarget.getAttribute("data-idx"), 10);
    var fp = fieldPhotos[fpIdx];
    window.open(fp.original_url);
  });

  $("#primary_diameter").on("keydown", function(evt){
    if (evt.keyCode == 13) {
      var lat = parseFloat($("#c1").val());
      var lon = parseFloat($("#c2").val());
      var diameter = parseFloat($("#primary_diameter").val());
      setMarker(lat, lon, diameter);
      return false;
    }else{
      return true; // Pass
    }
  });

  $("#k").on("click", function(evt){
    console.log(evt.currentTarget);
    processAt(app.currentIdx + 1);
  });


  $("#manual_latlon").on("click", function(evt){
    var mapCenter = map.getCenter();
    setMarker(mapCenter.lat, mapCenter.lng, 30);
    $("#c1").val(mapCenter.lat);
    $("#c2").val(mapCenter.lng);
    $("#primary_diameter").val(30);
  });
  $("#manual_latlon").hide();

  $("#j").hide();
//  $("#k").hide();
  $("#openSGLI").hide();

  $("#input_photographer").val(window.localStorage.getItem("name"));
  $("#input_email").val(window.localStorage.getItem("contact"));

  $("#openSGLI").on("click", function(e){
    var fpIdx = parseInt($("#photo_large_view").attr("data-idx"), 10);
    var fp = fieldPhotos[fpIdx];

    if(!fp.registered){
      var currentLat = $("#c1").val();
      var currentLon = $("#c2").val();
      childWindow = window.open("/lulc/SACLAJ/pages/sgli?lat="+currentLat+"&lon="+currentLon, 'SGLI');
  
      // Make connection
      var tmp = new Messenger();
      a = setInterval(function(){tmp.sendMessage(childWindow, "REQ")}, 2000);
      tmp.onReceive = function(e){
        if(e.data == "ACK"){
          console.log("Connected.");
          clearInterval(a);
          tmp.endReceive();
        }
      }
      tmp.startReceive();

      msgr.onReceive = function(e){
        if(e.data !== "ACK"){
          var sgli = null;
          try{
            sgli = JSON.parse(e.data);
          }catch(e){
            console.log(e);
          }
      
          if(sgli){
            if(sgli.lat && sgli.lon && sgli.category && sgli.diameter){
              $("#sgli_lat").val(sgli.lat);
              $("#sgli_lon").val(sgli.lon);
              $("#sgli_category").val(sgli.category);
              $("#sgli_diameter").val(sgli.diameter);
              console.log("Ready");
            }
          }
        }
      }
      msgr.startReceive();
    }else{
      alert("登録済みです");
    }
  });

  fieldPhotos = [];

  test();

$( "#primary_category_details" ).autocomplete({
      source: "/lulc/SACLAJ/grefs/suggest_category_details.json",
      minLength: 2,
});

});

$(window).on('beforeunload', function(event) {
  return true;
});
```