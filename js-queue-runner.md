Sequential non-blocking queue processing design.

# Library
```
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
```
```
var Runner = function(){
  this.queue = new Qu();
  
  this.enqueue = (function(item){
    this.queue.enq(item);
  }).bind(this);
}
```
# Usage
```
// Task
function doUpload(fileObject, authenticity_token){
    $.ajax({ ... })
    .done(function(data){ ... })
    .always(function(){
      if(r.queue.store.length > 0){
        r.runTask();
      }
    })
    .fail(function(data){ ... });
}

// Initialize
var r = new Runner();
r.runTask = (function(){
    var tmp = this.queue.deq();
    doUpload(tmp, app.auth_token);
}).bind(r);

// Queue and run
for(var i = 0; i < fileObjects.length; i++){
  r.enqueue(fileObjects[i]);
}
r.runTask();
```