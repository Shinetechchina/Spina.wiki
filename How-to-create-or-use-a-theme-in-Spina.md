This example will show you how to use a single page bootstrap theme as a template for Spina. The following steps are required

# Install and setup the theme

1. Download a theme that includes the HTML template and all the assets. I picked http://startbootstrap.com/template-overviews/grayscale/

2. unzip the file somewhere - outside of your spina folder.

3. We are going to replace the default theme in this example.

4. From the downloaded bootstrap theme - copy the index.html file over on top of the default page layout.
`[spina-project-folder]/app/views/layouts/default/application.html.erb`

5. edit application.html.erb and replace all the lines that include stylesheets and Javascript with the following

     <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true %>  
     <%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>  
     <%= csrf_meta_tags %>  

6. from your bootstrap folder take each of the following folders 'img', 'js' and 'css' and move them to the following locations 'app/assets/images/default/', 'app/assets/javascripts/default/', 'app/assets/stylesheets/default' respectively. 

7. `rails s` and go over to your website. You should have the theme displayed. 

# Modify the theme

We will now modify the theme pages so your content gets displayed. Before we being read up on how Spina does page layout and contents first from the Spina Readme. To summarize

WIP
1. 