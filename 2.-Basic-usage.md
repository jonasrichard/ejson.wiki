## Rule syntax

JSON rule is a wild attribute which defines a record name (as atom) and then a list of field rules. Field rules belong to record files one-by-one respectively. In normal cases there are equal number of field rules in the json rule and fields in record definition.

```erlang
-json(record_name1, {type1, name1}, ...).
-json(record_name2, {type2, name2, [Options]}, ...).
```

The field rules are type-name pairs or type-name-optionlist triplets. Types can be

|Erlang type     |JSON type     |
|----------------|--------------|
|true/false      | boolean      |
|number          | int/double   |
|atom            | string       |
|list of chars   | string       |
|list of records | array        |
|binary          | string       |
|pid             | -            |
|ref             | -            |

Since there are generic rules one can implement conversion for pid, ref, dict, set, etc.

Names with atom type will be camel cased and converted to string. String names are left as it is. Let us see some examples

|json rule name  |json field    |
|----------------|--------------|
|apple           |"apple"       |
|person_list     |"personList"  |
|"birthYear"     |"birthYear"   |
|"a_string"      |"a_string"    |

## Simple data types

In this example we handle windows on the UI. A window has title and uuid and also upper left and bottom right corner coordinates.

```erlang
-module(window).

-record(point, {x, y}).
-record(window, {title, uuid, upper_left, bottom_right}).

-json(point, {number, x}, {number, y}).
-json(window, {string, title},
              {binary, uuid},
              {record, upperLeft},
              {record, bottomRight}).

...
Window = #window{title = "MainWindow",
                 uuid = <<"34fea1-23012">>,
                 upper_left = #point{x = 200, y = 150},
                 bottom_right = #point{x = 400, y = 280}},
to_json(Window)
```

This results in a JSON like this

```json
{
    "title": "MainWindow",
    "uuid": "34fea1-23012",
    "upperLeft": {
        "__rec": "point",
        "x": 200,
        "y": 150
    },
    "bottomRight": {
        "__rec": "point",
        "x": 400,
        "y": 280
    }
}
```

As you can see this generates `__rec` meta-fields since there is no type info in the `record` rule.