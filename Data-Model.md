# Data model (draft)

Presumably, this project consists of these groups of entities: git entities, clone detection module entities, additional entities:


![Untitled Diagram (1)](https://user-images.githubusercontent.com/26203645/76457387-c4e39380-63e9-11ea-9e1c-2f4399d8ea7c.png)

where:

 `git` -- stores information about observed projects, users, commits, etc.

 `clone detection module` -- stores information consumed / produced by this module.

 `additional` -- other data required by the service (auth, scheduling, visualization, etc).
