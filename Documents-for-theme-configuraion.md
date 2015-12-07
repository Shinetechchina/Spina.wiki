This file will teach you how to write theme configuration file in Spina CMS and how that works.

# page_parts

Page_parts defines all the components we can use when configure the theme.

Every page_part should have a uniq name, if you want to have 2 text components on your page, you should define 2 page_parts with same page_partable_type `Spina::Text` with different name.

For example, this configuration is wrong:

```ruby
self.page_parts = [
        {
            name: 'content',
            title: 'CompanySlogan',
            page_partable_type: "Spina::Text"
        },
        {
            name: 'content',
            title: 'AboutCompany',
            page_partable_type: "Spina::Text"
        }]
```

The right one is:

```ruby
self.page_parts = [
        {
            name: 'content1',
            title: 'CompanySlogan',
            page_partable_type: "Spina::Text"
        },
        {
            name: 'content2',
            title: 'AboutCompany',
            page_partable_type: "Spina::Text"
        }]
```
The configuration above defines 2 components, one is to let site owner make a custom slogan for his company, and another means some custom `About` information about his company.

Be sure you give these 2 `Spina::Text` components different names, or if with same name, Spina will only render the first component for site owner.
# structures
# view_templates
# custom_pages
# layout_parts
# plugins
