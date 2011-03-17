Social Stream layout provides a menu on the left side of the screen. The menu can be rendered inside any view using:

```erb
<% toolbar_menu %>
```

A specific section of the menu can be modified adding an argument and a block:

```erb
<% toolbar_menu :mailbox do %>
  <li>
    <%= link_to 'my_mailbox_link', mailbox_path %>
   ...
  </li>
<% end %>
```

You probably want to use a partial:

```erb
<% toolbar_menu :mailbox do %>
  <%= render :partial => 'my_mailbox_partial' %>
<% end %>
```

Current available slots are:

* mailbox
* group