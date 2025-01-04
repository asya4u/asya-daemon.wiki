# Asya Configuration Documentation

In Asya, there are two ways to configure parameters: **environment variables** and the **configuration file** `AskaConfig.toml`. All parameters have default values that are described in the configuration file, but these default values are also hardcoded in the configuration code. Therefore, if you miss any parameter, Asya will issue a warning but will continue working with the default parameters.

Currently, the following configuration parameters are available in Asya:

## Configuration Parameters

| Table         | Field              | Env variable         | Default value           | Description |
|---------------|--------------------|----------------------|-------------------------|-------------|
| **net**       | `http_port`        | `NET_HTTP_PORT`      | 3000                    | The port on which the HTTP server runs. |
| **logging**   | `place`            | `LOGGING_PLACE`      | false                   | A flag indicating whether to display the filename where the logging method was called. |
| **logging**   | `folder`           | `LOGGING_FOLDER`     | "logs"                  | The folder where log files will be stored. |
| **logging**   | `filescount`       | `LOGGING_FILESCOUNT` | 5                       | The number of log files that the system will keep. |
| **logging**   | `level`            | `LOGGING_LEVEL`      | "info"                  | The logging level (e.g., "debug", "info", "warn", "error"). |
| **logging**   | `stdout`           | `LOGGING_STDOUT`     | true                    | A flag indicating whether to output logs to standard output (console). |
| **ai**        | `prompts_path`     | `AI_PROMPTS_PATH`    | "./ai-prompts.yaml"     | The path to the file containing prompts for AI. |
| **ai**        | `groq_token`       | `AI_GROQ_TOKEN`      | "NOT"                   | The token for accessing the Groq API (the system for recognizing commands and generating responses). |
| **ai**        | `recognize_method` | `AI_RECOGNIZE_METHOD`| `Groq`                  | The method for recognizing user input. Possible values: `Groq`, `AltaS`, `None`. |
| **ai**        | `alta_s_addr`      | `AI_ALTA_S_ADDR`     | -                       | The address where the AltaS model is hosted. |
| **ai**        | `autolaunch_alta_s`| `AI_AUTOLAUNCH_ALTAS`| false                   | A flag indicating whether to automatically launch the AltaS model. |
| **ai**        | `alta_s_path`      | `AI_ALTA_S_PATH`     | -                       | The path to the AltaS model file for automatic launch. |
| **plugins**   | `plugins_folder`   | `PLUGINS_FOLDER`     | "plugins"               | The folder containing the plugins. |
| **plugins**   | `config`           | `PLUGINS_CONFIG`     | -                       | The configuration of plugins, represented as a dictionary. |
| **open_apps** | `terminal`         | `OPEN_APPS_TERMINAL` | -                       | The path to the terminal that should be opened. |
| **open_apps** | `browser`          | `OPEN_APPS_BROWSER`  | -                       | The path to the browser that should be opened. |

## Parameter Notes

1. **net**:
   - Network configuration parameters control the server's network settings:
     - `http_port`: The port on which the HTTP server is available to accept requests.
     - `proxy_addr`: The address of the proxy (will be implemented in the future).
   - The default port for the HTTP server is set to `3000`.

2. **logging**:
   - The logging configuration includes parameters that determine where and how the system's operational information is displayed:
     - `place`: Indicates whether to display the filename where the logging method was called. For example: ```src/logging.rs:24: 2025-01-05 00:13:21 SERVER INFO >>> Logging level: DEBUG```
     - `folder`: The folder where log files will be stored.
     - `filescount`: The number of log files the system will keep (to be implemented in the future).
     - `level`: The logging level, such as `info` for regular messages, `debug` for debugging, etc.
     - `stdout`: Indicates whether to output logs to standard output (console).

3. **ai**:
   - The AI configuration section defines parameters for interacting with the AI system:
     - `prompts_path`: The path to the file containing predefined prompts for interacting with the AI.
     - `groq_token`: The token for accessing the Groq service.
     - `recognize_method`: The method for recognizing user input, which can be set to `Groq`, `AltaS`, or to disable AI (`None`).
     - `alta_s_addr`: The address where the AltaS model is hosted.
     - `autolaunch_alta_s`: A flag to automatically launch the AltaS model.
     - `alta_s_path`: The path to the AltaS model file if it should be automatically launched.

4. **plugins**:
   - Plugin parameters allow you to configure plugin usage in the system:
     - `plugins_folder`: The folder where the plugins are located.
     - `config`: A dictionary containing configurations for each plugin.

5. **open_apps**:
   - Settings for opening applications upon startup:
     - `terminal`: The path to the terminal.
     - `browser`: The path to the browser.

## Example Configuration

```lua
config = {
    net = {
        http_port = 8080,
        proxy_addr = "proxy.example.com",
    },
    logging = {
        place = true,
        folder = "/var/logs",
        filescount = 10,
        level = "debug",
        stdout = true,
    },
    ai = {
        prompts_path = "./ai/prompts.yaml",
        groq_token = "your_token_here",
        recognize_method = "Groq",
        alta_s_addr = "http://alta_s_model.local",
        autolaunch_alta_s = true,
        alta_s_path = "./models/alta_s",
    },
    plugins = {
        plugins_folder = "./custom_plugins",
        config = {
            plugin1 = {
                option1 = "value1",
                option2 = "value2",
            },
        },
    },
    open_apps = {
        terminal = "/usr/bin/gnome-terminal",
        browser = "/usr/bin/firefox",
    },
}
```
