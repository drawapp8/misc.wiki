node.js
```
var fs = require("fs");
var path = require("path");
var request = require('request');

var formData = {
 content : {
    value:  fs.createReadStream('./t.png'),
    options: {}
  }
};

request.post({url:'http://localhost/test/upload.php', formData: formData}, function optionalCallback(err, httpResponse, body) {
  if (err) {
    return console.error('upload failed:', err);
  }
  console.log('Upload successful!  Server responded with:', body);
});
```

php
```
<?php
    print_r($_FILES);
?>

```
