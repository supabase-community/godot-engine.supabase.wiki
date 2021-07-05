## Authentication
### Sign in 
```gdscript
[gdscript style]

func sign_in():
  Supabase.auth.connect("signed_in", self, "_on_signed_in")
  Supabase.auth.sign_in(user_mail, user_pwd)

func _on_signed_in(user : SupabaseUser):
  print("Successfully signed as ", user)
```
or
```gdscript
[javascript style]

func sign_in():
  var signtask : AuthTask = yield(Supabase.auth.sign_in(user_mail, user_pwd), "completed")
  if signtask.error == null:
     print("Successfully signed as ", signtask.user)
     print(signtask.data)
```

<br/>

## Database  
### Select query  
```gdscript
[gdscript style]

func select():
  Supabase.database.connect("selected", self, "_on_selected")
  var query = SupabaseQuery.new().from("test-table").select().In("name", ["Test"])
  Supabase.database.query(query)

func _on_selected(result : Array):
    print(result)
```
or
```gdscript
[javascript style]

func select():
  var query = SupabaseQuery.new().from("test-table").select().In("name", ["Test"])
  var dbtask : DatabaseTask = yield(Supabase.database.query(query), "completed")
  if dbtask.error == null:
     print(dbtask.data)
```

<br/>

## Realtime
### Insert events
```gdscript
var client : RealtimeClient

func get_insert():
  client = Supabase.realtime.client()
  client.connect("connected", self, "_on_connected")
  client.connect_client()
  
func _on_connected():
  var channel : RealtimeChannel = client.channel("public", "test-table")
  channel.connect("insert", self, "_on_insert")
  channel.subscribe()

func _on_insert(new_record : Dictionary, channel : RealtimeChannel):
    print("New Record inserted ", json_parse(new_record), " on ", channel.topic)
```