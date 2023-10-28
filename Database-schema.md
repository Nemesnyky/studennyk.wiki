This information was originally postend in [#6](https://github.com/Nemesnyky/studennyk/issues/6).

# Tasks

The most basic _task_ may consist of:
- id (unique)
- title (nonempty)
- description (possibly empty)
- creation time
- due time (may be left out)
- is done status

An example SQLite3 table might be created like this:
```sql
CREATE TABLE tasks(
    task_id INT NOT NULL PRIMARY UNIQUE,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    created TEXT NOT NULL,
    due TEXT,
    is_done INT NOT NULL
);
```

SQLite3 lacks support for explicit types, so `TEXT` fields are used. `created` and `due` should be formatted timezone-aware DateTime values - `DateTimeOffset` should do fine.


# Deprecated - might come in handy later

These parts of the schema were removed until requeired in the future.

## Access

In the future, our application may allow sharing tasks between users. Therefore there will be need to manage access to a task. 

One way to do so is to create a user_id/task_id table: if there exists an entry with user_id = x and task_id = y, then user x has access to y.

### Users

This implies existance of a _users_ table with at least a `user_id` field. In the future we may need to populate it with a user login information and a [PHC string](https://github.com/P-H-C/phc-string-format/blob/master/phc-sf-spec.md). But right now registration details are unclear, so we will settle for a very basic `users` table:

```sql
CREATE TABLE users
    user_id INT NOT NULL UNIQUE PRIMARY
);
```

### Permissions

We may also want to manage what kind of access a user has. For example, "none", "read", "write". This can be easily represented with an _enum_. SQLite3 does not provide support for these, but we can model them using an additional table - `perms`:

```sql
CREATE TABLE perms(
    perm_id INT NOT NULL UNIQUE,
    label TEXT NOT NULL UNIQUE
);

INSERT INTO perms(perm_id, label)
VALUES
    (1, 'read'),
    (2, 'write');
```

Notice that there is no "none" record in the table: absense of correct permissions is represented with absense of corresponding record.

### Access table

With all of that in mind, a query to create an _access_ table in SQLite3 might look like this:

```sql
CREATE TABLE access(
    user_id INT NOT NULL UNIQUE,
    task_id INT NOT NULL UNIQUE,
    perm_id INT NOT NULL,
    FOREIGN KEY(user_id) REFERENCES users(user_id),
    FOREIGN KEY(task_id) REFERENCES tasks(task_id),
    FOREIGN KEY(perm_id) REFERENCES perms(perm_id)
);
```