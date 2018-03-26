## ***Add-on Plan***

SuperAdmin should be able to Create add-on plan and customer can buy add-on plan.

## ***Flow diagram for Add-on***
![Flow Diagram](https://res.cloudinary.com/flowz/raw/upload/v1522042836/product-doc/Add-on_Plan.png)

## ***Layouts***
* create plan screen add plan type like as below wire-frame
![Create Plan](https://res.cloudinary.com/flowz/raw/upload/v1522054200/product-doc/add-on-1.png)
* when user subscribe for plan subscription plan will be display as below wire-frame
![Subscription Plan List](https://res.cloudinary.com/flowz/raw/upload/v1522054206/product-doc/Add-on-2.png)
* when user subscribe for plan subscription plan will be display as below wire-frame
![Subscription Plan List](https://res.cloudinary.com/flowz/raw/upload/v1522054947/product-doc/Add-on-3.png)

## ***Development Part***
* When user select any Add-on Plan, Open light box and list of users subscribed plan, user must be select any subscribed list. 
* when user click on OK button open payment page and selected subscribed plan id and add-on plan goes as a parameter
* when user click on Pay button selected add-on plan it will be merged in selected subscribed plan and expiry data will be extend based in add-on plan. for e.g e-Commerce web limit 1 and add-on has 2 website then it will be merged and result should be 3
 * Existing Subscribe plan
`{
    "createdAt": Fri Feb 23 2018 08:23:19 GMT+00:00 ,
    "details": {
        "crm": {
            "settings": {
                "create": 6
            }
        }
    } ,
    "expiredOn": "2019-03-05T08:23:19+00:00" ,
    "id": "16c9cb94-1402-4f23-8a03-120ca0462dd5" ,
    "name": "PLAN-1" ,
    "price": "60" ,
    "sub_id": "a185591b-d167-4504-adda-a015f62016ed" ,
    "time_unit": "days" ,
    "trans_id": "ch_1BybpqGMQxjcIs4EVKsA73rw" ,
    "userId": "5a8fc0c37c791e0013c8c7a8" ,
    "validity": "10"
}`
 * Add-on Plan `{
    "createdAt": Fri Feb 23 2018 08:23:19 GMT+00:00 ,
    "details": {
        "crm": {
            "settings": {
                "create": 2
            }
        }
    } ,
    "expiredOn": "2019-03-05T08:23:19+00:00" ,
    "id": "16c9cb94-1402-4f23-8a03-120ca0462dd5" ,
    "name": "Add-on-plan" ,
    "price": "10" ,
    "validity": "15"
}`
 * Final Out put  `{
    "createdAt": Fri Feb 23 2018 08:23:19 GMT+00:00 ,
    "details": {
        "crm": {
            "settings": {
                "create": 8
            }
        }
    } ,
    "expiredOn": "2019-03-26T08:23:19+00:00" ,
    "id": "16c9cb94-1402-4f23-8a03-120ca0462dd5" ,
    "name": "PLAN-1" ,
    "price": "60" ,
    "sub_id": "a185591b-d167-4504-adda-a015f62016ed" ,
    "time_unit": "days" ,
    "trans_id": "ch_1BybpqGMQxjcIs4EVKsA73rw" ,
    "userId": "5a8fc0c37c791e0013c8c7a8" ,
    "validity": "10"
}`