# Start unit

```ruby
class Start < Caixanegra::Unit
  configure_name "Start"
  configure_description "Standard flow starting point"
 
  configure_type :starter
  configure_exits %i[continue]
end
```

# Terminate unit

```ruby
class Terminate < Caixanegra::Unit
  configure_name "Terminate"
  configure_description "Standard flow ending point"

  configure_type :terminator
end
```

# Arbitrary storage setting unit

```ruby
class StorageSetter < Caixanegra::Unit
  configure_name "Storage Setter"
  configure_description "Assign arbitrary values to storage keys"

  configure_type :passthrough

  configure_inputs ({
    value: {
      editable: true,
      type: :string,
      display: "Value",
      description: "The value to set",
    },
    key: {
      editable: true,
      type: :string,
      display: "Storage key",
      description: "The storage key to assign the value to",
    },
  })

  configure_exits %i[continue]

  def flow
    value = input(:value)
    key = input(:key)

    persist(key.to_sym => value)

    exit_through :continue
  end
end
```

# User name by id feeder unit

```ruby
class UserName < Caixanegra::Unit
  configure_name "User Name"
  configure_description "Returns the User name"

  configure_type :feeder

  configure_inputs ({
    user_id: {
      editable: true,
      type: :number,
      display: "User ID",
      description: "The User ID to use",
    },
  })

  configure_exits %i[apply]
  configure_assignments %i[user_name]

  def flow
    id = input(:user_id)
    user = User.find_by(id: id)

    carry_over(user_name: user&.name)

    exit_through :apply
  end
end
```

# Arbitrary regular expression matcher unit

```ruby
class RegexpMatch < Caixanegra::Unit
  configure_name "Regexp Match"
  configure_description "Matches a subject string against a regular expression"
  configure_type :blackbox

  configure_inputs ({
    subject: {
      editable: true,
      type: :string,
      display: "Subject string",
      description: "The string to which the match will be against",
    },
    regexp: {
      editable: true,
      type: :regex,
      display: "Regular Expression",
      description: "Sets the regular expression to match against the subject",
    },
    regexp_options: {
      editable: true,
      type: :string,
      default: "i",
      display: "Reg. Exp. Options",
      description: "Configures options on the Regular Expression match",
    }
  })

  configure_assignments %i[result]
  configure_exits %i[result]

  def flow
    subject = input(:subject)
    options = input(:regexp_options)
    regexp = Regexp.new(input(:regexp), options)
    full_match = subject.match(regexp)
    result = if full_match.present?
                direct = { "_whole": full_match.to_s }
                named_captures = subject.match(regexp)&.named_captures || {}
                direct.merge(named_captures)
              end

    carry_over(result: result)
    exit_through :result
  end
end
```

# Numeric conditional unit

```ruby
class NumericConditional < Caixanegra::Unit
  configure_name "Numeric Conditional"
  configure_description "Evaluates a numeric value"
  configure_type :fork

  configure_inputs ({
    base: {
      editable: true,
      type: :number,
      display: "Base number",
      description: "The base number",
    },
    target: {
      editable: true,
      type: :number,
      display: "Target number",
      description: "The comparison target number",
    },
    operator: {
      editable: true,
      type: :dataset,
      default: "=",
      display: "Operator",
      description: "The operator to perform the logic test",
      set: [
        { value: "=", display: "Equals" },
        { value: ">", display: "Bigger" },
        { value: "<", display: "Smaller" },
        { value: "<=", display: "Smaller or equal" },
        { value: ">=", display: "Bigger or equal" },
      ],
    },
  })

  configure_exits %i[true false]

  def flow
    base = input(:base).to_f
    target = input(:target).to_f
    operator = input(:operator)

    result = case operator
              when "="
                base == target
              when ">"
                base > target
              when "<"
                base < target
              when "<="
                base <= target
              when ">="
                base >= target
              end

    if result
      exit_through :true
    else
      exit_through :false
    end
  end
end
```

You're really only capped by your imagination 😃🚀