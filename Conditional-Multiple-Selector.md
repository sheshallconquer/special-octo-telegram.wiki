
# Start with button selector: 

```yaml 
  - id: app_attributes.level
    type: ButtonSelector
    required: true
    properties:
      title: Level
      options:
        - label: Level 1 (Branch Manager)
          value: 1
        - label: Level 2 (Regional Manager)
          value: 2
        - label: Level 3 (GM)
          value: 3
        - label: Superuser
          value: 6
```


This block will automatically set the _state value. 
Currently this is conditionally bringing up a multiple selector list to choose from. 

For 3 of the 4 options, there is a separate block for each that uses the switch to visible condition in order to display the block. It is currently drawing from the app using a condition.

Example: 
```yaml 
  - id: app_attributes.regions
    type: MultipleSelector
    required: true
    visible:
      _eq:
        - _state: app_attributes.level
        - 3
    properties:
      title: Regions
      options:
        _ref: shared/selectors/regions.yaml
``` 

# if we want to lookup for options from a database and manage the data centrally, we must 

1. Write a request to the database as an aggregation and ensure there is a connection available
2. Write this request into the requests section, either of the component or the page (OnMount or OnInit)
3. Specify the events in the button selector to fetch the request onChange 
4. Call the results from the aggregation into the multiple selector block

## 1. Writing the request

ensure that in the connections.yaml or lowdefy.yaml file that the connectionId is defined with the various logins and passwords needed.

### passing in variables 

We know there will be information coming in from somewhere else, this we can pass in as a payload. 

```yaml
id: get_branch_level
type: MongoDBAggregation
connectionId: branches
payload:
  level:
    _state: app_attributes.level
```

Later in the pipeline, we can call this variable we have set, which will be evaluated before the aggregation is run. (This is also how you can use Lowdefy operators in the Mongo aggregations of the requests)

### Configuring the request logic

Based on the different multiple selectors we will want to get an array of values from a different column. This would be easier if we could match on a particular value, but seeing as we are referencing a column, there are a few possible ways to do it. 

#### Writing a conditional addFields for the values from the button selector 

```yaml 
    - $addFields:
        field_values:
          $switch:
            branches:
              - case:
                  $eq:
                    - _payload: level
                    - 1
                then: $branch
              - case:
                  $eq:
                    - _payload: level
                    - 2
                then: $region
              - case:
                  $eq:
                    - _payload: level
                    - 3
                then: $area
            default: {}
    - $group:
        _id: 0
        list:
          $addToSet: $field_values
```

The problem with this is that it might not easily allow for change because it essentially hard codes the values and column names into the aggregation

#### creating a more complex object in the button values

We could set these variables early on, but for CRUD purposes, when we write this to the database it will come as a nested object in an already nested object, which is probably not what we want either 

```yaml 
  - id: app_attributes.level
    type: ButtonSelector
    required: true
    properties:
      title: Level
      options:
        - label: Level 1 (Branch Manager)
          value: 
            level: 1
            lookup: $branch 
            title: Branches
```

the subsequent lookups would have to reference `app_attributes.level.lookup` etc. 

this gets a bit messy to manage and is probably not great in the data. 

#### Creating an extra state to manage the context information between selectors 

In addition to fetching the requests in the events section of the button selector, we might also set up a new state to take the instructions of the button selector and translate them for the aggregation in something like a dictionary lookup. This newly created state would match the existing variables in the button selector to a desired outcome which can be used as the payload for the aggregation. 

The benefits of this approach is that at the point of the value creation (option 1, 2, 3?), the intended meaning is defined. This also means that if we changed the way the button selector works, we'd be able to redefine how the data should act and respond all in one single component. 

For being able to change and allow for flexibility and ease, this is probably the best solution. However, it might not work if you have very many selectors — in which case, why are you using a button selector? hmmm?

```yaml 
    events:
      onChange:
        - id: set_lookup
          type: SetState
          params:
            lookup:
              _get:
                key:
                  _state: app_attributes.level
                from:
                  1: $branch
                  2: $region 
                  3: $areas

```

in the aggregation, it'd be a very simple: 

```yaml
id: get_branch_level
type: MongoDBAggregation
connectionId: branches
payload:
  lookup:
    _state: lookup
properties:
  pipeline:
    - $group:
        _id: 0
        list:
          $addToSet: $lookup
```

If you wanted to do this, you'd have to also think about how to create the title name for the multiple selector or other blocks you are trying to use. 

#### Just make many requests 

The other alternative is to simply make a separate request for each aggregation with a specific field attached to it which is called and managed by the multiple selector, all of which exist but are only visible on button selection. All requests would be called on load, which makes the page more responsive for the user because the information is immediately available rather than having to wait for the request to run. If there are many instances of these sorts of fields on a page, this is probably a bad idea. 

## 2. Write this request into the requests section and set event

We should go the page and write the request in there

```yaml
requests:
  - _ref: users/requests/get_branch_level.yaml
```

but we also need to specify when this request is called, which we could write into the events for the page, but probably would be better written into the component page. If it's all sitting in one file then don't worry about this.



## 3. telling the trigger block to fetch the request 

we are using onChange because we want the information to change when the button selector changes

```yaml
    events:
      onChange:
        - id: fetch_data
          type: Request
          messages:
            loading: true
          params: get_branch_level
```





