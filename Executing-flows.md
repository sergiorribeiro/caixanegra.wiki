# Storage Solution
**caixanegra** doesn't implement any flow storage solution.  
Redis is used to perform transient transpositions between the application and the designer, but if no actions are taken to store it, the flow definition will vanish.  
This way, there's no forced storage solution upon your application (other than Redis).

# Preparing Execution
Everytime a flow needs to be executed, **caixanegra** needs the complete flow descriptor.  
If execution is all you need, the descriptor is all you need as preparation.  
If your intent is to edit the flow, besides the descriptor, we need a managed UID.  

```ruby
uid = Caixanegra::Manager.handler(previously_stored_flow_descriptor || {})
```

This UID is used to initialize the designer, and it's also the necessary ID to retrieve the changes made on the designer, like so:

```ruby
flow_definition = Caixanegra::Manager.get(uid)
```

# Execution
Flow execution is made through `Caixanegra::Executor` class.  

## Initialization Parameters and Execution

| Parameter         | What does it do? |
| ----------------- | ---------------- |
| initial_carryover | What will be handed as the first unit's carryover. Face this as execution parameters |
| flow_definition   | The complete flow definition, as a Hash. Transport is made through JSON serializations |
| unit_scope        | Optional unit scope, used to hide and make available units that only make sense in certain scopes |
| debug_mode        | Determine whether debugging trails are collected or not |

```ruby
result = Caixanegra::Executor.new(
  initial_carryover: { some_id: 1 },
  flow_definition: get_flow_definition_hash,
  unit_scope: :sales_analysis,
  debug_mode: false,
).run
```

## Return
Returns are always a hash.  
If `debug mode` is active, the return will contain two keys: `result` and `debug`. If not, `result` value is returned flattened.  
The `result` will be the carryover of the final unit.  
If the execution encounters a runtime error, `result` will be a string with the exception message.

### Structure

```json
{
    "result": "string or result hash",
    "debug": {
        "history": [
            {
                "timestamp": "unix timestamp of the execution moment",
                "message": "line that will appear on execution console"
            }
        ],
        "steps": [
            {
                "oid": "unit UID",
                "in": {
                    "timestamp": "unix timestamp of the execution moment",
                    "carry_over": "hash of the carryover state at that moment",
                    "storage": "hash of the storage state at that moment"
                },
                "out": {
                    "timestamp": "unix timestamp of the execution moment",
                    "result": {
                        "exit_through": "name of the marked exit",
                        "carry_over": "the carryover that will be handed to the next unit"
                    },
                    "target_unit": "next unit's UID"
                },
                "exception": {
                    "timestamp": "unix timestamp of the execution moment",
                    "message": "exception message. this structure will only appear, instead of out, if an exception is raised",
                    "backtrace": [
                        "backtrace entry"
                    ]
                }
            },
        ]
    }
}
```

<img width="956" alt="image" src="https://user-images.githubusercontent.com/28826157/228858859-2f772303-2bb9-4b44-b180-ca8875085950.png">

The above successful execution will output the following structure:

```json
{
    "result": {},
    "debug": {
        "history": [
            {
                "timestamp": 1680184327,
                "message": "Started"
            },
            {
                "timestamp": 1680184327,
                "message": "Start unit set: 00661a82"
            },
            {
                "timestamp": 1680184327,
                "message": "Flowing 00661a82"
            },
            {
                "timestamp": 1680184327,
                "message": "Next unit found through 'continue': '51a1472b'"
            },
            {
                "timestamp": 1680184327,
                "message": "Flowing 51a1472b"
            },
            {
                "timestamp": 1680184327,
                "message": "Next unit found through 'false': 'bd030a4d'"
            },
            {
                "timestamp": 1680184327,
                "message": "Flowing bd030a4d"
            },
            {
                "timestamp": 1680184327,
                "message": "Next unit found through 'continue': 'c456f099'"
            },
            {
                "timestamp": 1680184327,
                "message": "Reached terminator c456f099"
            }
        ],
        "steps": [
            {
                "oid": "00661a82",
                "in": {
                    "timestamp": 1680184327,
                    "carry_over": {},
                    "storage": {}
                },
                "out": {
                    "timestamp": 1680184327,
                    "result": {
                        "exit_through": "continue",
                        "carry_over": {}
                    },
                    "target_unit": "51a1472b"
                }
            },
            {
                "oid": "51a1472b",
                "in": {
                    "timestamp": 1680184327,
                    "carry_over": {},
                    "storage": {}
                },
                "out": {
                    "timestamp": 1680184327,
                    "result": {
                        "exit_through": "false",
                        "carry_over": {}
                    },
                    "target_unit": "bd030a4d"
                }
            },
            {
                "oid": "bd030a4d",
                "in": {
                    "timestamp": 1680184327,
                    "carry_over": {},
                    "storage": {}
                },
                "out": {
                    "timestamp": 1680184327,
                    "result": {
                        "exit_through": "continue",
                        "carry_over": {}
                    },
                    "target_unit": "c456f099"
                }
            },
            {
                "oid": "c456f099",
                "in": {
                    "timestamp": 1680184327,
                    "carry_over": {},
                    "storage": {}
                }
            }
        ]
    }
}
```

<img width="956" alt="image" src="https://user-images.githubusercontent.com/28826157/228859576-25afe27a-3cf5-4174-96ec-0a848cb32301.png">

The above failed execution will output the following structure:

```json
{
    "result": "undefined method `\u003e' for nil:NilClass",
    "debug": {
        "history": [
            {
                "timestamp": 1680184574,
                "message": "Started"
            },
            {
                "timestamp": 1680184574,
                "message": "Start unit set: 00661a82"
            },
            {
                "timestamp": 1680184574,
                "message": "Flowing 00661a82"
            },
            {
                "timestamp": 1680184574,
                "message": "Next unit found through 'continue': '51a1472b'"
            },
            {
                "timestamp": 1680184574,
                "message": "Flowing 51a1472b"
            },
            {
                "timestamp": 1680184574,
                "message": "Unit error: undefined method `\u003e' for nil:NilClass"
            }
        ],
        "steps": [
            {
                "oid": "00661a82",
                "in": {
                    "timestamp": 1680184574,
                    "carry_over": {},
                    "storage": {}
                },
                "out": {
                    "timestamp": 1680184574,
                    "result": {
                        "exit_through": "continue",
                        "carry_over": {}
                    },
                    "target_unit": "51a1472b"
                }
            },
            {
                "oid": "51a1472b",
                "in": {
                    "timestamp": 1680184574,
                    "carry_over": {},
                    "storage": {}
                },
                "exception": {
                    "timestamp": 1680184574,
                    "message": "undefined method `\u003e' for nil:NilClass",
                    "backtrace": [
                        "....../caixanegra/units/numeric_conditional.rb:48:in `flow'",
                        "...remaining backtrace..."
                    ]
                }
            }
        ]
    }
}
```