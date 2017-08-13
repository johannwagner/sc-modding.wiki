
1. Basics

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

2. Elements

    Every mod should adopt the main theme of Startup Company and you can use elements, which are used in the main game, quite easily.

    1. Tabbing

        Almost every window in Startup Company uses multiple tabs to create a better structure. 

        ```html
        <ul class="tab-list" style="width: 100%; display: inline-block;">
            <li ng-class="{ active: sconlineCtrl.tabSelect == 'firsttab' }" ng-click="sconlineCtrl.tabSelect = 'firsttab'" >First Tab</li>
            ...
        </ul>
        ```
        So you need a variable in your controller, which saves the selected tab. You can set the default tab as initialization value.

        ```javascript
        controller: function($rootScope) {
            this.tabSelect = 'firsttab'
        }
        ``` 

        `ng-class` adds a class to an element, if an appended condition is true. Our example would be marked as active, if `sconlineCtrl.tabSelect == 'firsttab'` is met.  
        `ng-click` performs some lines of code, which are specified. In our example a variable is set, which provides the current tab selection.  

    2. Texts

        In most cases you can just type plain text in your view.

        0. Plain Text

        ```html
        Simple Text, which automagically get the style of Startup Company.
        ```

        1. Important Text

        ```html
        <b> Important Text </b>
        ```

        2. Text with Margin

        ```html
        <p> Text, which got a margin on.</p>
        ```

        3. Custom Style or Angular Directives

        ```html
        <span style="color: red;" ng-if="examplemodCtrl.var == 'example'"> Some custom text, which is not displayed every time.</span>
        ```

    3. Tables

        ```html
        <table class="medium">
            <thead>
                <tr>
                    <th>...</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>...</td>
                </tr>
            </tbody>
        </table>
        ```

        Further Reference: [W3Schools](https://www.w3schools.com/html/html_tables.asp)

        Regarding to custom styling not every option will work as expected. If you have real issues, message me and I will look into this.

        You can just use a standard HTML table to get a nice looking table. You have to make sure, that you include `thead` and `tbody` tags, otherwise some styling won't apply. You can use different classes for different sizes: `small`, `medium`, `big`.

        ![](images/ExampleTable.png)  
        <br>

    4. Buttons

        ```html
        <button>
            Button Text
        </button>
        ```

        Buttons should provide functions to the user. You can use an Angular Directive to apply functions to buttons.  

        Further Instructions: [AngularJS Documentation](https://docs.angularjs.org/api/ng/directive/ngClick)

        ```html
        <button ng-Click="someFunction();">
            someFunction
        </button>
        ```

        ```javascript
        controller: function ($rootScope) {
            this.someFunction = () => {
                // Function goes here.
            }
        }
        ```

        Every button gets a standard style. You can apply multiple additional classes, which provides different styles, like `big`, `tiny`, `small`, `cancel`, `red`, `blue`, `yellow`, `single-character` and `badge`.


        ![](images/ButtonPreview.png)

    5. Inputs

        The most standard inputs, like `range` and `text` are styled out of the box. 

        ```html
        <input type="text" name="">
        <input type="text" class="small" name="">
        <input type="text" class="grey" name="">
        <input type="range" name="">
        ```


        ![](images/InputPreview.png)

    6. Angular Directives

        Nearly everything can be customized with Angular Directives. 

        * `ng-Click` triggers an custom function, which is defined in controller scope.
        * `ng-Repeat` allows to do a 'forEach' in HTML. 
        * Further Information: [AngularJS Documentation](https://docs.angularjs.org/api/ng/directive/)
