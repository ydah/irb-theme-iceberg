<h1 align="center">
  <a href="https://ydah.github.io/irb-theme-iceberg/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  irb-theme-iceberg
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/irb-theme-iceberg"><img src="https://img.shields.io/gem/v/irb-theme-iceberg?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="irb-theme-iceberg.gemspec"><img src="https://img.shields.io/badge/Ruby-2.6%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.6.0"></a>
  <a href="https://rubygems.org/gems/irb-theme-iceberg"><img src="https://img.shields.io/gem/dt/irb-theme-iceberg?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/irb-theme-iceberg/">Website</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a>
</p>

🟦 Bluish theme for IRB based on the [Iceberg](https://cocopon.github.io/iceberg.vim/) color scheme.

![image](https://github.com/ydah/irb-theme-iceberg/assets/13041216/f299424b-adb1-4d34-9bc8-47e7f62a679c)

## Installation

Install the gem and add to the application's Gemfile by executing:

```command
bundle add irb-theme-iceberg
```

If bundler is not being used to manage dependencies, install the gem by executing:

```command
gem install irb-theme-iceberg
```

## Usage

Add the following to your .irbrc

```ruby
require "irb/theme/iceberg"
```

If you are using Windows terminal.
You need to add the following to your .irbrc

```ruby
Reline::Face.force_truecolor
```

## Contributing

Bug reports and pull requests are welcome on GitHub at <https://github.com/ydah/irb-theme-iceberg>.

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
