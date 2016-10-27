# 👽 app-tab-bar usage/documentation
* [Quick Usage](https://github.com/ErlendEllingsen/app-tab-bar/wiki/Usage#%EF%B8%8Fquick-usage)
* [Documentation](https://github.com/ErlendEllingsen/app-tab-bar/wiki/Usage#-documentation)

app-tab-bar defines a global variable called `AppTabBar`.
All of the contents of the **app-tab-bar**-system is located within the `AppTabBar` object.


# ⚡️Quick Usage
**Reference the files.**

Reference `tabbar.js` (or `tabbar.min.js`) and `tabbar.css` in your document.

**Create a node/HTML-DOM-element in your document.**

```HTML
<div id="tab_bar"></div>
```


**Create a Tabbar-instance.**

```Javascript
var tabbar = new Tabbar('tab_bar');
```
**In your document-ready, setup tabbar.**

👆🏽In this step, it is normal to add event listeners, this is specified in the `options`-parameter when [adding a new tab](https://github.com/ErlendEllingsen/app-tab-bar/wiki/Usage#tabbaraddtabname-icon-options).

```Javascript
//Initialize the tabbar
tabbar.init(); 

//Add tabs (with options)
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

✅ You're ready to go! There are many things you can customize, including *looks and behaviour*. Look at the documentation below to get started.


#📖 Documentation

## AppTabBar.Tabbar
#### Constructor(nodeId) 


### Methods



#### Tabbar.addTab(*name, icon, options*)

