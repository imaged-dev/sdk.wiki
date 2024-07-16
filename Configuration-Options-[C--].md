### Overview

The `ConfigurationOptions` class in the `imaged::SDK` namespace is designed to manage configuration options for the SDK. It provides methods for loading configuration options from JSON files, setting and getting option values, printing all options, and overriding specific options for different models.

### Features

- **Configuration Loading**: Load configuration options from predefined or specified JSON files.
- **Option Management**: Set and get configuration options with support for multiple data types.
- **Option Printing**: Print all current configuration options.
- **Option Clearing**: Clear all configuration options.
- **Option Overriding**: Override inference options for specific models.

### Methods

#### Public Methods

1. **getInstance**
   - **Description**: Returns the instance of the `ConfigurationOptions` class.
   - **Prototype**: `static ConfigurationOptions &getInstance();`
   - **Return Value**: Reference to the instance.

2. **loadOptions**
   - **Description**: Loads configuration options from predefined file paths (`~/.imaged/options.json` and `./options.json`).
   - **Prototype**: `void loadOptions();`

3. **loadOptionsFile**
   - **Description**: Loads configuration options from a specified file path.
   - **Prototype**: `int loadOptionsFile(const std::string &path);`
   - **Parameters**:
     - `path`: Path to the configuration file.
   - **Return Value**: Numeric status code indicating success or failure (e.g., 200 for success, 201 for file not found).

4. **printOptions**
   - **Description**: Prints all configuration options to the standard output.
   - **Prototype**: `void printOptions() const;`

5. **clear**
   - **Description**: Clears all configuration options.
   - **Prototype**: `void clear();`

6. **set**
   - **Description**: Sets a configuration option.
   - **Prototype**: `void set(const std::string &key, const std::variant<int, double, bool, std::string> &value);`
   - **Parameters**:
     - `key`: The key for the option.
     - `value`: The value of the option, which can be an `int`, `double`, `bool`, or `std::string`.

7. **get**
   - **Description**: Gets the value of a configuration option.
   - **Prototype**: `std::optional<std::variant<int, double, bool, std::string>> get(const std::string &key) const;`
   - **Parameters**:
     - `key`: The key for the option.
   - **Return Value**: The value of the option as a `std::variant`, or `std::nullopt` if the key is not found.

8. **getString**
   - **Description**: Gets the value of a configuration option as a string.
   - **Prototype**: `std::string getString(const std::string &key) const;`
   - **Parameters**:
     - `key`: The key for the option.
   - **Return Value**: The value of the option as a `std::string`, or an empty string if the key is not found or the value is not a string.

9. **getValue**
   - **Description**: Gets the value of a configuration option with a default value.
   - **Prototype**: `template <typename T> T getValue(const std::string &key, T defaultValue = T{}) const;`
   - **Parameters**:
     - `key`: The key for the option.
     - `defaultValue`: The default value to return if the key is not found.
   - **Return Value**: The value of the option, or the default value if the key is not found.

### Error Codes

- **200 (SUCCESS)**: Operation was successful.
- **201 (FILE_NOT_FOUND)**: Configuration file not found.
- **202 (FILE_OPEN_FAILED)**: Failed to open configuration file.
- **203 (JSON_PARSE_FAILED)**: Failed to parse JSON from configuration file.

### Overriding Inference Options

The `ConfigurationOptions` class supports overriding inference options for specific models. This allows different models to have customized inference settings.

#### Example

Consider the following JSON configuration file:

```json
{
  "inference": {
    "provider": "cpu",
    "threads": {
      "intra": -1,
      "inter": -1
    }
  },
  "modelA": {
    "inference": {
      "provider": "gpu",
      "threads": {
        "intra": 4,
        "inter": 2
      }
    }
  }
}
```

Here, the global inference settings specify the use of the CPU and default thread settings. However, `modelA` has specific inference settings that override the global ones, using the GPU and custom thread settings.

### Usage Example

```cpp
#include "../src/include/sdk.hpp"
#include <iostream>

int main()
{
  std::cout << "Debug: Starting main program..." << std::endl;

  // Get the instance of ConfigurationOptions
  imaged::SDK::AI ai;
  imaged::SDK::ConfigurationOptions &config = ai.getOptions();

  // Load configuration options from predefined paths
  config.loadOptions();

  // Load a specific configuration file
  int status = config.loadOptionsFile("config.json");
  if (status != imaged::SDK::ConfigurationOptions::SUCCESS)
  {
    std::cerr << "Error loading configuration file: " << status << std::endl;
  }

  // Set a configuration option
  config.set("example.int", 42);
  config.set("example.double", 3.14);
  config.set("example.bool", true);
  config.set("example.string", std::string("Hello, World!"));

  // Get a configuration option
  auto intOption = config.get("example.int");
  if (intOption && std::holds_alternative<int>(*intOption))
  {
    std::cout << "example.int: " << std::get<int>(*intOption) << std::endl;
  }

  // Get a configuration option with a default value
  double doubleValue = config.getValue<double>("example.double", 0.0);
  std::cout << "example.double: " << doubleValue << std::endl;

  // Get a string configuration option
  std::string stringValue = config.getString("example.string");
  std::cout << "example.string: " << stringValue << std::endl;

  // Print all configuration options
  config.printOptions();

  // Clear all configuration options
  config.clear();

  return 0;
}
```

### Conclusion

The `ConfigurationOptions` class provides a comprehensive mechanism for managing configuration options within the SDK. It allows for flexible and dynamic configuration loading, setting, getting, printing, and clearing of options. Additionally, it supports overriding inference options for specific models, making it an essential component for configuring model behaviors efficiently.
