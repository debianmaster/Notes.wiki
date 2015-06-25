
#### install swig-email-templates
`npm install swig-email-templates`  

#### create templates folder
`mkdir templates`  

#### create `welcome.html` inside templates folder   
```html
welcome {{name}} 
your username is {{uname}}

```
#### Generate template using following code  --   `gen.js`

```javascript
var path = require('path')
  , emailTemplates = require('swig-email-templates')

var options = {
  root: path.join(__dirname, "templates"),
  // any other swig options allowed here
};
emailTemplates(options, function(err, render) {
  var context = {
    name: "name",
    uname: "debianmaster",
  };
  render('welcome.html', context, function(err, html, text) {
     console.log(html);
  });
});
```


#### node gen.js 

