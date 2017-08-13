1. RootScope

    `$rootScope` can be used to access content of the game. You can create your own object in `$rootScope` to save temporary variables. Make sure, you check the existence of your object on initalization.  
    There is no 'onUnload' method, so you have to make sure, that your values are correct the entire time, e.g. set the right references. 

    `$rootScope.settings` is the object, which represents the savegame. You can check your savegames to get an idea of the saved data.


    ```javascript
    {
        "date": "2017-07-28T10:19:00.923Z",
        "started": "2017-07-28T06:00:00.923Z",
        "gameover": false,
        "state": 1,
        "paused": true,
        "lastVersion": "12.2",
        "balance": 40000,
        "transactions": [],
        "lastPricePerHour": 100,
        "candidates": [],
        "unassignedEmployees": [],
        "activatedBenefits": [],
        "office": {},
        "completedEvents": [],
        "mails": [],
        "inventory": {},
        "contracts": [],
        "maxContractHours": 5,
        "products": [],
        "notifications": [],
        "xp": 0,
        "firedEmployees": [],
        "resignedEmployees": [],
        "researchInventory": [],
        "loans": [],
        "id": "c8374ee6-6",
        "competitorProducts": [],
        "companyName": "Example",
        "timeOfDay": ""
    }
    ```

    You can get the `$rootScope` in every scope with `GetRootScope()`, which is a global variable.


2. Mails and Notifications

    ```js
        GetRootScope().sendMail(sender, title, body);
        GetRootScope().addNotification(message, inGameHoursUntilClose);
    ```

    Mails and Notification does not support HTML new lines, so you have to make sure, that you `\n` to create a new line.
    `<b> and <i>` can be used as usual.

    `inGameHoursUntilClose` is a unfitting description. The time counts down only when an employee is in the office.