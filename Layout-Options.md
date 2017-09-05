# Layout and Content_For.

The application.html.erb - layout, in the auth/layouts folder, consists of several partials, all of which can be found in the layouts folder.
The navbar partial offers customization in the form of the following content_for() blocks.

* __navbar_left__ : this block will override the left side of the navbar, so that , both the app_name and spinner will be replaced by whatever you specify in this block.
* __navbar_right__ : this block replaces the right hand side of the navbar, which normally has the sign_in, sign_out and account_settings, and profile links.

The navbar normally calls a _personalization.html.erb partial, that is responsible for rendering the sign_in, sign_out, settings and profile links mentioned above.
This personalization partial also supports customization by allowing you to add more links to the left of the already existing links. To do this it calls:
* __personalization_nav_links__ : this is another content_for block, that will add li elements to the left of those normally added by the personalization partial. Note that the personalization partial only renders its content if there is a current resource, Hence any links you want to add by means of this block will only be rendered if there is a resource.

## Use

See the dummy app application.html.erb, where the layout from the engine has been copied and pasted in. Then content_for() blocks corresponding to whichever of the above were needed, are added.
