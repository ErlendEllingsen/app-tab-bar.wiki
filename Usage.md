# 👽 app-tab-bar usage/documentation
All of the contents of the **app-tab-bar**-system 

## Quick Usage
**Reference the files.**

Reference `tabbar.js` (or `tabbar.min.js`) and `tabbar.css` in your document.

**Create a node/HTML-DOM-element in your document.**

```HTML
<div id="tab_bar"></div>
```


**Create a Tabbar-instance.**

```Javascript
var tabbar = new Tabbar(id)
```
**In your document-ready, setup tabbar.**

👆🏽In this step, it is normal to add event listeners, this is specified in the `options`-parameter when [adding a new tab](https://github.com/ErlendEllingsen/app-tab-bar/wiki/Usage#tabbaraddtabname-icon-options).

```Javascript
//Initialize the tabbar
var tabbar = new AppTabBar.Tabbar('tab_bar');
tabbar.init();

//Add tabs
var tab_home = tabbar.addTab('Home', 'fa-home', {
    events: {
        selected: function(){
            alert('Home selected!');
        }
    }
});

var tab_pages = tabbar.addTab('Pages', 'fa-home');

//Render the tabbar.
tabbar.render();

//Set "home" as active.
tabbar.setActive(tab_home);
```



## AppTabBar.Tabbar
#### Constructor(nodeId) 


### Methods



#### Tabbar.addTab(*name, icon, options*)

