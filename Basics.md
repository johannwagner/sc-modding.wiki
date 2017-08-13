If your mods initialize, you have to add two main things. You have to export an array of views and you have to make the views accessible.
Your view name has to be unique, so you should pick something like `examplemodoverview`. If you just wanna build a Single Page Mod, you can just use your mod name. 

    ```javascript 
    let _modPath;

    exports.initialize = modPath => {
        _modPath = modPath;

        Modding.setMenuItem({
            // Unique name of view.
            name: 'examplemod',
            // Displayed on Mouse Hover
            tooltip: "Example Mod",
            tooltipPosition: 'top',
            // Icon from http://fontawesome.io/
            faIcon: 'fa-line-chart',
            badgeCount: 0,
        });

        exports.views = [{
            // Unique name of view. Should be equal.
            name: 'examplemod',
            // Path to Angular Template
            viewPath: _modPath + 'view.html',
            // Angular Controller
            controller: function ($rootScope) {
                this.name = 'Jonas';
            }
        }];
    };
    ```

Startup Company uses Angular to style windows. According to this information, your `view.html` is an Angular Template. I already mentioned, that I don't want to overextend Angular and just want to use the templating features.  

This is the standard layout for every window in Startup Company, so you should use it, too. You could get rid of the overflow, if you don't need a scrollbar. We can access every variable, which is visibile in the controller scope. `{{ examplemodCtrl.name }}` would resolved to `Jonas`. Name of the Controller is quite easy: `Name of View + Ctrl`. 

You can assign the different Angular Directives to your divs. Example: `ng-If` and `ng-Repeat`.  
Localization is also supported in Angular. Further Instructions: [Somewhere](http://nolinkprovided.com).

More Information: [Angular Documentation](https://docs.angularjs.org/api/ng/directive).  
Usage Example in Table: [GitHub](https://github.com/johannwagner/sc-betterstats/blob/06863d087741ee69ba6a63c6cbfbfa2d33aa2d5e/view.html).

    ```html
    <h1>
        <i class="fa fa-line-chart"></i>
        Example Mod Header
        <i class="fa fa-times pull-right close-button" close-all-ui></i>
    </h1>

    <div class="padding" style="overflow: auto; height: 490px;"> 
        ...
    </div>
    ```

If you did everything correcty, you should see the following:

    ![](images/ExampleModPreview.png)
    <br>