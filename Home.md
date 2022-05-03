Welcome to the rubocop-ruby2_0 wiki!

# Rubocop Ecosystem

## Not Compatible with Ruby `= 2.0`

### Missing `required_ruby_version`

### Gem: [rubocop-md](https://github.com/rubocop/rubocop-md)
* Version: 0.2.0
* Example: [broken workflow](https://github.com/oauth-xx/oauth-ruby/runs/6282059754?check_suite_focus=true#step:5:4)
* Error:
```
private method `prepend' called for RuboCop::Runner:Class
/home/runner/work/oauth-ruby/oauth-ruby/vendor/bundle/ruby/2.0.0/gems/rubocop-md-0.2.0/lib/rubocop/markdown/rubocop_ext.rb:27:in `<top (required)>'
```