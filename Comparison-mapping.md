# Comparison mapping
This page shows which parts of the [API comparison](https://discordapi.com/unofficial/comparison.html) (or the Discord feature set in general) correspond to what methods. For REST features, the `API` method is linked too, in case you want to perform requests manually.

## REST

Feature | Abstraction | API method
---|---|---
Create channel|[`Server#create_channel`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FServer%3Acreate_channel)|[`create_channel`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.create_channel)
Delete channel|[`Channel#delete`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Adelete)|[`delete_channel`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.delete_channel)
DM|[`User#pm`](http://www.rubydoc.info/gems/discordrb/Discordrb/User#pm-instance_method)|[`create_private`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.create_private)
Edit channel|*Any of the `attribute=` methods, for example [`Channel#topic=`](http://www.rubydoc.info/gems/discordrb/Discordrb/Channel#topic-instance_method)*|[`update_channel`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.update_channel)
Channel history|[`Channel#history`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Ahistory)|[`channel_log`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.channel_log)
Channel info|[`Bot#channel`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FBot%3Achannel)|[`channel`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.channel)
Permission overwrites|[`Channel#permission_overwrites`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Apermission_overwrites)|[`update_user_overrides`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.update_user_overrides), [`update_role_overrides`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.update_role_overrides)
Edit profile|[`Bot#profile`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FBot%3Aprofile)|[`update_user`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.update_user)
Create invite|[`Channel#make_invite`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Amake_invite)|[`create_invite`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.create_invite)
Delete invite|[`Invite#delete`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FInvite%3Adelete)|[`delete_invite`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.delete_invite)
Invite info|[`Bot#invite`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FBot%3Ainvite)|[`resolve_invite`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.resolve_invite)
Join invite|[`Bot#join`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FBot%3Ajoin)|[`join_server`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.join_server)
Send message|[`Bot#send_message`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FBot%3Asend_message), [`Channel#send_message`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Asend_message)|[`send_message`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.send_message)
Send file|[`Bot#send_file`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FBot%3Asend_file), [`Channel#send_file`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Asend_file)|[`send_file`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.send_file)
Edit message|[`Message#edit`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FMessage%3Aedit)|[`edit_message`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.edit_message)
Delete message|[`Message#delete`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FMessage%3Adelete)|[`delete_message`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.delete_message)
Create role|[`Server#create_role`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FServer%3Acreate_role)|[`create_role`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.create_role)
Delete role|[`Role#delete`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FRole%3Adelete)|[`delete_role`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.delete_role)
Edit role|*Any of the `attribute=` methods, for example [`Role#name=`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FRole%3Aname)*|[`update_role`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.update_role)
Role info|[`Server#role`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FServer%3Arole)|None, this is handled over server info.
Send typing|[`Channel#start_typing`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Astart_typing)|[`start_typing`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FAPI.start_typing)
Ban user
Ban list
Create server
Delete server
Edit server
Server info
Kick user
Unban user
Voice Move