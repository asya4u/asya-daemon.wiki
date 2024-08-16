Aska has has two ways to configure parameters: **environment variables** and configuration file `AskaConfig.toml`.
All these params has default values, which described in AskaConfig.toml, but these default params also hardcoded in the configuration, so if you are miss one of these params Aska gives warn, but will be work

Currently we have following options:

| Table         | Field         | Env variable        | Default value |
| ------------- | ------------- |---------------------|---------------|
| net           | port          | NET_PORT            | 3000          |
| logging       | place         | LOGGING_PLACE       | false         |
| logging       | folder        | LOGGING_FOLDER      | "logs"        |
| logging       | filescount    | LOGGING_FILESCOUNT  | 10            |
| logging       | level         | LOGGING_LEVEL       | "info"        |
| logging       | stdout        | LOGGING_STDOUT      | true          |