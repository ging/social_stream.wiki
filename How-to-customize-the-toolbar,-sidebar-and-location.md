Social Stream views include several helpers for managing parts of the layout

# Toolbar

It is the menu in the in the left-side of the views. A toolbar method is available to include the toolbar menu in your views. Check the documentation at [[http://rdoc.info/gems/social_stream-base/ToolbarHelper#toolbar-instance_method]]

You can customize the toolbar in `config/initializers/social_stream.rb` following this example:

```ruby
SocialStream::Views::Toolbar.module_eval do                                                  
  def toolbar_items type, options = {}                                                       
    case type                                                                                
    when :home
      # Remove the toolbar in home views                                                                            
      []                                                                                     
    when :profile
      # Customize the toolbar in profile views
      SocialStream::Views::List.new.tap do |items|
        subject = options[:subject]
        raise "Need a subject options for profile toolbar" if subject.blank?

        #logo
        items << {
          :key => :logo,
          :html => render(:partial => 'toolbar/logo', :locals => { :subject => subject })
        }

        #Information button
        items << {
          :key => :subject_info,
          :html => link_to(t('menu.information'), [subject, :profile])
        }

        #Resources brief
        items << {
          :key => :resources,
          :html => render(:partial => 'toolbar/resources', :locals => { :subject => subject })
        }

        #Contacts brief
        items << {
          :key => :contacts,
          :html => render(:partial => 'toolbar/contacts', :locals => { :subject => subject })
        }
      end
    when :messages
      # Keep the toolbar in messages views
      super
    end
  end
end

```

# Sidebar

The sidebar is on the right-side of the views. It can be customized in the same way than the toolbar

# Location
A location method is available to include the breadcrums in the view is and the levels over it (Base > Messages > New Message, Base > Inbox, etc.). Check the documentation at [[http://rdoc.info/gems/social_stream-base/LocationHelper#location-instance_method]]

To remove the location at all, you can use the following code in `config/initializers/social_stream.rb`

```ruby
SocialStream::Views::Location.module_eval do
  def location(*args)
    ""
  end
end
``` 