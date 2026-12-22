---
description: "A step-by-step guide to using environment variables in Caido's Match & Replace feature for dynamic request and response modification."
---

# Using Environment Variables

Match & Replace rules can insert values from the selected environment. Use this when a token, cookie, or other value changes during testing and the rule should apply the current value.

[Create the environment variable](/app/guides/environment_variables.md) before you configure the rule.

## Using the Environment Variable Replacer

To replace a match with an environment variable, **click** on the `Replacer` drop-down menu and select `Environment Variable`.

Then, **click** on the `Select an environment variable` drop-down menu and select a variable from the list.

<img alt="Selecting an environment variable as the Match & Replace replacer." src="/_images/match_replace_environment_replacer.png" center/>

For `Request Header`, `Response Header`, and `Request Query` rules that use the `Add`, `Update Value`, `Add Param`, or `Update Param` action, select `Environment Variable` from the `Value` drop-down menu.

## Referencing Variables in a Term

You can also keep `Term` or `String` as the replacer and reference a variable with double curly braces:

```txt
{{TOKEN}}
```

The editor highlights variable references. Combine a reference with literal text, for example <code v-pre>Bearer {{TOKEN}}</code>.

<img alt="Referencing an environment variable in a Match & Replace String replacer." src="/_images/match_replace_term_environment_variable.png" center/>

If a referenced variable is not defined, Caido inserts an empty value.

To insert the environment variable literally, prefix it with a backslash:

```txt
\{{TOKEN}}
```

::: warning NOTE
If a `Global` environment variable and a custom environment variable share the same name, the custom variable value will take precedence.
:::

Select the traffic source/s and **click** on the `Add and activate` button to add the rule to the Default Collection.

::: tip
Give rules descriptive names for quick identification of their purpose.
:::

To confirm the replacement, **click** on the `Test` button and compare the `Before` and `After` panes.

<img alt="Testing a Match & Replace rule that inserts an environment variable." src="/_images/match_replace_environment_test.png" center/>
