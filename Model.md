This page describes the C# model that corresponds to our [database schema](https://github.com/Nemesnyky/studennyk/wiki/Database-schema).

Originally described in [#6](https://github.com/Nemesnyky/studennyk/issues/6).

***

These types are simply mapping to the database schema, they don't have much associated logic to them. Resource management is instead delegated to the _IRepository_ implementors.

# Task

```c#
class Task {
    int task_id;
    String title;
    String description;
    DateTimeOffset created;
    DateTimeOffset due;
    bool isDone;
}
```

`DateTimeOffset` here is used instead of just `DateTime`, as it is possible that a task will be viewed in a timezone different to the one it was created in.

# Repository

Let's introduce an interface, `IRepository`. It will list functionality shared by all repositories.

Any repository should provide basic _permissions_ and _task_ CRUD.

```c#
interface IRepository {
    Task addTask(String title, String description, DateTimeOffset due);
    void deleteTask(int task_id);
    void updateTaskTitle(int task_id, String newTitle);
    void updateTaskDescription(int task_id, String newDescription);
    void updateTaskDueTime(int task_id, DateTimeOffset newDueTime);
    Task getTask(int task_id);
    IEnumerable<Task> getTasks();
}
```

# Deprecated - might be used later

## Permissions

While in the world of SQLite3 we need a separate table to manage labels of our permissions, in C# we can use good ol' enums:

```c#
enum Permissions : ushort {
    None = 0,
    Read = 1,
    Write = 2,
}
```

Notice that "none" variant is present in the C# model.

## User

Later this type will be expanded to store login info.

```c#
class User {
    int user_id;
}
```

#

## Repository

`IRepository` interface might be extended with the following methods once permissions are in place:

```c#
#region Permissions CRUD
    Permissions getTaskPermissions(User user, int task_id);
    // use `Permissions::None` to remove permissions
    void setTaskPermissions(User user, int task_id, Permissions perm);
#endregion
```

All the methods should be extended with `User user` argument to provide a way to check permissions.


We can then provide, for example, an `SQLiteRepsitory`, and implement `IRepository` by interacting with a database file.