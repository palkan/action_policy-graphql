# Change log

## master (unreleased)

## 0.6.1 (2026-12-18)

- Fix `authorize_field` default rule with graphql-ruby >= 2.6.13 (no longer relies on the internal `@underscored_name` ivar). ([@johnthepink][])

## 0.6.0 (2024-07-08)

- Fix compatibility with Action Policy 0.7.0. ([@palkan][])

## 0.5.4 (2023-12-22)

- Do not mutate passed field options. ([@palkan][])

  Fixes compatibility with `with_options` approach.

## 0.5.3 (2021-02-26)

- Fix compatibility with graphql-ruby 1.12.4 ([@haines][])

## 0.5.2 (2020-10-20)

- Fix modules reloading in development. ([@rzaharenkov][])

## 0.5.1 (2020-10-08)

- Fix mutations authorization (clean up around `authorize_mutation_raise_exception` configuration parameter). ([@rzaharenkov][])

- Add deprecation for using `authorize` for mutation fields. ([@rzaharenkov][])

## 0.5.0 (2020-10-07)

- Add `preauthorize_mutation_raise_exception` configuration parameter. ([@palkan][])

Similar to `preauthorize_raise_exception` but only for mutations.
Fallbacks to `preauthorize_raise_exception` unless explicitly specified.

- Add `preauthorize_raise_exception` configuration parameter. ([@palkan][])

Similar to `authorize_raise_exception` but for `preauthorize: true` fields.
Fallbacks to `authorize_raise_exception` unless explicitly specified.

- Add ability to specify custom field options for `expose_authorization_rules`. ([@bibendi][])

Now you can add additional options for underflying `field` call via `field_options` parameter:

```ruby
expose_authorization_rules :show?, field_options: {camelize: false}

# equals to
field :can_show, ActionPolicy::GraphQL::Types::AuthorizationResult, null: false, camelize: false
```

## 0.4.0 (2020-03-11)

- **Require Ruby 2.5+**. ([@palkan][])

- Add `authorized_field: *` option to perform authorization on the base of the upper object policy prior to resolving fields. ([@sponomarev][])

## 0.3.2 (2019-12-12)

- Fix compatibility with Action Policy 0.4.0 ([@haines][])

## 0.3.1 (2019-10-23)

- Add support for using Action Policy methods in `self.authorized?`. ([@palkan][])

## 0.3.0 (2019-10-21)

- Add `preauthorize: *` option to perform authorization prior to resolving fields. ([@palkan][])

## 0.2.0 (2019-08-15)

- Add ability to specify a field name explicitly. ([@palkan][])

Now you can write, for example:

```ruby
expose_authorization_rules :create?, with: PostPolicy, field_name: :can_create_post
```

- Add support for resolvers. ([@palkan][])

Now it's possible to `include ActionPolicy::GraphQL::Behaviour` into resolver class to use
Action Policy helpers there.

## 0.1.0 (2019-05-20)

- Initial version. ([@palkan][])

[@palkan]: https://github.com/palkan
[@haines]: https://github.com/haines
[@sponomarev]: https://github.com/sponomarev
[@bibendi]: https://github.com/bibendi
[@rzaharenkov]: https://github.com/rzaharenkov
[@johnthepink]: https://github.com/johnthepink
