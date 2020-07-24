## First make new class from Wepetables
```
$mytable = new Wepetables();
```

### $mytable->select($column);
Sets which columns to fetch from the specified table.
```
$mytable->select('id, title, date');
```

### $mytable->from($table);
Sets the primary table in which data will be fetched from.
```
$mytable->from('mytable');
```

### $mytable->join($table, $fk, [$type]);
Sets join statement variables. If you want DataTables to include data from another table, you can define an a table along with its columns and foreign key relationship.
```
$mytable->join('users', 'users.id = mytable.userid', 'inner');
```

### $mytable->where($key_condition, $val);
Sets filtering variable to facilitate custom filters. For additional filtering conditions, the WHERE clause works like CodeIgniter's.
So you can do statements like:
```
$mytable->where('id', 5);
```
In other case, Wepetables also support for using OR WHERE conditions,
```
$mytable->orWhere('id', 9);
```

### $mytable->like($key_condition, $val, $side='both');
Sets filtering variable to facilitate custom filters. For additional filtering conditions, the LIKE clause works like CodeIgniter's.
So you can do statements like:
```
$mytable->like('title', 'foo', 'both');
```
In other case, Wepetables also support for using OR LIKE conditions,
```
$mytable->orLike('title', 'foo', 'both');
```

### $mytable->groupBy($column);
Sets filtering variable to facilitate custom filters. For additional filtering conditions, the GROUP BY clause works like CodeIgniter's.
So you can do statements like:
```
$mytable->groupBy('id');
```

### $mytable->orderBy($column);
Sets ordering custom filters. For additional ordering conditions, the ORDER BY clause works like CodeIgniter's.
So you can do statements like:
```
$mytable->orderBy('date', 'DESC');
```

### $mytable->add_column($column, $content, [$match_replacement]);
Sets additional column variables to facilitate custom columns. You can also make your own custom column definitions via the following syntax: *match_replacement is optional only needed if you have $1 to $n matches in your content pattern
```
$mytable->add_column('Actions', '<a href="profiles/edit/$1">EDIT</a>', 'id');
```

### $mytable->edit_column($column, $content, [$match_replacement]);
Sets additional column variables for editing columns. You can also make your own custom column definitions via the following syntax: *match_replacement is needed in order to replace $1 to $n matches in your content pattern
```
$mytable->edit_column('title', '<a href="profiles/edit/$1">$2</a>', 'id, title');
```

### $mytable->unset_column($column);
Sets to remove unused column if needed.
```
$mytable->unset_column('date');
```

### $mytable->generate();
Builds all the necessary query segments and performs the main query based on results set from chained statements.
```
$mytable->generate();
```