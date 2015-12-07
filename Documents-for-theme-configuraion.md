This document will teach you how to write theme configuration file in Spina CMS and how that works.

# Page_parts

Page_parts defines all the components we can use when configure the theme.

There are 8 kinds of page_parts in Spina:

* Spina::Line
* Spina::Text
* Spina::Photo
* Spina::PhotoCollection
* Spina::Color
* Spina::Structure
* Spina::Attachment
* Spina::AttachmentCollection

## Spina::Line & Spina::Text

`Spina::Line` and `Spina::Text` can both be used to show text. But for site owner on the edit page, `Spina::Line` is showed as a text box and saved as plain text, but `Spina::Text` is showed as a text editor and saved as html tags.

If you input some html tags in `Spina::Line` component, it can also be rendered as html.

Usually `Spina::Line` is used for simple text, while `Spina::Text` is used for complex text that contains mutiple paragraphs images and so on.

## An example of Spina::Text configuration

There is an example to add 2 `Spina::Text` page_parts to a site which uses theme `MyTheme`.

### Configuration file for new theme

#### Create configuation file
At first copy default theme configuration `default.rb` to a new file `my_theme.rb`, which is our new theme's configuration file.

```bash
    cp project_directory/config/initializers/themes/default.rb project_directory/config/initializers/themes/my_theme.rb
```
#### Change configuraion for our own use

Change:

```ruby
module Spina
  module DefaultTheme
    include ::ActiveSupport::Configurable

    config_accessor :title, :page_parts, :view_templates, :layout_parts, :custom_pages, :plugins, :structures
    ....
  end
end
theme = Spina::Theme.new
theme.name = "default"
theme.config = Spina::DefaultTheme.config
Spina.register_theme(theme)
```
To:

```ruby
module Spina
  module MyTheme
    include ::ActiveSupport::Configurable

    config_accessor :title, :page_parts, :view_templates, :layout_parts, :custom_pages, :plugins, :structures
    ....
  end
end
theme = Spina::Theme.new
theme.name = "my_theme"
theme.config = Spina::DefaultTheme.config
Spina.register_theme(theme)
```
### Add page_part to page_parts

Every page_part should have a uniq name, if you want to have 2 text components on your page, you should define 2 page_parts with same page_partable_type `Spina::Text` with different names.

This one below is a wrong case:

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

The right case is:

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

### Add page_parts to view_template

After adding page_parts into page_parts configuraion node `self.page_parts`, we already have components `content1` and `content2` in our system, but if we want to show them on some page, we need to add them to `view_template`.

```ruby
self.view_templates = {
        show' => {
            title: 'ShowDemo',
            description: 'A demo page template',
            usage: 'Use for page template demo',
            page_parts: ['content1', 'content2']
        }
    }
```
The code above, we defined a view_template which contains 2 `text` components `content1` and `content2`

### Apply view_template to a page

Create a new page in Spina, go to its edit page, on the `Advanced` tab, select Page template `ShowDemo`, then back to tab `Content`, you can see your 2 `Spina::Text` components.


## Structures

### Define structure_items 

One `Spina:Structure` contains many `structure_items`, it's a container for simple page_parts. Structure shows as tabs, each tab of a structure shows the corresponding structure_item to it. 

Structure_items should be defined in this format:

```ruby
self.structures = {
      'structure1' => [{
        name: 'name',
        title: 'Name',
        structure_partable_type: "Spina::Line"
      }, {
        name: 'description',
        title: "Description",
        structureure_partable_type: "Spina::Text"  
      }],
      'structure2' => [{
        name: 'name_new',
        title: 'Structure_new',
        structure_partable_type: "Spina::Text"
      }, {
        name: 'description_new',
        title: "DescriptionNew",
        structure_partable_type: "Spina::Line"  
      }]
    }
```
### Add structure to page_parts 

The code above defined the structure items in `structure1` and `structure2`. As we know, `Spina::Structure` is also a kind of page_parts, so we need to add them to `self.page_parts` configuration just like how we configure those 2 `Spina::Text` page_parts.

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
        },
        {
            name: 'structure1',
            title: 'DropdownItemsForProducts',
            page_partable_type: "Spina::Structure"  
        },
        {
            name: 'structure2',
            title: 'DropdownItemsForMenus',
            page_partable_type: "Spina::Structure"
        }]
```
### Add page_parts to view_template

For now, we have defined page_parts `content1`, `content2`, `structure1`, `structure2`, we can add them all to view_template.

```ruby
self.view_templates = {
        show' => {
            title: 'ShowDemo',
            description: 'A demo page template',
            usage: 'Use for page template demo',
            page_parts: ['content1', 'content2', 'structure1', 'structure2']
        }
    }
```

# view_templates

##What is view_templates

View_templates is an array of view_template, each template has properties: `title`, `description`, `usage`, `page_parts`, for example, when on page's edit page, site owner can choose a `Page template` from a dropdown on the `Advanced` tab, each item of the dropdown shows the title of that view_template. In our current case, we will see `ShowDemo`.

## Usage

After select `ShowDemo` as the page template, when back to the `Content` tab, the page_parts we have defined (`content1`,`content2`,`structure1`,`structure2`) will show there.

# custom_pages

##Usage

Custom_pages have same configuration format with `view_templates`, What's different is that `custom_pages` are predefined pages, when we created a new account(site), Spina will create the corresponding pages in `custom_pages` into system database.

# layout_parts
# plugins
