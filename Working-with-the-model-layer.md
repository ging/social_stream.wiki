Here are some examples for working with Social Stream model layer


USER 
====
```ruby 
User.new do |u| 
   u.name="Test Name" 
   u.email="test@test.com" 
   u.password="test12345" 
   u.password_confirmation="test12345" 
   u.save! 
end 
```

POST 
====
```ruby 
p=Post.new do |p| 
p.text="Sample post" 
p.author_id=User.last.actor.id 
p.owner_id=Actor.first.id 
p.user_author_id=User.last.actor.id 
p.save! 
```

COMMENT (on a POST) 
========= 
```ruby
c = Comment.create! :text => "Sample comment", 
                                :created_at => Time.now.to_i, 
                                :updated_at => Time.now.to_i, 
                                :author_id => User.first.actor.id, 
                                :owner_id => p.owner_id, 
                                :user_author_id => User.first.actor.id, 
                                :_activity_parent_id => p.post_activity.id 
```


LIKE 
==== 
```ruby
l=Like.build(Actor.last, User.last, p.post_activity) 
l.save 
```


FOLLOW
======
```ruby
a=Actor.first
b=Actor.last
contct=a.sent_contacts.find_or_create_by_receiver_id b.id 
contct.relation_ids = Array.wrap(Relation::Follow.instance.id) # A starts following B
contct.relation_ids = Array.new # A stops following B
```